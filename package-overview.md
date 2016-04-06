# Overview of CAVS Ped-Sim Packages

The CAVS Ped-Sim project was designed to be modular and consists of the following packages:

* Motion Tracking Package
* Data Recording and Playback Package
* Ambiance Package

### Motion Tracking Package

The Motion Tracking package contains all of the components responsible for tracking a user and updating the user's position in Unity. This includes communicating with a motion capture or Kinect system for positional tracking, updating the Camera Rig GameObject with the user's position, and maintaining the capture volume display. 

### Data Recording and Playback Package

The Data Recording and Playback package contains all of the components responsible for recording data about an environment and playing the data back for analysis. 

Read more [here](https://github.com/sweenr/ped-sim/wiki/Recording-and-Playback).

### Ambiance Package

The Ambiance package contains components for background audio and managing the day/night cycle for an environment. 