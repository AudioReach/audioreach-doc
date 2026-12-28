.. AudioReach Documentation documentation master file, created by
   sphinx-quickstart on Sat May 23 09:23:51 2020.
   You can adapt this file completely to your liking, but it should at least
   contain the root `toctree` directive.

AudioReach\ :sup:`TM` Documentation
====================================================
Welcome to AudioReach

Announcements
*************
* (12/28/2026): Two platform updates have been released:

	* The new :ref:`ventuno_q` platform reference guide covers bringing up AudioReach on the Arduino Ventuno Q.
	  It runs on the published Arduino Debian image with PipeWire as the audio server, and covers
	  playback and record use-cases with ``pw-play`` and ``pw-record``.
	* The :ref:`raspberry_pi4` platform reference guide now covers an audio capture (record) use-case
	  using the Codec Zero HAT, including the device tree changes and mixer settings needed to record with ``agmcap``.

* (6/26/2026): AudioReach now supports the NXP i.MX 8M Plus EVK, with the AudioReach Engine running on the HiFi ADSP
  under Zephyr OS and the rest of the AudioReach stack running on Linux. For more details, please refer to the
  :ref:`imx8m_plus` platform reference guide.

* (5/7/2026): The newly added :ref:`alsa_lib_using_audioreach` guide covers how to use ALSA lib with AudioReach to realize audio use-cases.

Table of Contents
*****************************************

.. toctree::
   :maxdepth: 2

   sdk_overview
   design/index.rst
   api/index.rst
   dev/index.rst
   arc/index.rst
   platform/index.rst
   
Indices and tables
****************************************

* :ref:`genindex`
* :ref:`modindex`
* :ref:`search`
