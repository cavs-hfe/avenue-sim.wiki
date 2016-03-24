# New Lab Startup Checklist

The simulator consists of three main parts:

* A Unity environment that contains the CAVS packages
* A VR head mounted display
* A motion tracking system

To start-up a new simulator lab, you need to build or purchase each of these items. Examples of each are provided below.

## Unity Environment

<http://unity3d.com/get-unity>

This is both the cheapest and the hardest item on the list. The simulator is build around a Unity 5 environment. Starting with Unity 5, Unity 3D has made the Personal edition a fully-featured development engine. There are some limitations but none that affect the ability to use and develop for the simulator. 

After downloading Unity, you need to [[create your environment|create-environment]] and [[import the CAVS packages|import-cavs-packages]]. See their respective pages for more information.

## VR Head-Mounted Display

Currently, the simulator only supports the Oculus Rift and has been tested with the DK2. Support for the consumer Oculus Rift, HTC Vive, and Samsung Gear VR are in the works. A comparison of the head-mounted displays is below.

### Oculus Rift

$630, shipped from <https://www.oculus.com/en-us/rift/>

The first available modern VR display, the Oculus Rift is likely the first item that comes to mind when you think about a VR display. The kit consists of the headset, a position tracking camera, a Bluetooth remote, and an Xbox One controller. While the system contains a position tracking camera, the range of the tracking is limited and is more suited for a sitting, stationary configuration and does not support free movement. 

### HTC Vive

![HTC Vive](https://www.htcvive.com/managed-assets/shared/desktop/vive/product-family-steamlogo.png)

$830, shipped from <https://www.htcvive.com/us/>

The HTC Vive is similar to the Oculus in that the core of the system is a 3D head-mounted display. However, the Vive has a few key features that set it apart from the Rift and justify it's higher price point. First, the tracking system that comes with the Vive, based around their "Lighthouse" sensors, is able to cover a roughly 3m x 3m square area. This allows for a decent amount of movement while using the Vive. Second, it comes with tracked hand-held controllers. These controllers act as both hand position tracking and input for the simulator. Finally, the Vive headset itself contains a front-facing camera that is part of a feature called Chaperone that helps prevent you from running into furniture or other objects inside your capture volume.

### Samsung Gear VR

![Gear VR](http://ecx.images-amazon.com/images/I/916%2Bqqjdl7L._SL1500_.jpg)

$99, shipped from <https://www.oculus.com/en-us/gear-vr/> +
Samsung Galaxy S6, S7, or Note 5, sold separately

The Gear VR differs from the Rift and Vive by not being an all-in-one solution. The Gear VR itself is only a holder for a Samsung Galaxy phone or phablet. The phone provides the display, sensors, and processing power needed to drive the VR experience. While this does provide the benefit of being a completely wireless solution, the downside is the processing and graphics power of a cell phone is drastically lower than that of a VR-capable PC.  

## Motion Tracking System

Currently, the simulator supports using either a Microsoft Kinect or Motion Analysis mocap system for position tracking in the simulator. We will soon support using a Vicon mocap system, as well as the Vive's Lighthouse system.

### Microsoft Kinect

$99, Kinect sensor shipped from <http://www.amazon.com/Xbox-Kinect-Sensor-Dance-Central-Spotlight/dp/B00NMST9G8> +   
$49, Kinect PC adapter shipped from <http://www.amazon.com/Kinect-Adapter-Windows-xbox-one/dp/B00NMSHT7E>

The Microsoft Kinect is an accessory initially designed for the Xbox One as a low-cost, markerless motion capture system for video games. This system is capable of tracking 25 joint positions in 3D space, which is used as input into the simulator to track users as they move around the environment. The downside of this system is that the usable tracked area is limited to a rhombus sized area less than nine square meters in area.

### Motion Analysis Motion Capture System

$$$

The simulator currently supports streaming data from our Motion Analysis mocap system. The simulator connects to the mocap controller PC via a network connection and streams live data from the system. The benefit of this system is that it covers a much larger area, approximately 3m x 8m. 

### Vicon Motion Capture System

$$$

We are currently in the process of procuring a Vicon motion capture system and will pursue integrating it in a similar manner to the Motion Analysis system.
