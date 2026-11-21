# Installation and First-Time Setup

## 1 Download the Installer

1. Download Avalon from the official sources:
   - Official website
   - GitHub Releases
2. The installer filename follows the format `Avalon-Setup-x.x.x.exe`, where `x.x.x` is the version number.

## 2 Run the Installation Wizard

1. Start the installer. Double-click `Avalon-Setup-x.x.x.exe` and approve the Windows administrator permission prompt.

2. Select a language. You can change the interface language later in the Avalon Web management panel without reinstalling.
<img width="287" height="152" alt="image" src="https://github.com/user-attachments/assets/f2aa0777-cca3-48c3-8291-c8a75a1df001" />


3. Click Next to continue.
<img width="495" height="384" alt="image" src="https://github.com/user-attachments/assets/654a98a1-4862-45d4-98eb-c794bae0b9a5" />


4. Review the license agreement and notices. Accept them to continue, or cancel if you do not agree.
<img width="495" height="384" alt="image" src="https://github.com/user-attachments/assets/30f934d0-b67e-40f2-a11a-55f4dbda7b14" />


5. Choose whether to create a desktop shortcut. This is optional and does not affect core functionality.
<img width="495" height="384" alt="image" src="https://github.com/user-attachments/assets/e6e8b140-0cd3-44b4-a3c1-80bbfb47b4ff" />



6. Select an installation directory. The default location is recommended for most users; you can also choose a custom location.
<img width="492" height="381" alt="image" src="https://github.com/user-attachments/assets/a792443e-961b-4e0a-9932-f115798f2876" />


7. Select **Install**. Allow the installer to complete the required configuration of services, session components, and virtual display features. Do not interrupt this process.
<img width="493" height="385" alt="image" src="https://github.com/user-attachments/assets/6de9a850-8e17-46b0-b9cf-64d12ce4512c" />

8. After installation, click to close. If you need to use HDR function, you need to restart.
<img width="498" height="384" alt="image" src="https://github.com/user-attachments/assets/b11612b9-7893-4ca8-a730-028a7e79edc0" />


## First-Time Setup

### 1 Open the Web Management Panel

1. After installation, you can open the Avalon Web Console in your Start menu or desktop shortcut. 
<img width="76" height="91" alt="image" src="https://github.com/user-attachments/assets/336ce813-034b-4ef4-889e-f11c6b90a701" />

    can also open a browser and go to:

   ```text
   https://YOUR_HOST_IP:48080
   *Note that it is HTTPS*
   ```


2. If the browser displays a certificate warning, Please click on 'Advanced' ->Continue accessing 127.0.0.1 (insecure).
<img width="676" height="582" alt="image" src="https://github.com/user-attachments/assets/ff8bd822-79fe-4dae-9237-0b805d8328c1" />


### Create Your Administrator Account

1. On first access, follow the on-screen instructions to set the administrator username, create a strong password, confirm the credentials, and complete initialization.
<img width="1535" height="672" alt="image" src="https://github.com/user-attachments/assets/d8f15b2b-3708-41c9-a11d-bd2c3211c017" />

2. Keep these credentials safe; they protect access to the Avalon Web management panel.

### Create and Start an Instance

1. Create an instance in the Web management panel. You can choose between quick creation or custom creation. The latter can specify details such as user and name.
<img width="1535" height="672" alt="image" src="https://github.com/user-attachments/assets/0d2931ae-4482-4eba-94cc-5ff548beebe6" />

2. Selecting the created instance can configure more details, but generally speaking, it is suitable for the vast majority of scenarios by default.
<img width="1535" height="672" alt="image" src="https://github.com/user-attachments/assets/190ddb84-42fe-4aa7-a155-fa75170a37c9" />

3. Right click on start to start the instance and wait for it to complete the startup.
<img width="1535" height="672" alt="image" src="https://github.com/user-attachments/assets/ccb0eb88-3a03-4c43-abef-2ab1a760abb5" />

4. Right click on the instance and select Copy Link Address to add to Moonlight, or use any available local IP address to match the port, such as IPv6 or domain name.
<img width="1535" height="672" alt="image" src="https://github.com/user-attachments/assets/4084716e-adad-42c2-abbb-53e2dfb2fef2" />

5. Click on the instance in the web panel to enter the pairing interface. After inputting the Pin of Moonlight and submitting it, you can complete the configuration and enter the Avalon instance.
<img width="1535" height="672" alt="image" src="https://github.com/user-attachments/assets/827bda4e-858b-4d31-9466-3ebf43496862" />
<img width="1408" height="557" alt="image" src="https://github.com/user-attachments/assets/da2323c7-58e8-4766-a804-7c8675f236c1" />
<img width="1463" height="850" alt="image" src="https://github.com/user-attachments/assets/bb5b2d66-347d-41ea-990d-1d96dc3ad66f" />


> **Note:** Creating an instance does not automatically start it. Start the instance before attempting to connect.