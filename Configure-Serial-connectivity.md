In order to connect to the COMx port with the relay server running on windows, use this address: `\\.\COMx`

On Linux, use `/dev/ttyUSBx`.
Don't forget to set the permissions! (either using `sudo chmod 666 /dev/ttyUSBx` or by [adding your user to the owning group](https://askubuntu.com/a/133244))