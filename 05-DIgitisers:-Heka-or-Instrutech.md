Heka Electronik GmbH (www.heka.com)

The Heka EPC-9 and EPC-10 are a range of computer-controlled patch clamp amplifiers with a built-in laboratory interface unit attached to the computer via PCI interface cards or USB. Heka also support the Instrutech range of laboratory interface units: ITC-16, ITC-18, ITC-1600 and their own unit the LIH-88.

**Software installation**

1) Install the drivers supplied with your  EPC-9 or EPC-1o patch clamp or open the **Downloads > Patch Clamp** Amplifiers page on the Heka web site 

https://www.heka.com/downloads/downloads_main.html#down_pca

and download the **Drivers March 2014** zip file. Unzip the files to a folder then follow the instructions in **m_driverinstaller.pdf** file to install the drivers for your digitiser or patch clamp.

3) If you have an EPC-9 or EPC-10 patch clamp locate the calibration files SCALE-nnnnn.EPC and CFAST-nnnnn.EPC (where nnnn is your patch clamp serial number) and copy them to the WinEDR program folder (c:\program files\WinEDR).

4) Run WinWCP and select from the main menu **Setup > Laboratory Interface** to open the Laboratory Interface Setup dialog box. Then select your device from the list (Heka EPC-10, Heka EPC-10plus, Heka EPC-10-USB, Heka EPC-9, Heka ITC-16,  Heka ITC-18, Heka ITC-1600, Heka LIH-88).

<img width="418" height="151" alt="Image" src="https://github.com/user-attachments/assets/9cbaf97f-5c67-4569-9423-912d10c34f64" />

5) EPC-9/10 Panel Connections: If you have an EPC-9 or EPC-10 patch clamp, connect a BNC cable between Filter 2 and A/D Input 0.
   
**Instrutech ITC-16/18: I/O Panel Connections**

Signal input and output connections are made via the BNC sockets on the front of the ITC-16/18 units.

<img width="733" height="766" alt="Image" src="https://github.com/user-attachments/assets/50b4516b-ca4b-4ada-bef5-e2cf1de8055a" />

Note 1. An active-high TTL pulse on this input triggers the start of a stimulus program which has been set up with the External Stimulus Trigger = Y option. 

