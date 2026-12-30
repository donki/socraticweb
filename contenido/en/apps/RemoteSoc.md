# RemoteSoc
- slug: remotesoc
- plataformas: Windows 10 or later and Windows 11, 64-bit; Android 7.0 or later; and any browser, from your server's web page
- lema: See and control your computers from Windows, from Android or from the browser, with your own server.
- github: https://github.com/donki/RemoteSoc
- tiendas:
  - Google Play: not published yet.
  - Microsoft Store: not published yet.
- descarga_alternativa: https://github.com/donki/RemoteSoc/releases (última: v2026.12.29.16; server and programs for Windows, and an APK for Android)

## Description

RemoteSoc lets you see the screen of another computer and use its keyboard and mouse, wherever you are. You run the server, on a Windows computer that is always on: there are no accounts and no third-party servers in between.

It has four parts: the **server**; the Windows **manager**, which controls; the Windows **remote**, which lets itself be controlled; and the **Android** app, which controls from your phone or tablet. If you would rather not install anything, **your server's web page** shows the connected computers and controls them from the browser.

It is free software, with no ads and no trackers.

## Main features

- Smooth picture: only the areas that change are sent, and the quality adapts to the connection.
- Keyboard, mouse, clipboard, several screens and Ctrl+Alt+Del.
- File transfer in both directions from Windows and Android.
- Management web page on your server: list of computers, groups, passwords and control from the browser.
- A different password for each computer, asked for the first time and remembered.
- Works even when nobody is signed in, if you install the remote as a Windows service.
- Tunnels to reach other computers on the remote network without setting up a VPN.
- Several addresses for the same server, the one at home and the Internet one: it uses whichever answers.
- Settings saved, if you like, in your Google Drive or OneDrive, encrypted with your passphrase.
- Updates itself from your server or from GitHub, and only installs versions with our signature.
- In Spanish and English, with light and dark themes.

## User guide (support)

### Install the server

1. Download the Windows `.zip` from the [releases page](https://github.com/donki/RemoteSoc/releases) and unzip it on the computer that will be the server.
2. In the `server` folder, run `install-service.ps1` as administrator. It creates the services, opens the firewall and generates the keys.
3. Write down what it prints at the end: the address, the certificate fingerprint, the access key and the `admin` password. The last one is not shown again.
4. To get in from the Internet, forward the two ports it mentions from your router to that computer.

### Install on the computers

- **On the computer you want to control**: open `RemoteSocRemoto.exe`, in the `client-remoto` folder.
- **On the computer you control from**: open `RemoteSocGestor.exe`, in the `client-gestor` folder.
- **On Android**: install the `.apk` from the same page. Android asks you to allow installing apps from that source.

The first time, the step-by-step guide opens. Settings needs the server address, the access key and the fingerprint. The manager and Android then ask for your user, your password and a code, only the first time: the device is remembered.

### The server web page

Open `https://<your server address>:<port>/` and sign in with the user `admin` and its password. The browser warns that it does not know the certificate, because your own server creates it: check that the fingerprint is the one you wrote down.

From version 2026.12.30.2 it also needs a one-time code. The first time, the page shows a QR code: scan it with your authenticator app and type the code it gives. Do it right after installing the server.

Each computer in the list has three buttons:

- **Control** (screen): opens the desktop of that computer in the browser.
- **Show the connection password** (key).
- **Move to a group** (folder).

At the top right:

- **Refresh the list**.
- **Users and my password**: administrators add people, give them a new password, disable them or delete them. Each person can change their own. They also work in the manager and on Android.
- **Export passwords and server data**: creates a file encrypted for a single device, with its code, or for several, with a passphrase.
- **Trusted devices**, in Users and my password: the programs already signed in. If you lose a phone, remove it there.
- **About RemoteSoc**: what's new and guide, contact, language and legal texts.
- **Sign out**.

During a session, the top bar has the screen shown, the image quality, Ctrl+Alt+Del, the Windows key, the keyboard, full screen and end the session. On a phone, a tap is a click, press and hold is the right button, and two fingers scroll.

### The Windows manager

- The list shows the computers by group. Double-click to control; right-click for more options.
- Buttons at the bottom: control, Remote Desktop, tunnels, move to a group and passwords of the computers.
- At the top: Settings, Settings in the cloud and About.
- “Ask me before someone controls this computer” asks before letting anyone in.
- When you close the window, the program stays next to the clock. Its menu also has Start with Windows, What's new, Guide and Exit.

### The Windows remote

It stays next to the clock, and its window says who is controlling the computer. In its menu, “Work even when nobody is signed in” installs it as a Windows service, and asks for administrator permission. Remove it from Settings › Apps.

### Android

- Tap a computer to control it, and pull the list down to refresh it.
- In the session, drag to move the pointer and tap to click. Two fingers zoom and pan.
- The keyboard appears by itself when you tap a text box, and also with its button.
- At the top: refresh, passwords of the computers, Settings and About.

### Settings

- **Server**: one or more addresses separated by “;”. The first one that answers is used.
- **Access key** and **certificate SHA-256 fingerprint**: the ones printed by the server installer.
- **Password to control this computer**, **name** and **group**: only on Windows.
- **Allow tunnels**: lets whoever controls this computer reach others on its network. Off by default.
- **Language**: Spanish or English. On Android it is in About, and the guide is in Settings.

## Frequently asked questions

**I have lost the admin password.**
On the server, as administrator, run `RemoteSocServer.exe --new-web-password`. It prints a new one and closes the sessions opened with the old one.

**I have lost the phone with the codes.**
Create another admin password, as in the previous question. When you sign in with it, the page shows a new QR code.

**I do not want the web page to be reachable from the Internet.**
Set `"LocalOnly": true` in the `Web` section of `remotesoc-server-config.json`. `"Enabled": false` turns it off completely.

**A computer is not in the list.**
Check the address, the access key and the fingerprint in its Settings. The top of its window says whether it is connected.

**It connects, but there is no picture.**
Either it was not accepted on that computer, or nobody is signed in there. For the latter, install the remote as a service.

**Can I control an Android phone?**
Not yet. For now, Android only controls other computers.

**Windows warns that the program is from an unknown publisher.**
The executables do not carry a publisher signature yet; it has been requested. Download them only from the GitHub releases page.

## Privacy

The authors receive no data. Everything stays between your devices and your server, encrypted. Your server knows the name, address and connection password of each connected computer; it keeps the password in memory only. If you control a computer from the web page, the picture passes through your server decrypted; between two programs it is encrypted end to end. The programs ask GitHub whether there is a new version. Saving the settings in Google Drive or OneDrive is optional, and they are encrypted with your passphrase. No ads, no trackers and no analytics.
