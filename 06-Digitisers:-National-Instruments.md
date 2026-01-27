National Instruments Inc. (www.ni.com)

WinWCP is compatible with most National Instruments multifunction data acquisition cards or devices, including M, X, and E series cards. The USB-6341-BNC device is currently recommended. The National Instruments NIDAQ-MX device drivers must be installed before WinWCP can use the interface card. 

**Software installation**

1) Open the NIDAQ-MX driver download page on the National Instruments web site

https://www.ni.com/en/support/downloads/drivers/download.ni-daq-mx.html

and click DOWNLOAD to download and install the drivers.

2) Run **National Instruments > Measurement & Automation Explorer** from the Windows Programs menu. You should find the card listed under Devices & Interfaces.  Note the Device number (Dev1, Dev2 etc.) of the card.

<img width="467" height="277" alt="Image" src="https://github.com/user-attachments/assets/44e7b9aa-f045-421b-a123-b8b61d95deec" />

Right-click over the device and select **Self Test** to check that the device is functioning correctly. 

3) Select **Setup > Laboratory Interface** from the WinWCP main menu to open the Laboratory Interface Setup dialog box then select National Instruments (NIDAQ-MX) from the list of labo0ratory interface options. Select the device number of the card listed in the NI Devices & Interfaces list from the Device list (usually Dev1 if only one card is installed).

<img width="341" height="191" alt="Image" src="https://github.com/user-attachments/assets/c2ca2655-8d10-47bf-b51f-7812f790de11" />

Set the **A/D Input** mode to **Differential** unless you wish to use the **SE (Singled Ended)** input mode to digitise more than 8 analog input channels (if the device supports this). If you are using a BNC-2090 BNC input/output box, ensure that the SE/DI switches match WinEDR's A/D Input mode setting.

**Input/Output Connections**

Signal input and output from National Instruments PCI cards are made via 68 pin sockets on the rear of the card attached to BNC socket input/output panels (BNC-2110 or BNC-2090 ) or screw terminal panels by appropriate shielded cables available from National Instruments. USB Devices either have BNC connectors or screw terminals depending upon model.

<img width="708" height="838" alt="Image" src="https://github.com/user-attachments/assets/ec80fc17-644a-430a-9fc8-704f406ef78a" />

Note 1. An active-high TTL pulse on this input triggers the start a stimulus program which has been set up with the External Stimulus Trigger = Y option. The trigger signal is applied to PFI0 when the NIDAQ-MX interface library is in use (Laboratory Interface Card = National Instruments (NIDAQ-MX).

**USB-6000 to USB-6005 Devices**

The input/output connections for the low cost USB 6000-6005 devices are:

<img width="586" height="506" alt="Image" src="https://github.com/user-attachments/assets/d4e49524-e5c6-425f-af2a-b99cbad465bb" />






