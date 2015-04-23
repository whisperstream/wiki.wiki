

Fixing cdrom issue in Virtualbox

http://askubuntu.com/questions/80341/unable-to-mount-virtualbox-guest-additions-as-a-guest-win7-host

    Devices -> Install Guest Additions...(it's like insert a cd to cdrom)
    Open a terminal to login the guest machine

    Type below

    sudo mkdir --p /media/cdrom
    sudo mount -t auto /dev/cdrom media/cdrom/
    cd /media/cdrom/
    sudo sh VBoxLinuxAdditions.run

    You now can do full screen, shared folder, clipboard sharing, etc
