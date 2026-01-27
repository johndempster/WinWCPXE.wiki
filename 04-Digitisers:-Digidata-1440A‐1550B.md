Molecular Devices Corporation (www.moleculardevices.com)

The Molecular Devices Digidata 1440A - 1550B range of interfaces consists of self-contained, mains-powered digitiser units with BNC I/O sockets attached to the host computer via a USB 2.0 port. They support sampling rates up to 500 kHz (16 bit resolution) on up to 8 channels. They have a fixed input and output voltage range of +/-10V and support 8 analog and 8 digital output channels.

**Software Installation**

WinWCP uses Molecular Device's software libraries (AxDD1550.DLL, AxDD1550B.DLL or AxDD1550A.DLL) and device drivers for the Digidata 1440-1550 Series installed with the **PCLAMP 10.7.0** (or earlier) software package. _(NOTE. Currently (Jan 2026) WinEDR is incompatible with the PCLAMP 11 and later Digidata drivers, resulting in program crashes and failure to detect the Digidata device.)_

1) Download the installation file for PCLAMP 10.7.0 from 

https://support.moleculardevices.com/s/article/Axon-pCLAMP-10-Electrophysiology-Data-Acquisition-Analysis-Software-Download-Page

2) If a different version of PCLAMP is currently installed remove it.

3) Install the PCLAMP 10.7.0   software.

4) Reboot the computer.

5) Attach the Digidata interface unit to a USB port and turn it on.

6) Run WinWCP and select **Setup > Laboratory Interface** from the main menu to open the Laboratory Interface Setup dialog box. Then select your Digidata device from the Laboratory Interface list: Molecular Devices Digidata 1440, Molecular Devices Digidata 1550B, etc.

<img width="434" height="167" alt="Image" src="https://github.com/user-attachments/assets/4f4cc8d4-ed72-4e7d-a339-7daf4eaeaa94" />

**Input / Output Connections**

Signal input and output connections are made via the BNC sockets on the front of the Digidata 1440A digitiser unit.

<img width="581" height="882" alt="Image" src="https://github.com/user-attachments/assets/66dcbd41-f67b-4596-af83-c82402b8efb1" />

**Notes.**

a) The HumSilencer feature of the Digidata 1550A and B is not currently supported by WinEDR

b) When a recording is sweep manually terminated (by the user clicking the Stop button in the Record to Disk window) while WinEDR is waiting for an external START trigger pulse in the Ext Triggered recording mode, an additional trigger pulse must be applied to the Digidata START input to terminate recording.

c) Support for analog input channel re-mapping (in the AI Ch. column of the Input Channels table in the Input Channels & Amplifier Setup dialog box) is limited. Recording channels can only be remapped to HIGHER analog input numbers. 

