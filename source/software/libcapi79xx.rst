=====================================
Installing AFE79xx support for dSDR
=====================================

dSDR requires the proprietary ``libcapi79xx`` runtime plugin. dSDR will not
work unless this package is installed. The plugin is distributed separately
from ``usdr-lib``.

System requirements
===================

Prebuilt packages are available for the following Ubuntu releases:

* Ubuntu 20.04 Focal
* Ubuntu 22.04 Jammy
* Ubuntu 24.04 Noble
* Ubuntu 26.04 Resolute

Both AMD64 and ARM64 architectures are supported.

Determine the Ubuntu release codename:

.. code-block:: sh

    lsb_release --codename --short

If ``lsb_release`` is not installed, read the codename from
``/etc/os-release`` instead:

.. code-block:: sh

    . /etc/os-release
    echo "$VERSION_CODENAME"

Determine the package architecture:

.. code-block:: sh

    dpkg --print-architecture

The command should report either ``amd64`` or ``arm64``.

Add the uSDR repository
=======================

``libcapi79xx`` depends on ``usdr-lib``. Add the Wavelet Lab PPA before
installing ``libcapi79xx``:

.. code-block:: sh

    sudo add-apt-repository ppa:wavelet-lab/usdr-lib
    sudo apt update

Download ``libcapi79xx``
========================

Download the package matching the Ubuntu release and system architecture from
the `libcapi79xx latest release
<https://github.com/wavelet-lab/usdr-releases/releases/latest>`_.

Access to the release repository may require signing in to an authorized
GitHub account.

For example, if the latest release is version ``1.0.0``, a system running
Ubuntu 26.04 on AMD64 requires:

.. code-block:: text

    libcapi79xx_1.0.0~resolute0_amd64.deb

The version number may differ in newer releases. Use the exact file name shown
on the release page in the commands below.

Download the corresponding ``.deb.sha256`` file as well.

Verify the package
==================

Place the package and its checksum file in the same directory, then run:

.. code-block:: sh

    sha256sum --check libcapi79xx_1.0.0~resolute0_amd64.deb.sha256

Replace the file name with the package selected for the target system. A
successful verification produces output similar to:

.. code-block:: text

    libcapi79xx_1.0.0~resolute0_amd64.deb: OK

Do not install the package if checksum verification fails.

Install the package
===================

Open a terminal in the directory containing the downloaded package and install
it using APT:

.. code-block:: sh

    sudo dpkg -i libcapi79xx_1.0.0~resolute0_amd64.deb

Replace the file name with the package appropriate for the target system.
Using APT instead of ``dpkg -i`` allows required dependencies to be installed
automatically.

Verify the installation
=======================

Verify that the package is installed:

.. code-block:: sh

    dpkg-query --show libcapi79xx

List the files installed by the package:

.. code-block:: sh

    dpkg -L libcapi79xx

After successful installation, restart the application that uses dSDR.

.. _dsdr-environment-variables:

Environment variables
=====================

``usdr-lib`` automatically uses the runtime library and reference configuration
files installed by the ``libcapi79xx`` package. Environment variables are not
normally required.

Custom locations can still be specified when necessary:

.. code-block:: sh

    export AFECAPI=/custom/path/libcapi79xx.so
    export AFECFG_PATH=/custom/path/refs

``AFECAPI`` overrides the path to the runtime library. ``AFECFG_PATH``
overrides the directory containing the AFE79xx reference configuration files.

Unset these variables to restore the package defaults:

.. code-block:: sh

    unset AFECAPI
    unset AFECFG_PATH

Selecting a dSDR profile
------------------------

Set ``AFE_PROFILE`` before launching the application to select the dSDR
channel layout and base sample rate. The dSDR driver selects the corresponding
AFE79xx reference configuration file and passes its path to ``libcapi79xx``.

.. code-block:: sh

    export AFE_PROFILE=4RX_4TX_2FB_491.52

The ``afe_profile`` device parameter takes precedence over ``AFE_PROFILE``.
If neither is set, dSDR uses ``4RX_4TX_491.52``. Profile names are
case-sensitive. An empty or unknown value causes device initialization to
fail with ``-EINVAL``.

.. list-table::
    :header-rows: 1

    * - Profile
      - Base rate (MS/s)
      - Channel layout
      - FPGA mode required by the driver
    * - ``4RX_4TX_491.52``
      - 491.52
      - 4 RX and 4 TX, one NCO per path. Default profile.
      - Fixed 4×4 at 491.52 MS/s or any dynamic mode below
    * - ``4RX_4TX_368.64``
      - 368.64
      - 4 RX and 4 TX, one NCO per path
      - Dynamic 4×4, 8×4, or 8×8
    * - ``8RX_8TX_368.64``
      - 368.64
      - 8 logical RX and 8 logical TX, two NCOs per physical path in each direction
      - Dynamic 8×8
    * - ``8RX_4TX_368.64``
      - 368.64
      - 8 logical RX with two NCOs per physical RX path, and 4 TX with one NCO per TX path
      - Dynamic 8×4 or 8×8
    * - ``4RX_4TX_2FB_491.52``
      - 491.52
      - 4 RX and 4 TX, with feedback channels FB0 and FB1
      - Dynamic 8×4 or 8×8
    * - ``4RX_4TX_2FB_368.64``
      - 368.64
      - 4 RX and 4 TX, with feedback channels FB0 and FB1
      - Dynamic 8×4 or 8×8
    * - ``4RX2FBRX_4TX_368.64``
      - 368.64
      - 4 RX and 4 TX, with feedback channels FB0 and FB1
      - Dynamic 8×4 or 8×8

The FPGA mode is written as RX DSP channels × TX DSP channels. A dynamic
mode lets the driver select the base rate on FPGA images with GTH
transceivers. The driver currently skips rate reconfiguration on GTY.

The physical feedback inputs on the board are labeled FB0 and FB1. These
labels stay the same across profiles. The driver uses profile-specific
logical channel names to select feedback channels.

* In the ``4RX_4TX_2FB`` profiles, ``f0`` and ``f2`` map to FB0, while
  ``f1`` and ``f3`` map to FB1.

All profiles use JESD204C. The three feedback profiles are designated for
AFE7950 in the driver's profile table. During initialization, the driver checks
the JESD mode, the fixed firmware rate where applicable, and the number of
available FPGA DSP channels.

To restore the default profile, remove any ``afe_profile`` device parameter,
run ``unset AFE_PROFILE``, and restart the application from the same shell.

Troubleshooting
===============

If ``usdr-lib`` cannot find the runtime plugin, first confirm that the package
is installed:

.. code-block:: sh

    dpkg-query --show libcapi79xx
    dpkg -L libcapi79xx

Check whether custom environment variables are overriding the installed
locations:

.. code-block:: sh

    printenv AFECAPI
    printenv AFECFG_PATH

If either variable points to an old build directory, unset it and restart the
application:

.. code-block:: sh

    unset AFECAPI
    unset AFECFG_PATH

Remove the package
==================

To remove ``libcapi79xx``:

.. code-block:: sh

    sudo apt remove libcapi79xx

Licensing
=========

``libcapi79xx`` is proprietary and confidential Wavelet Lab software.

Unauthorized copying, modification, distribution, sublicensing, or use is
prohibited without prior written permission from Wavelet Lab.
