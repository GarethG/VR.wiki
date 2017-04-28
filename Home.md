Welcome to the VR wiki!


Installing
You need the EXACT nvidia version spelled out in the readme for vr for linux. To get this you need to use a ppa. But you need to asign the ppa a higher priority in apt so that it uses the ppa rather than normal sources.

do this by adding to the following file in /etc/apt/sources.list.d
CHECK FORMATING

Package:  libcuda1-375
Pin: release o=LP-PPA-mamarley-nvidia-dev
Pin-Priority: 1000

Package:  nvidia-375
Pin: release o=LP-PPA-mamarley-nvidia-dev
Pin-Priority: 1000

Package:  nvidia-375-dev
Pin: release o=LP-PPA-mamarley-nvidia-dev
Pin-Priority: 1000

Package:  nvidia-libopencl1-375
Pin: release o=LP-PPA-mamarley-nvidia-dev
Pin-Priority: 1000

Package:  nvidia-opencl-icd-375
Pin: release o=LP-PPA-mamarley-nvidia-dev
Pin-Priority: 1000


Outlined in https://github.com/ValveSoftware/SteamVR-for-Linux/issues/3

OPt into steam beta
Steamvr must be beta

run steam as STEAM_RUNTIME_PREFER_HOST_LIBRARIES=0 steam

might have to turn off hdmi out via xrandr

Useful links
https://github.com/robosavvy/vive_ros/issues/10
