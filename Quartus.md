1. Install Windows 10 or Ubuntu 18.04.
1. [Install Quartus Lite 18.1](http://fpgasoftware.intel.com/18.1/?edition=lite&download_manager=direct&platform=windows). (I also downloaded but didn’t install ModelSim and Cyclone V files. Not sure if it’s necessary to download them. They seem to install as part of the Quartus install, but I don’t know if they’re bundled with Quartus or if the Quartus installer uses the files I downloaded.)
    * Windows: Install into `C:\`.
    * Linux: Quartus depends on Qt 4, which depends on libpng12.so (libpng 1.2). [Here's a link](https://www.bitsnbites.eu/installing-intelaltera-quartus-in-ubuntu-17-10/) with brief instructions on downloading, compiling, and installing libpng 1.2.
1. Unpack the system CD.
    1. Get it [here](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1046&PartNo=4). Look for “DE10-Nano CD-ROM” and get the one for your hardware version.
    1. If using Parallels, don’t unpack in Desktop, that’s shared with macOS and will cause problems later. Unpack in “Documents” or something.
1. Run `c:\intelFPGA_lite\18.1\quartus\bin64\quartus.exe`
1. Can use the System Builder (in the system CD, “Tools”, Windows-only) to generate a blank project that hits the specified ports.
1. Ctrl-L or click the blue arrow button to synthesize.
1. Plug the mini-USB into the left side of the DE10-Nano (other side from Ethernet).
1. Check “Device Manager” on Windows. Should see “JTAG cables”. Lawrence didn’t have to install any drivers for this to work.
1. Click the Programmer button (blue diamond with rainbow).
    1. Click “Hardware Setup” and choose “DE_SoC” from the drop-down. Close the window.
    1. Click “Auto-detect”. You might see a list of options for FPGA model. Pick the first one (already selected).
This will add two lines to the programmer interface, one for the HPS and one for the FPGA. Click the FPGA one and click “Change File”. Select the `.sof` file you compiled earlier.
    1. Select that row’s “Program/Configure” checkbox to make sure it’s on.
    1. Click “Start”.

See also [the Quartus User Guide: Design Optimization](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/ug/ug-qpp-design-optimization.pdf)

# Quartus workarounds

After selecting "IP Catalog" from the Tools menu, a separate window may not open.  Look for a pane entitled `IP Catalog` on the right side of the Quartus window; IP Catalog may already be open. 

When generating an IP Core with the MegaWizard, resize the window before you do anything else.  [Otherwise MegaWizard may hang](https://www.intel.com/content/www/us/en/programmable/support/support-resources/knowledge-base/tools/2018/why-does-the-megawizard-got-hang-.html).