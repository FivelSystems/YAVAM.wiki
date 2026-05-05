YAVAM can run a web server that lets you manage your libraries from other devices on the same network – including phones and tablets.

Desktop browser view:

<img width="1024" height="768" alt="yavam-remote_web" src="https://github.com/user-attachments/assets/7d36c9d4-dba7-495e-969d-3a8c4d09baba" />

Mobile browser view:

<img width="321" height="642" alt="yavam-remote_mobile" src="https://github.com/user-attachments/assets/20251459-751d-40bc-91e3-026425348707" />


## How to enable

1. Open **Settings > Network**.
2. Enable **Run Web Server**.
3. (Optional) Set a port – default is `18888`.

## How to connect

- **From the same computer**: open a browser and go to `http://localhost:18888/`
- **From another device on your network**: replace `localhost` with your computer’s IPv4 address, for example `http://192.168.100.58:18888/`

> To find your IPv4 address, run `ipconfig` (Windows) or `ifconfig` (macOS/Linux). See [[this guide](https://www.geeksforgeeks.org/techtips/use-ipconfig-to-view-network-information/)](https://www.geeksforgeeks.org/techtips/use-ipconfig-to-view-network-information/) for details.

## Security

- The web UI is protected by the password you set during the onboarding wizard.
- You can change the password in **Settings > Security**.
- Opening ports to the internet is possible but **not recommended** for security reasons.