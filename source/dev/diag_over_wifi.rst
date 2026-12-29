.. _diag_over_wifi:

Connecting a Device to QXDM and QACT over TCP/IP (Wi-Fi or Ethernet)
####################################################################

.. contents::
   :local:
   :depth: 2

This guide describes how to connect a target device to QXDM and ARC (also known as QACT) on a
Windows host machine over a TCP/IP network connection. The connection can be Wi-Fi or Ethernet. The
device sends its diagnostic (diag) traffic over TCP to a server that QUTS runs on the host, and QXDM
or QACT then connect to the device through QUTS.

Prerequisites
=============

* A Windows host machine with the following tools installed from the
  `Qualcomm Software Center <https://softwarecenter.qualcomm.com/>`_:

  * The latest version of QUTS.
  * The latest version of QXDM.
  * The latest version of ARC (also known as QACT), which is QACT 8.3 at the time of writing. For
    installing ARC, see :ref:`steps_to_install_arc`.

* The device and the host machine on the same network, over Wi-Fi or Ethernet. When using Wi-Fi,
  connect both to the same Wi-Fi network. A mobile hotspot is a quick and easy option. When using
  Ethernet, connect both to the same wired network.
* Access to a shell on the device, for example through ADB, SSH, or a serial console.

Prepare the device
==================

The device runs the diag router service, and ``diag_socket_log`` forwards the diag traffic to the
host. Verify that the service is running:

.. code-block:: bash

   systemctl status qcom-diag-router

On a Debian-based image, install the ``qcom-diag`` package, which provides ``diag_socket_log``:

.. code-block:: bash

   sudo apt install qcom-diag

Make the device available in QUTS
=================================

#. Make sure the host machine and the device are on the same network, either the same Wi-Fi
   network or the same Ethernet network.

#. On the host machine, note the PC IP address using the ``ipconfig`` command.

#. On the device, note the IP address of the interface in use, Wi-Fi or Ethernet, using
   ``ip addr``. From the host, the same can be done with ``adb shell ifconfig``.

#. Ping the device IP address from the host machine to make sure that the device is visible:

   .. code-block:: bat

      ping <device-ip>

#. Open the QUTS Status App and click **Configure TCP server** on the toolbar.

   .. figure:: images/diag_over_wifi/quts_configure_tcp_server.png
      :figclass: fig-center
      :scale: 100%

      QUTS Status App toolbar

   In the TCP SERVER window, click **ADD** to add a TCP server with port ``2500``. The port is
   then listed in the window.

   .. figure:: images/diag_over_wifi/quts_tcp_server_port.png
      :figclass: fig-center
      :scale: 70%

      QUTS TCP server on port 2500

#. On the device, set diag to use the network connection by running ``diag_socket_log``:

   .. code-block:: bash

      sudo diag_socket_log -a <pc-ip> -p <port> -c 1

   Here ``-a`` is the IP address of the host machine, ``-p`` is the port number that was
   configured in QUTS, and ``-c 1`` selects channel 1 (the modem channel). For example, with a host
   at ``192.168.1.10`` and the port configured above:

   .. code-block:: bash

      sudo diag_socket_log -a 192.168.1.10 -p 2500 -c 1

#. Verify that the new device is now listed in QUTS, as a TCP server entry on the configured port.

   .. figure:: images/diag_over_wifi/quts_device_connected.png
      :figclass: fig-center
      :scale: 100%

      Device connected to the QUTS TCP server on port 2500

Connect QXDM and QACT
=====================

QXDM and QACT connect to the device through the QUTS TCP server port that was configured above
(``2500`` in the example).

Connect QACT
------------

#. Open QACT and click **Connection Configuration** on the start page. The QACT version is shown
   in the lower-right corner of the start page.

   .. figure:: images/diag_over_wifi/qact_start_page.png
      :figclass: fig-center
      :scale: 50%

      QACT start page

#. In the Connection Configuration Manager, select the device under **Available Devices** and
   click **Connect**. The device is listed with its name, the QUTS TCP server port, and the
   address of the device.

   .. figure:: images/diag_over_wifi/qact_connection_manager.png
      :figclass: fig-center
      :scale: 100%

      QACT Connection Configuration Manager

.. QXDM connection steps and screenshot to be added.

Troubleshooting
===============

If the device cannot be pinged from the host, or the device does not show up in QUTS, check the
network profile of the connection on the host machine. Windows applies stricter firewall rules to
networks that are set to the Public profile, which can block the ping and the incoming TCP
connection from the device. To fix this, open the Wi-Fi settings on the host machine, double-click
the Wi-Fi network that is in use, and set the network profile to **Private**. The same steps apply
when using a mobile hotspot. When using Ethernet, open the Ethernet settings on the host machine and
set the network profile of the connection that is in use to **Private**.

.. figure:: images/diag_over_wifi/wifi_network_profile_private.png
   :figclass: fig-center
   :scale: 100%

   Wi-Fi network profile set to Private
