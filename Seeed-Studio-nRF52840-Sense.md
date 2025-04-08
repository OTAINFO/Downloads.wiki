
<img src="https://github.com/OTAINFO/Downloads/blob/main/images/OTAinfo_logo_wo_taglines.png" alt="Image description" width="200" height="150">

## Deployment and Use OTAinfo HAL Document

 <b>Not to be used in  production</b>
 <p>Version 1.0.3</p>
 <p>Published: 23rd September 2024   Expires: 31st October, 2025</p>


## Scope
<p>The document is for the non production version of OTAinfo HAL (Hardware Abstraction Layer) for Seeed Studio XIAO nRF52840 Sense on Zephyr. For production level version <b>Contact us on [slack](https://join.slack.com/t/hal-fpo6396/shared_invite/zt-2swttq21s-IBozsESCoDnMt2N3QYRKRg) or email us: akshay@otainfo.com </b>. OTAinfo HAL will abstract:

(a) Sensors: Gyroscope, Accelerometer & Temperature sensor and

(b) Communication: Bluetooth. 

A pull mechanism is used to get current reading from sensors. The pull is initiated by the Bluetooth connected device. All sensor readings are exposed as one  Bluetooth service.</p>


## Goal

<p>Provide an easy to use experience for IoT solution development companies.  Using <b>OTAinfo</b>, companies can reduce porting time for new devices from months to minutes.</p>

## Contents of Package

|File|Description|
|----|-----------|
|Seeed_studio_xiao_nRF52840_sense.zip|Contains the HAL -required  object and configuration files.|
|main.c|Sample code to learn how to use OTAinfo HAL|
|hal_02_seed_studio_xiao_nrf52840_sense.c.obj|Object file that needs to be linked during build process|
|hal_02_seed_studio_xiao_nrf52840_sense.h|HAL  header file|
|CMakeLists.txt|Sample to demonstrate how to include the OTAinfo file(s)|
|prj.conf|Working sample provided|
|sample.yaml|Working sample provided|

## Environment

### Zephyr
Version file

>`VERSION_MAJOR = 3`
>
>`VERSION_MINOR = 6`
>
>`PATCHLEVEL = 99`
>
>`VERSION_TWEAK = 0`
>
>`EXTRAVERSION =`
 
### Commit

>`commit 859cc2f1feec93132e06753278be02889418333f (HEAD -> main, origin/main, origin/HEAD)`
>
>`Author: Johann Fischer <johann.fischer@nordicsemi.no>`
>
>`Date:   Mon Dec 4 11:43:29 2023 +0100 
Or  later`


### West

>`West version: v1.2.0 or later`


### Character Encoding

>`UTF-8`
>
>_Note:UTF-8 format must be used on all receivers._




## How to install Zephyr?

Follow the installation instructions on the Zephyr [Installation page](https://docs.zephyrproject.org/latest/develop/getting_started/index.html).


## How to Download OTAinfo HAL?

The HAL can be downloaded as a zip file: [OTAInfo_seeed_Studio_XIAO_nRF52840_Sense.zip.](https://github.com/OTAINFO/Downloads/blob/main/Zephyr/Seeed_Studio/XIAO_nRF52840_sense/OTAinfo_Seeed_Studio_XIAO_nRF52840_Sense.zip)
Click the download button on the provided link.
![](https://github.com/OTAINFO/Downloads/blob/main/images/Seeed_Studio_Download_help.png)

## Where do I compile and deploy?

>`Unzip the folder to extract the OTAinfo-02-001 directory (complete contents shown in Appendix B).`
>
>`Copy this folder inside Zephyr (it can be placed as a sibling to the samples folder in the Zephyr deployment).`
>
>`If necessary, you can rename OTAinfo-02-001.`

### From the CLI inside Zephyr, run:

>`west build -b xiao_ble/nrf52840/sense [folder name | OTAinfo-02-001]`

The build will generate a **_zephyr.uf2_** file in **build/zephyr/** folder.

### To Deploy:

>1. Plug the XIAO nRF52840 board into the computer.
>
>2. Double-click the RST button to set the device into UF2 bootloader mode.
>
>3. [On Mac]Open the Finder window; the XIAO nRF52840 will show up as a USB drive. 
>
>4. Drag and drop the **_zephyr.uf2_** file onto this drive.
>
>5. The XIAO nRF52840 will deploy and reset. Deployment is **complete**.


## How do I know service has started?

* Use a serial monitor (from IDE or independent application) to connect to the USB port where the XIAO nRF52840 is connected. It should display a message confirming the service has started.

![](https://github.com/OTAINFO/Downloads/blob/main/images/Seeed_Studio_Message_Display.png)

* The Bluetooth client can connect, and data from the sensors is fetched on demand.
* Use the nRF Connect mobile app to fetch data from the XIAO nRF52840.


## Instructions for nRF Connect

>1. Install the app on your mobile device (iPhone is used for this demo).

<img src="https://github.com/OTAINFO/Downloads/blob/main/images/nRF_Connect-iPhone-App-Store.png" alt="." width="300" height="350">

> _Install the app on your cell phone._

>2. Open the app; the scanner will detect nearby Bluetooth devices.
>3. Connect with OTAinfo999.
>4. To view the data, you may need to change the format to UTF-8.


On opening the app, the scanner will pick up nearby Bluetooth devices. Connect with OTAinfo999. 


<img src="https://github.com/OTAINFO/Downloads/blob/main/images/nRF_App_BT_scan_list_page.png" alt="Image description" width="300" height="500">

_To view the data, the user might have to change the format to UTF-8. Watch the [video](https://youtube.com/shorts/mQuHjfsq3bg?feature=share) for better understnading._




<img src="https://github.com/OTAINFO/Downloads/blob/main/images/nRF_App_operations_help.png" width="500" height="500">


### Appendix A

CMakeLists.txt

![](https://github.com/OTAINFO/Downloads/blob/main/images/CMakeLists.txt_.png)


### Appendix B

![](https://github.com/OTAINFO/Downloads/blob/main/images/Seeed_Studio_project_directory_structure.png)


<b>Contact us on [slack](https://join.slack.com/t/hal-fpo6396/shared_invite/zt-2swttq21s-IBozsESCoDnMt2N3QYRKRg) if you have any questions.</b>