Axon Instruments Inc. (now owned by Molecular Devices, www.moleculardevices.com)

The Digidata 1320 Series (1320A, 1322) interfaces consist of self-contained, mains-powered digitiser units with BNC I/O sockets attached to the host computer via a SCSI (Small Computer Systems Interface) interface card and cable. The 1322A supports sampling rates up to 500 kHz (16 bit resolution) on up to 16 channels. It has a fixed input and output voltage range of 10V and supports 4 digital output channels.

**NOTE. Due to the absence of SCSI interface support on 64 bit versions of Windows, the Digidata 1320 Series of devices is only supported on Windows 7 (32 bit) or Windows XP.**

**Software Installation**

WinWCP uses Axon’s standard software library (AxDD132x.DLL) for the Digidata 1320 Series. Details for steps (1)-(5) can be found in Axon’s Digidata 1320 Series Operator’s Manual.

1) Install the Axon SCSI card in a PCI expansion slot.

2) Attach the Digidata 1320 to the SCSI card and switch on the computer and 1320.

3) Install the AxoScope software supplied with the Digidata 1320 and reboot the computer.

4) Run AxoScope to ensure that the software installed OK.

5) Select **Setup > Laboratory Interface** from WinWCP's main menu to open the Laboratory Interface Setup dialog then select **Axon Instruments (Digidata 132X)** from the laboratory interface list.

<img width="341" height="191" alt="Image" src="https://github.com/user-attachments/assets/76057dcc-f179-4e22-90c0-6530419b2904" />

**Signal input / output connections**

Signal input and output connections are made via the BNC sockets on the front of the Digidata 1320 Series digitiser unit.

<img width="697" height="690" alt="Image" src="https://github.com/user-attachments/assets/5df2dfa7-d40f-47df-b72e-82767619d075" />

Note 1. An active-high TTL pulse on this input triggers the start a stimulus program which has been set up with the External Stimulus Trigger = Y option. 

Note 2. The Digidata 1320 Series only supports 4 digital output lines.

**Troubleshooting**

When multiple analog input channels are being sampled and the sampling interval is greater than 10 ms, samples get mixed up between channels. This problem can be seen to occur also with AxoScope, suggesting a bug in the Digidata 1320 firmware or AXDD132X.DDL library. The only limited solution at present is to increase the number of samples per record to ensure that the sampling interval is less than 10 ms.