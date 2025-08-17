Welcome to the MLOStnScreens wiki!

This is the cheat sheet for how to get up and running. I'm not very good (thats an understatement) at writing documentation but anyway.

This is assuming working from a clean Ubuntu install, along with Ubuntu Frame.

***
## 1. Create the Kiosk User
`sudo adduser --disabled-password kioskuser`

## 2. Configure Automatic Login
`sudo nano /etc/gdm3/custom.conf`

Uncomment and edit under `[daemon]`
`# Enabling automatic login
AutomaticLoginEnable = true
AutomaticLogin = kioskuser`

## 3. Disable System-Wide Power Management
To prevent the system from suspending or hibernating. This is a one-time command.

`sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target`

## 4. Create the Autostart Script
### 1. Create Directory
`mkdir -p /home/kioskuser/bin`
### 2. Create the main startup script file
`nano /home/kioskuser/bin/kiosk_startup.sh`
### 3. Add the content
[kiosk_startup.sh](https://github.com/Glowworm7893/MLOStnScreens/blob/main/kiosk_startup.sh)
### 4. Make code executable
`chmod +x /home/kioskuser/bin/kiosk_startup.sh`
### 5. Autostart runs on login
`mkdir -p /home/kioskuser/.config/autostart
nano /home/kioskuser/.config/autostart/kiosk.desktop`
### 6. Add to `kiosk.desktop` file
[kiosk.desktop](https://github.com/Glowworm7893/MLOStnScreens/blob/main/kiosk.desktop)