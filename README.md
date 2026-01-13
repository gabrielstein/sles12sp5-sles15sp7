 How to do a major version  upgrade  SUSE Linux Enterprise 12 SP5 to SUSE Linux Enterprise 15 SP7

Based on: https://documentation.suse.com/multi-linux-manager/5.1/en/docs/client-configuration/client-upgrades-major.html


1. Download the SUSE Linux Enterprise 15 SP7 image (aka iso) at the Customer Center Portal(SCC)
2. Import the installation data from the iso with the command below:

´´´´
mgradm distribution copy <image_name>.iso <image_name>

´´´´
Please take a note of the installation path in the end of this process, you will need it for the declation from the distribution on MLM WebUI.

...

WiP
