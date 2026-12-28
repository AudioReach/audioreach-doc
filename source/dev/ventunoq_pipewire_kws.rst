.. _ventunoq_pipewire_kws:

PipeWire keyword spotting on Arduino VentunoQ
#############################################

This page shows how to run the Arduino "Hey Arduino!" keyword spotting example
with the microphone taken from the PipeWire default source. The change to the
example is in pull request
`arduino/app-bricks-examples#265 <https://github.com/arduino/app-bricks-examples/pull/265>`_.

Tested setup
============

* Arduino VentunoQ, Debian 13 (trixie), kernel 7.2.11-arduino1+
* Arduino App CLI 0.15.0, PipeWire 1.6.9
* A headset microphone, and network access on the board
* A host with ``git`` and ``adb`` connected to the board

Why a change is needed
======================

The built-in ``arduino:keyword_spotting`` brick declares
``required_devices: microphone``. With no USB microphone on the board, the app
does not start and reports ``no microphone device found``. A local brick without
that requirement avoids the check, and ``main.py`` selects the PipeWire device.

Step 1: check PipeWire
======================

Run the commands on this page from the host, which is connected to the board
with ``adb``.

.. code-block:: bash

   adb shell 'XDG_RUNTIME_DIR=/run/user/1000 wpctl status'

The default source is marked with ``*``.

Step 2: get the example with git
================================

The pull request changes the ``keyword-spotting`` example in the
``arduino/app-bricks-examples`` repository. Clone the repository and fetch the
pull request branch on the host:

.. code-block:: bash

   git clone --depth 1 https://github.com/arduino/app-bricks-examples.git
   cd app-bricks-examples
   git fetch --depth 1 origin pull/265/head:keyword-spotting-pipewire
   git switch keyword-spotting-pipewire

When the pull request is merged, the change is part of the default branch of the
repository, and the ``git fetch`` and ``git switch`` commands are not needed.

The pull request changes these files in
``inspirational/common/keyword-spotting``:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - File
     - Change
   * - ``python/main.py``
     - Records from the PipeWire default source with ``Microphone("pipewire")``
       when PipeWire offers an audio source. Otherwise it uses the default
       microphone selection.
   * - ``bricks/keyword_spotting/brick_config.yaml``
     - Defines a local ``keyword_spotting`` brick without the
       ``required_devices: microphone`` requirement.
   * - ``bricks/keyword_spotting/brick_compose.yaml``
     - Runs the ``ei-qnn-models-runner:0.12.1`` image for the local brick.
   * - ``bricks/keyword_spotting/__init__.py``
     - Exports ``KeywordSpotting`` from the local brick.
   * - ``app.yaml``
     - Uses the local brick with the ``keyword_spotting: {}`` entry.

Step 3: copy the app to the board
=================================

Copy the example directory to the ``ArduinoApps`` directory of the board under a
new name. The target directory must not exist yet.

.. code-block:: bash

   adb push inspirational/common/keyword-spotting /home/arduino/ArduinoApps/keyword-spotting-pipewire

Step 4: start the app
=====================

Starting the app also uploads its sketch to the microcontroller. The first start
downloads the ``ei-qnn-models-runner:0.12.1`` image.

.. code-block:: bash

   adb shell arduino-app-cli app start user:keyword-spotting-pipewire

.. code-block:: text

   keyword-spotting-pipewire-main-1 | ghcr.io/arduino/app-bricks/python-apps-base:0.14.1 | Up 12 minutes
   keyword-spotting-pipewire-ei-keyword-spot-runner-1 | ghcr.io/arduino/app-bricks/ei-qnn-models-runner:0.12.1 | Up 12 minutes (healthy)

Step 5: check the microphone path
=================================

.. code-block:: bash

   adb shell arduino-app-cli app logs user:keyword-spotting-pipewire
   adb shell 'XDG_RUNTIME_DIR=/run/user/1000 wpctl status'

Application log captured during validation:

.. code-block:: text

   ======== App is starting ============================
   Microphone: PipeWire default source
   2026-12-28 13:13:44.819 INFO - [MainThread] ALSAMicrophone:  Using microphone pipewire
   2026-12-28 13:13:44.839 INFO - [MainThread] arduino.app_internal.core.ei:  [KeywordSpotting] URL: http://ei-keyword-spot-runner:1337
   2026-12-28 13:13:45.027 INFO - [MainThread] App:  App started

PipeWire sources and the application capture stream:

.. code-block:: text

    ├─ Sources:
    │      67. pal source handset mic              [vol: 1.00]
    │  *   70. pal source headset mic              [vol: 1.00]
    │      85. pal source voice activation SVA     [vol: 1.00]
    └─ Streams:
          151. PipeWire ALSA [python3.13]
               153. input_FL        < pal source headset mic:capture_FL	[active]
               155. input_FR        < pal source headset mic:capture_FR	[active]
            1. Audio/Source  pal_source_headset_mic

Step 6: say the keyword
=======================

Say "Hey Arduino!" into the headset microphone and watch the LED matrix.

Step 7: stop the app
====================

.. code-block:: bash

   adb shell arduino-app-cli app stop user:keyword-spotting-pipewire
