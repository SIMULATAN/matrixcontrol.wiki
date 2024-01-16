To sniff port data, [ENLYZE's PortSniffer](https://github.com/enlyze/PortSniffer) is used. Just download the right zip and extract it.

Steps:
1. reboot into recovery settings (hold `shift` while clicking the restart button)
2. Navigate to Troubleshoot -> Advanced options -> Start-Up Settings
3. click "Restart"
4. press `7` (maybe `F7`) to disable driver signature enforcement
5. the pc will now reboot as usual
6. open CMD as admin
7. run `PortSniffer-Tool.exe /attach COMx`
8. run `PortSniffer-Tool.exe /monitor COMx W`