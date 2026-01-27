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

