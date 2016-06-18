Welcome to the VRGateway wiki!

## Goal:
VRGateway is a simple exercise code inspired from the DX11 Hello VR sample (See URL below).
I am using it as an way to learn OpenVR library for fun (and perhaps work one day).

Currently it has two modes.
* The Taiko VR Mode (using -taiko_vr command-line option)
This mode depends on a custom PPSSPP emulator running the "Taiko no Tatsujin" game. It displays the game in a huge VR screen and a big Taiko Drum in front of it. You can use the controller to hit the drum and simulate the real thing :)
It is far from perfect (collision detection issues) but it kind of works.
Please update the TAIKO.INI file with the path of your PPSSPP installation. (needed to verify the keyboard configuration)

* The VLC VR Mode. (using -vlc_vr command-line option and an optional -vlc_stereo_vr)
This mode capture the output window of VLC and display it on a huge VR Screen.
When the stereo option is selected and a Side by Side 3D Movie is playing in VLC you will get a real 3D Stereo effect in VR. (Now would you be willing to sit 1 or 2h with the VIVE on your head to see a movie that is another question)

## References:
* [Custom PPSSPP](https://github.com/llessieux/VRGateway/wiki/Custom-PPSSPP)

* [DirectX11 HelloVR](https://github.com/JamesBear/directx11_hellovr)

* [Windows Desktop Duplication API](https://msdn.microsoft.com/en-us/library/windows/desktop/hh404487(v=vs.85).aspx)