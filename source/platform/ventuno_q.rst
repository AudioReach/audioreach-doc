.. _ventuno_q:

Ventuno Q
##################################################

.. contents::
   :local:
   :depth: 2

This guide provides an AudioReach architecture overview on the Arduino Ventuno Q platform and
walks through flashing the publicly available Arduino Debian image, installing the AudioReach
packages, enabling the PipeWire user session, and running playback and record usecases.

Ventuno Q runs a Debian-based Linux distribution and uses PipeWire as its audio server.
AudioReach is integrated through the AudioReach PipeWire plugin, which is installed from Debian
packages. The guide follows a reuse-first model: flash the published Arduino Debian image as-is,
install the AudioReach overlay packages on top of it, and validate audio through the headset
endpoints.

.. note::
   This guide is for developers and integrators bringing up AudioReach on Ventuno Q with the
   Arduino Debian image.

Architecture Overview
=====================

.. figure:: images/ventuno_q_reference.png
   :figclass: fig-center
   :scale: 65 %

The above architecture diagram illustrates the playback/record use-case on Ventuno Q using
AudioReach. In this setup, PipeWire test applications (``pw-play`` and ``pw-record``) are utilized
to play/record an audio clip, and the sound is rendered/captured through devices like the headset,
microphone and speaker.

The AudioReach PipeWire plugin (``audioreach-pipewire-plugin``) is loaded by PipeWire and shown in
the diagram as the PAL modules. It loads the PAL card onto the sound server, so the PAL sinks and
sources appear in PipeWire as nodes named ``pal sink ...`` and ``pal source ...``, as shown in
:ref:`ventuno_q_validate`. The WirePlumber session manager, shown in the diagram, provides the
``wpctl`` tool used in this guide to list these nodes and select the default sink and source.

Below PAL, AGM and the Graph Services Library (GSL) retrieve the audio graph and calibration data
from the Audio Calibration Database (ACDB) and set up the graph on the AudioReach Engine, which is
shown as SPF in the diagram and runs on the ADSP. The AudioReach kernel drivers (``audioreach-dkms``)
connect user space to the ADSP. For more details refer :ref:`here <lx_plugin_arch>`.

Prerequisites
=============

* A Ventuno Q board with power, USB, and network access through Wi-Fi or Ethernet.
* An `Arduino UNO Media Carrier <https://store.arduino.cc/products/uno-media-carrier>`_ attached to
  the Ventuno Q. The carrier connects through the JMEDIA and JMISC connectors and provides the
  3.5 mm audio jacks: a combined microphone input and headphone output, a line out, and an
  earpiece out.
* A host computer with Qualcomm Device Loader (QDL) installed and, if using the standard Arduino
  flow, ``arduino-flasher-cli``. QDL is available from the
  `Qualcomm Software Center <https://softwarecenter.qualcomm.com/catalog/item/Qualcomm_Device_Loader>`_.
* Access to the target through ADB, SSH, or serial console.
* Internet access from the target for APT package installation.

Select the base image
=====================

Use the latest Debian Trixie build for Ventuno Q from the
`Arduino Linux Images page <https://www.arduino.cc/en/software/linux-images/>`_. Download and
extract the image to flash.

This guide was validated with image version ``20261109-806`` (Debian GNU/Linux 13 "trixie",
released 9 November 2026), which was listed as the latest version, marked beta, at the time of
writing.

Use the upstream Arduino documentation as the source of truth for image availability and host
setup. This guide covers only the Ventuno Q AudioReach overlay flow.

Flash the Arduino Debian image
==============================

Use the standard Arduino flasher CLI flow first. If flashing with ``arduino-flasher-cli`` does not
work, use the QDL method described in Option B.

Option A: Flash with the Arduino flasher CLI
--------------------------------------------

Follow the `Flash a Linux Image
<https://docs.arduino.cc/software/app-lab/configure/flash/#use-the-arduino-flasher-cli>`_
page of the Arduino documentation for the recommended Ventuno Q flashing flow. Download the latest
``arduino-flasher-cli`` from the
`arduino-flasher-cli releases page <https://github.com/arduino/arduino-flasher-cli/releases>`_,
then use it to list, download, and flash the Debian image:

.. code-block:: bash

   arduino-flasher-cli list ventunoq
   arduino-flasher-cli download ventunoq --os debian
   arduino-flasher-cli flash <path-to>/arduino-ventunoq-debian-image-20261109-806

On a Windows host, the executable is ``arduino-flasher-cli.exe``.

Option B: Flash with QDL
------------------------

Download QDL from the `Qualcomm Software Center
<https://softwarecenter.qualcomm.com/catalog/item/Qualcomm_Device_Loader>`_ or from the
`qualcomm/qdl releases page <https://github.com/qualcomm/qdl/releases>`_. For additional QDL
context, see the `DeepWiki flashing guide
<https://deepwiki.com/vicharak-in/qcom-deb-images/2.3-flashing-images-to-hardware>`_.

Flash the SPI-NOR image first, then power-cycle the board, return it to `EDL mode
<https://docs.arduino.cc/software/app-lab/configure/flash/#step-1-set-your-board-to-edl-mode>`_,
and flash the eMMC image. In the commands below, ``<image-dir>`` is the directory of the extracted
image that contains the ``flash`` directory. The commands were validated with QDL 2.9.1 on a
Windows host, where the paths use backslashes (``flash\sail_nor``).

.. code-block:: bash

   # Put the board into EDL mode.

   # Flash the SPI-NOR image
   cd <image-dir>/flash/sail_nor
   qdl --allow-missing --storage spinor prog_firehose_ddr.elf rawprogram0.xml patch0.xml

   # Remove the power supply, set the board to EDL mode again, then flash the eMMC image
   cd <image-dir>/flash
   qdl --allow-missing --storage emmc prog_firehose_ddr.elf rawprogram0.xml patch0.xml

.. warning::
   Confirm that the board is in EDL mode and that the command uses the intended storage target.
   Use ``--storage spinor`` only from the ``flash/sail_nor`` directory, then use
   ``--storage emmc`` from the main ``flash`` directory after re-entering EDL mode.

Connect to the target
=====================

After flashing, boot the board and connect to it with ADB. Use the ADB shell to connect the board
to Wi-Fi and to find its IP address, then continue over SSH if you prefer a network connection.
The board needs network access before packages can be installed.

Connect with ADB
----------------

ADB tools are available from the `Android SDK Platform Tools
<https://developer.android.com/tools/releases/platform-tools>`_ release page. Open a shell on the
target, then switch to the ``arduino`` user:

.. code-block:: bash

   adb shell
   sudo su - arduino

.. note::
   The first time you run a ``sudo`` command, you are prompted for a password.

Connect to Wi-Fi
----------------

Use ``nmcli`` to list the available Wi-Fi networks and connect to one. Skip this step if the board
is connected by Ethernet.

.. code-block:: bash

   # List the available Wi-Fi networks
   sudo nmcli device wifi list

   # Connect to a network
   sudo nmcli device wifi connect "<ssid>" password "<password>"

Find the IP address
-------------------

Run ``ip addr`` in the ADB shell and read the ``inet`` address of the connected interface, which is
the Wi-Fi interface or the Ethernet interface depending on how the board is connected:

.. code-block:: bash

   ip addr

Connect with SSH
----------------

Use the IP address of the board:

.. code-block:: bash

   ssh arduino@<target-ip>

Install the AudioReach packages
===============================

The Arduino image includes the Qualcomm Linux (QLI) APT setup by default. Update the package
metadata, install the kernel headers and the AudioReach packages, then run DKMS autoinstall for
the running kernel:

.. code-block:: bash

   sudo apt update
   sudo apt install "linux-headers-$(uname -r)"
   sudo apt install audioreach-pipewire-plugin audioreach-dkms
   sudo dkms autoinstall -k "$(uname -r)"

``$(uname -r)`` expands to the version of the running kernel, so the command does not depend on a
specific kernel version.

Enable the user PipeWire session
================================

PipeWire runs in the systemd user session. Run the following one-time setup on the target:

.. code-block:: bash

   sudo loginctl enable-linger arduino
   sudo systemctl start user@1000.service

   cat >> ~/.bashrc <<'EOF'

   # systemd user session environment
   export XDG_RUNTIME_DIR=/run/user/$(id -u)
   export DBUS_SESSION_BUS_ADDRESS=unix:path=${XDG_RUNTIME_DIR}/bus
   EOF

Reboot the device after completing the setup:

.. code-block:: bash

   sudo reboot

After the reboot, the system uses the AudioReach PipeWire path.

Running an AudioReach Usecase
=============================

.. _ventuno_q_validate:

Check the audio devices
-----------------------

Use ``wpctl status`` to identify the headset sink and source IDs, then set them as the defaults
before running the playback and record tests:

.. code-block:: bash

   # List PipeWire devices, sinks, sources, and streams
   wpctl status

   # Replace <headset-sink-id> and <headset-source-id> with the IDs shown by wpctl status
   wpctl set-default <headset-sink-id>
   wpctl set-default <headset-source-id>

.. figure:: images/ventuno_q_wpctl_status.png
   :figclass: fig-center
   :scale: 100 %

   Example ``wpctl status`` output showing the PAL sinks and sources

The IDs in the example output are ``61`` for the headset sink and ``68`` for the headset source.
The IDs differ between targets, so always use the IDs shown by ``wpctl status`` on your target.

Playback
--------

Play a sample file through the default sink:

.. code-block:: bash

   pw-play /usr/share/sounds/alsa/Front_Center.wav

Record
------

Record from the default source, press ``Ctrl+C`` to stop the recording, then play the recorded
file back to verify capture:

.. code-block:: bash

   # Record test
   pw-record /tmp/headset-record.wav

   # Play back the recorded file
   pw-play /tmp/headset-record.wav

Next Steps
==========

Build AudioReach userspace packages for development
---------------------------------------------------

This step is optional. Use it only when testing local changes to AudioReach userspace packages.
Packages can be built on an ARM64 build host with Docker access, or directly on the target when
resources allow. The example below builds the PAL package (``pkg-audioreach-pal``):

.. code-block:: bash

   # On an ARM64 build host with Docker access
   mkdir -p ~/qcom-userspace-build/{src,out}
   cd ~/qcom-userspace-build

   git clone https://github.com/qualcomm-linux/docker-pkg-build.git
   ./docker-pkg-build/docker_deb_build.py --rebuild -d trixie

   cd src
   git clone https://github.com/qualcomm-linux/pkg-audioreach-pal.git
   cd pkg-audioreach-pal
   git checkout qli/debian/trixie
   cd ../..

   ./docker-pkg-build/docker_deb_build.py \
     --distro trixie \
     --source-dir "$PWD/src/pkg-audioreach-pal" \
     --output-dir "$PWD/out/pkg-audioreach-pal" \
     --no-update-check

Install locally built packages on the target
--------------------------------------------

Install the generated packages only when validating a local package change. Copy the packages to
the target by SSH or by ADB:

.. code-block:: bash

   # Copy packages to the target by SSH
   scp out/pkg-audioreach-pal/*.deb arduino@<target-ip>:/tmp/

   # Or copy packages to the target by ADB
   adb push out/pkg-audioreach-pal/*.deb /tmp

Then install them on the target and restart PipeWire:

.. code-block:: bash

   ssh arduino@<target-ip>
   sudo dpkg -i /tmp/*.deb
   sudo apt -f install
   systemctl --user restart pipewire

Collect logs with QXDM and QACT
-------------------------------

To connect the Ventuno Q to QXDM and QACT on a Windows host over TCP/IP, using Wi-Fi or Ethernet,
see :ref:`diag_over_wifi`.

Run a keyword spotting application
----------------------------------

To run the Arduino "Hey Arduino!" keyword spotting example with the PipeWire default source as the
microphone, see :ref:`ventunoq_pipewire_kws`.

Troubleshooting
===============

.. list-table::
   :header-rows: 1
   :widths: 22 30 48

   * - Issue
     - Check
     - Action
   * - APT package installation fails
     - Network, DNS, repository availability, and system time
     - Fix connectivity, run ``sudo apt update``, and retry the install.
   * - DKMS module does not build
     - Kernel headers and kernel version
     - Install ``linux-headers-$(uname -r)`` and rerun ``sudo dkms autoinstall -k "$(uname -r)"``.
   * - No headset sink or source appears
     - AudioReach package installation and PipeWire service status
     - Check ``wpctl status`` and ``systemctl --user status pipewire``, and reboot after setup.
   * - Playback or recording fails
     - Default sink and source selection
     - Set the defaults again using the IDs shown by ``wpctl status``.

References
==========

* `Arduino Linux Images <https://www.arduino.cc/en/software/linux-images/>`_
* `Arduino UNO Media Carrier <https://store.arduino.cc/products/uno-media-carrier>`_
* `Qualcomm Device Loader <https://softwarecenter.qualcomm.com/catalog/item/Qualcomm_Device_Loader>`_
* `DeepWiki: flashing images to hardware <https://deepwiki.com/vicharak-in/qcom-deb-images/2.3-flashing-images-to-hardware>`_
* `Android SDK Platform Tools <https://developer.android.com/tools/releases/platform-tools>`_
