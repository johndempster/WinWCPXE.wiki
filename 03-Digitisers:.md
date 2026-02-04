## CED 1401 Series

Cambridge Electronic Design Ltd. (www.ced.co.uk)

The CED 1401 series consists of an external microprocessor-controlled programmable laboratory interface units attached to the PC via a digital interface card or USB. There are 4 main types of CED 1401 in common use - CED 1401, CED 1401-plus, CED Micro-1401 and CED Power-1401. They are all fully supported WinEDR with the exception that only 4 analog input channels are available on the Micro1401 and that the maximum sampling rate and number of samples/sweep for the standard CED 1401 is substantially less than the others.

**Software installation**

Before WinEDR can use these interface units, the CED 1401 device driver (CED1401.SYS), support library (USE1432.DLL), and a number of 1401 command files  stored in the directory \1401 must be installed on the computer. The installation procedure is as following, but see CED documentation for details.

1) Install the CED interface card in a PC expansion slot and attach it to the CED 1401 via the ribbon cable supplied or attach to USB port for USB versions.

2) Download the CED 1401 Standard Windows Installer program (WINSUPP.EXE) from the CED web site (http://www.ced.co.uk/upu.shtml) and run it to install the CED1401.SYS device driver and 1401 commands.

3) Ensure that the CED 1401 is switched on, and then reboot your computer.

4) Select **Setup > Laboratory Interface** from the WinEDR main menu. If you have a CED 1401 with standard analog ±5V output voltage range, select **CED 1401 (16bit)(5V)** from the list of laboratory interface options. If you have a CED 1401 with a ±10V output voltage range, select **CED 1401 (16bit)(10V)**.

<img width="339" height="193" alt="Image" src="https://github.com/user-attachments/assets/76a7efeb-5ced-4eef-8bde-64aaa9405a55" />

**Inputs & Outputs**

<img width="687" height="892" alt="Image" src="https://github.com/user-attachments/assets/845328b6-6066-44b0-a966-0d1d6d5dd821" />

Note.1 Standard CED 1401 Only. Events Inputs 2, 3, and 4 must be connected together and connected to DAC Output 2, to synchronise A/D sampling, D/A waveform generation and digital pulse output for WinEDR’s Seal Test option and recording with stimulus pulse protocols.

Note 2. A TTL pulse on the Ext. Sweep Trigger input triggers the start of a recording sweep when Ext Trigger sweep trigger mode has been selected.

Note 3. An active-high TTL pulse on the Ext. Stimulus Trigger input triggers the start a stimulus program which has been set up with the External Stimulus Trigger = Y option.

**Troubleshooting tips**

Verify that the CED 1401 is working correctly, before investigating problems using WinEDR. Use the TRY1401W program to test the CED 1401.

WinEDR uses the commands, ADCMEMI.CMD, MEMDACI.CMD and DIGTIM.CMD with the CED 1401; ADCMEM.GXC, MEMDAC.GXC and DIGTIM.GXC with the CED 1401-plus; and ADCMEM.ARM, MEMDAC.ARM and DIGTIM.ARM with the CED Micro-1401. All three commands must be available within the \1401 directory.

**Power 1401** The digital pattern output command DIGTIM appears to behave differently on different versions of the Power 1401 resulting in the the digital output waveforms in a WinEDR stimulus protocol being produced incorrectly (On/Off levels are inverted and pulse durations are incorrect). This problem can be corrected by setting the CEDPOWER1401DIGTIMCOUNTSHIFT entry in the WinEDR lab interface.xml file in c:\WinEDR to 0.

Stop the WinEDR program (if it is running) and open the file c:\WinEDR\lab interface.xml with the Notepad text editor and search for the entry:

CEDPOWER1401DIGTIMCOUNTSHIFT>1</CEDPOWER1401DIGTIMCOUNTSHIFT

Change it to:

CEDPOWER1401DIGTIMCOUNTSHIFT>0</CEDPOWER1401DIGTIMCOUNTSHIFT

and save the file.

**Standard CED 1401** The performance of the original CED 1401 interface unit is very limited compared to later models. The number of samples/record is limited to a total of 8192 and the achievable sampling rate when stimulus pulses are being generated is limited to a maximum of around 20 kHz divided by the number of channels. In some circumstances, the sampling rate set by WinEDR can exceed the capabilities of the standard 1401, resulting in samples between mixed up between channels. This problem can be resolved by reducing the number of samples per record or by increasing the duration of the recording sweep. The CED 1401 ISA card default I/O port addresses are at 300H. Check that these do not conflict with other cards within the computer. The CED 1401 also makes use of DMA channel 1 and an IRQ channel (IRQ2). These may also conflict with other cards. Some standard 1401 appear to fail the DMA (direct memory access) test in TRY1401W and this also causes problems when running WinEDR. If this error occurs, disable the DMA channel, by clicking on the CED 1401 icon within the Windows Control Panel and un-checking the Enable DMA transfers check box.

## Digidata 1440A-1550B

Molecular Devices Corporation (www.moleculardevices.com)

The Molecular Devices Digidata 1440A - 1550B range of interfaces consists of self-contained, mains-powered digitiser units with BNC I/O sockets attached to the host computer via a USB 2.0 port. They support sampling rates up to 500 kHz (16 bit resolution) on up to 8 channels. They have a fixed input and output voltage range of +/-10V and support 8 analog and 8 digital output channels.

**Software Installation**

WinEDR uses Molecular Device's software libraries (AxDD1550.DLL, AxDD1550B.DLL or AxDD1550A.DLL) and device drivers for the Digidata 1440-1550 Series installed with the **PCLAMP 10.7.0** (or earlier) software package. _(NOTE. Currently (Jan 2026) WinEDR is incompatible with the PCLAMP 11 and later Digidata drivers, resulting in program crashes and failure to detect the Digidata device.)_

1) Download the installation file for PCLAMP 10.7.0 from 

https://support.moleculardevices.com/s/article/Axon-pCLAMP-10-Electrophysiology-Data-Acquisition-Analysis-Software-Download-Page

2) If a different version of PCLAMP is currently installed remove it.

3) Install the PCLAMP 10.7.0   software.

4) Reboot the computer.

5) Attach the Digidata interface unit to a USB port and turn it on.

6) Run WinEDR and select Setup > Laboratory Interface from the main menu to open the Laboratory Interface Setup dialog box. Then select your Digidata device from the Laboratory Interface list: Molecular Devices Digidata 1440, Molecular Devices Digidata 1550B, etc.

<img width="434" height="167" alt="Image" src="https://github.com/user-attachments/assets/4f4cc8d4-ed72-4e7d-a339-7daf4eaeaa94" />

**Input / Output Connections**

Signal input and output connections are made via the BNC sockets on the front of the Digidata 1440A digitiser unit.

<img width="581" height="882" alt="Image" src="https://github.com/user-attachments/assets/66dcbd41-f67b-4596-af83-c82402b8efb1" />

**Notes.**

a) The HumSilencer feature of the Digidata 1550A and B is not currently supported by WinEDR

b) When a recording is sweep manually terminated (by the user clicking the Stop button in the Record to Disk window) while WinEDR is waiting for an external START trigger pulse in the Ext Triggered recording mode, an additional trigger pulse must be applied to the Digidata START input to terminate recording.

c) Support for analog input channel re-mapping (in the AI Ch. column of the Input Channels table in the Input Channels & Amplifier Setup dialog box) is limited. Recording channels can only be remapped to HIGHER analog input numbers. 

## Heka or Instrutech
 
Heka Electronik GmbH (www.heka.com)

The Heka EPC-9 and EPC-10 are a range of computer-controlled patch clamp amplifiers with a built-in laboratory interface unit attached to the computer via PCI interface cards or USB. Heka also support the Instrutech range of laboratory interface units: ITC-16, ITC-18, ITC-1600 and their own unit the LIH-88.

**Software installation**

1) Install the drivers supplied with your  EPC-9 or EPC-1o patch clamp or open the **Downloads > Patch Clamp** Amplifiers page on the Heka web site 

https://www.heka.com/downloads/downloads_main.html#down_pca

and download the **Drivers March 2014** zip file. Unzip the files to a folder then follow the instructions in **m_driverinstaller.pdf** file to install the drivers for your digitiser or patch clamp.

3) If you have an EPC-9 or EPC-10 patch clamp locate the calibration files SCALE-nnnnn.EPC and CFAST-nnnnn.EPC (where nnnn is your patch clamp serial number) and copy them to the WinEDR program folder (c:\program files\WinEDR).

4) Run WinEDR and select from the main menu **Setup > Laboratory Interface** to open the Laboratory Interface Setup dialog box. Then select your device from the list (Heka EPC-10, Heka EPC-10plus, Heka EPC-10-USB, Heka EPC-9, Heka ITC-16,  Heka ITC-18, Heka ITC-1600, Heka LIH-88).

<img width="418" height="151" alt="Image" src="https://github.com/user-attachments/assets/9cbaf97f-5c67-4569-9423-912d10c34f64" />

5) EPC-9/10 Panel Connections: If you have an EPC-9 or EPC-10 patch clamp, connect a BNC cable between Filter 2 and A/D Input 0.
   
**Instrutech ITC-16/18: I/O Panel Connections**

Signal input and output connections are made via the BNC sockets on the front of the ITC-16/18 units.

<img width="733" height="766" alt="Image" src="https://github.com/user-attachments/assets/50b4516b-ca4b-4ada-bef5-e2cf1de8055a" />

Note 1. An active-high TTL pulse on this input triggers the start of a stimulus program which has been set up with the External Stimulus Trigger = Y option. 

## National Instruments

National Instruments Inc. (www.ni.com)

WinEDR is compatible with most National Instruments multifunction data acquisition cards or devices, including M, X, and E series cards. The USB-6341-BNC device is currently recommended. The National Instruments NIDAQ-MX device drivers must be installed before WinEDR can use the interface card. 

Software installation

1) Open the NIDAQ-MX driver download page on the National Instruments web site

https://www.ni.com/en/support/downloads/drivers/download.ni-daq-mx.html

and click DOWNLOAD to download and install the drivers.

2) Run **National Instruments > Measurement & Automation Explorer** from the Windows Programs menu. You should find the card listed under Devices & Interfaces.  Note the Device number (Dev1, Dev2 etc.) of the card.

<img width="467" height="277" alt="Image" src="https://github.com/user-attachments/assets/44e7b9aa-f045-421b-a123-b8b61d95deec" />

Right-click over the device and select **Self Test** to check that the device is functioning correctly. 

3) Select **Setup > Laboratory Interface** from the WinEDR main menu to open the Laboratory Interface Setup dialog box then select National Instruments (NIDAQ-MX) from the list of labo0ratory interface options. Select the device number of the card listed in the NI Devices & Interfaces list from the Device list (usually Dev1 if only one card is installed).

<img width="341" height="191" alt="Image" src="https://github.com/user-attachments/assets/c2ca2655-8d10-47bf-b51f-7812f790de11" />

Set the **A/D Input** mode to **Differential** unless you wish to use the **SE (Singled Ended)** input mode to digitise more than 8 analog input channels (if the device supports this). If you are using a BNC-2090 BNC input/output box, ensure that the SE/DI switches match WinEDR's A/D Input mode setting.

**Input/Output Connections**

Signal input and output from National Instruments PCI cards are made via 68 pin sockets on the rear of the card attached to BNC socket input/output panels (BNC-2110 or BNC-2090 ) or screw terminal panels by appropriate shielded cables available from National Instruments. USB Devices either have BNC connectors or screw terminals depending upon model.

<img width="708" height="838" alt="Image" src="https://github.com/user-attachments/assets/ec80fc17-644a-430a-9fc8-704f406ef78a" />

Note 1. An active-high TTL pulse on this input triggers the start a stimulus program which has been set up with the External Stimulus Trigger = Y option. The trigger signal is applied to PFI0 when the NIDAQ-MX interface library is in use (Laboratory Interface Card = National Instruments (NIDAQ-MX).

**USB-6000 to USB-6005 Devices**

The input/output connections for the low cost USB 6000-6005 devices are:

<img width="586" height="506" alt="Image" src="https://github.com/user-attachments/assets/d4e49524-e5c6-425f-af2a-b99cbad465bb" />

## Tecella Pico or Triton

Tecella LLC (www.tecella.com)

The Tecella Pico is a single-channel USB based computer controlled patch clamp/digitiser units. 

<img width="426" height="191" alt="Image" src="https://github.com/user-attachments/assets/f3d1b5f7-e361-45b2-99d5-7ab55b68b8b2" />

**Software installation**

1) Download and install the **Pico Driver Installer** from the Tecella downloads web page 

https://www.tecella.com/download.html


2) Select **Setup > Laboratory Interface** from WinEDR's main menu to open the Laboratory Interface Setup dialog box then select **Tecella Triton/Triton+/Pico** from the laboratory interface options list.

<img width="368" height="195" alt="Image" src="https://github.com/user-attachments/assets/765f463e-fdd6-43fc-aca5-c718fa62f2a2" />

3) Select Setup > and select as the Amplifier#1.




Note. WinEDR also supports the Triton and Triton-plus multichannel patch clamps using the Triton/Flex **64 Bit Drivers**.

Axon Instruments Inc. (now owned by Molecular Devices, www.moleculardevices.com)

The Digidata 1320 Series (1320A, 1322) interfaces consist of self-contained, mains-powered digitiser units with BNC I/O sockets attached to the host computer via a SCSI (Small Computer Systems Interface) interface card and cable. The 1322A supports sampling rates up to 500 kHz (16 bit resolution) on up to 16 channels. It has a fixed input and output voltage range of 10V and supports 4 digital output channels.

**NOTE. Due to the absence of SCSI interface support on 64 bit versions of Windows, the Digidata 1320 Series of devices is only supported on Windows 7 (32 bit) or Windows XP.**

**Software Installation**

WinEDR uses Axon’s standard software library (AxDD132x.DLL) for the Digidata 1320 Series. Details for steps (1)-(5) can be found in Axon’s Digidata 1320 Series Operator’s Manual.

## Axon 1322A

1) Install the Axon SCSI card in a PCI expansion slot.

2) Attach the Digidata 1320 to the SCSI card and switch on the computer and 1320.

3) Install the AxoScope software supplied with the Digidata 1320 and reboot the computer.

4) Run AxoScope to ensure that the software installed OK.

5) Select **Setup > Laboratory Interface** from WinEDR's main menu to open the Laboratory Interface Setup dialog then select **Axon Instruments (Digidata 132X)** from the laboratory interface list.

<img width="341" height="191" alt="Image" src="https://github.com/user-attachments/assets/76057dcc-f179-4e22-90c0-6530419b2904" />

**Signal input / output connections**

Signal input and output connections are made via the BNC sockets on the front of the Digidata 1320 Series digitiser unit.

<img width="697" height="690" alt="Image" src="https://github.com/user-attachments/assets/5df2dfa7-d40f-47df-b72e-82767619d075" />

Note 1. An active-high TTL pulse on this input triggers the start a stimulus program which has been set up with the External Stimulus Trigger = Y option. 

Note 2. The Digidata 1320 Series only supports 4 digital output lines.

**Troubleshooting**

When multiple analog input channels are being sampled and the sampling interval is greater than 10 ms, samples get mixed up between channels. This problem can be seen to occur also with AxoScope, suggesting a bug in the Digidata 1320 firmware or AXDD132X.DDL library. The only limited solution at present is to increase the number of samples per record to ensure that the sampling interval is less than 10 ms.








