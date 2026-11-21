# Installation and First-Time Setup

This guide walks you through installing Avalon, completing the initial configuration, creating an administrator account, and setting up your first instance.

---

## 1. Download the Installer

Download Avalon from one of the following official sources:

- [Official Website](https://avalons.cc)
- [GitHub Releases](https://github.com/AvalonStream/AvalonStream/releases)

The installer filename follows this format:

`Avalon-Setup-x.x.x.exe`

Where `x.x.x` represents the version number.

---

## 2. Install Avalon

Follow the steps below to complete the installation.

### Step 1. Run the Installer

Double-click `Avalon-Setup-x.x.x.exe` to launch the installer and approve the Windows administrator permission prompt.

### Step 2. Select a Language

Choose your preferred language.

You can change the interface language later in the Avalon Web Management Panel without reinstalling Avalon.

![Language selection](https://github.com/user-attachments/assets/f2aa0777-cca3-48c3-8291-c8a75a1df001)

### Step 3. Continue with the Installation

Click **Next** to continue.

![Installation wizard](https://github.com/user-attachments/assets/654a98a1-4862-45d4-98eb-c794bae0b9a5)

### Step 4. Review the License Agreement

Review the license agreement and related notices.

Accept the agreement to continue, or cancel the installation if you do not agree.

![License agreement](https://github.com/user-attachments/assets/30f934d0-b67e-40f2-a11a-55f4dbda7b14)

### Step 5. Choose Desktop Shortcut Options

Choose whether to create a desktop shortcut.

This option is optional and does not affect Avalon's core functionality.

![Desktop shortcut options](https://github.com/user-attachments/assets/e6e8b140-0cd3-44b4-a3c1-80bbfb47b4ff)

### Step 6. Select the Installation Directory

Choose where Avalon will be installed.

The default installation directory is recommended for most users. You can also select a custom location if needed.

![Installation directory](https://github.com/user-attachments/assets/a792443e-961b-4e0a-9932-f115798f2876)

### Step 7. Install Avalon

Click **Install** to begin the installation.

The installer will configure the required services, session components, and virtual display features.

**Do not interrupt the installation process.**

![Installation progress](https://github.com/user-attachments/assets/6de9a850-8e17-46b0-b9cf-64d12ce4512c)

### Step 8. Complete the Installation

Once installation is complete, close the installer.

> **Note:** A system restart is required to use HDR functionality.

![Installation completed](https://github.com/user-attachments/assets/b11612b9-7893-4ca8-a730-028a7e79edc0)

---

# 3. First-Time Setup

After installing Avalon, follow the steps below to initialize the Web Management Panel and create your first instance.

## 3.1 Open the Web Management Panel

### Step 1. Launch Avalon Web Console

After installation, you can launch **Avalon Web Console** from the Windows Start menu or the desktop shortcut.

![Avalon Web Console shortcut](https://github.com/user-attachments/assets/336ce813-034b-4ef4-889e-f11c6b90a701)

Alternatively, open a web browser and navigate to:

```text
https://YOUR_HOST_IP:48080
```

> **Important:** Avalon Web Console uses HTTPS. Make sure to use `https://` rather than `http://`.

### Step 2. Handle the Browser Certificate Warning

When accessing Avalon for the first time, your browser may display a security certificate warning.

Click **Advanced**, then select **Continue to 127.0.0.1 (unsafe)** to proceed.

![Browser certificate warning](https://github.com/user-attachments/assets/ff8bd822-79fe-4dae-9237-0b805d8328c1)

---

## 3.2 Create Your Administrator Account

### Step 1. Set Up the Administrator Account

On your first visit, follow the on-screen instructions to:

1. Set an administrator username.
2. Create a strong password.
3. Confirm your password.
4. Click **Complete setup** to finish initialization.

![Administrator account setup](https://github.com/user-attachments/assets/d8f15b2b-3708-41c9-a11d-bd2c3211c017)

### Step 2. Keep Your Credentials Safe

Store your administrator credentials securely.

These credentials are required to access and manage the Avalon Web Management Panel.

---

## 3.3 Create and Start an Instance

Once the initial setup is complete, you can create and configure your first Avalon instance.

### Step 1. Create an Instance

Open the Web Management Panel and create a new instance.

You can choose between:

- **Quick Creation** – Create an instance using the default configuration.
- **Custom Creation** – Customize additional settings, such as the username and instance name.

![Create an instance](https://github.com/user-attachments/assets/0d2931ae-4482-4eba-94cc-5ff548beebe6)

### Step 2. Configure the Instance

Select the newly created instance to access its configuration options.

You can customize additional settings if needed. The default configuration is suitable for the vast majority of use cases.

![Instance configuration](https://github.com/user-attachments/assets/190ddb84-42fe-4aa7-a155-fa75170a37c9)

### Step 3. Start the Instance

Right-click the instance and select **Start**.

Wait for the instance to finish starting up before proceeding.

![Start instance](https://github.com/user-attachments/assets/ccb0eb88-3a03-4c43-abef-2ab1a760abb5)

### Step 4. Copy the Connection Address

Right-click the instance and select **Copy Link Address**.

Use the copied address to add the instance to Moonlight.

Alternatively, you can use any available local IP address with the corresponding port, including an IPv6 address or domain name.

![Copy connection address](https://github.com/user-attachments/assets/4084716e-adad-42c2-abbb-53e2dfb2fef2)

### Step 5. Pair with Moonlight

Click the instance in the Web Management Panel to open the pairing interface.

1. Open Moonlight and obtain the pairing PIN.
2. Enter the PIN in the Avalon pairing interface.
3. Submit the PIN to complete the pairing process.
4. Once pairing is successful, you can connect to your Avalon instance through Moonlight.

![Moonlight pairing interface](https://github.com/user-attachments/assets/827bda4e-858b-4d31-9466-3ebf43496862)

![Pairing PIN interface](https://github.com/user-attachments/assets/da2323c7-58e8-4766-a804-7c8675f236c1)

![Avalon instance interface](https://github.com/user-attachments/assets/bb5b2d66-347d-41ea-990d-1d96dc3ad66f)

---

> **Important:** Creating an instance does not automatically start it. You must manually start the instance before attempting to connect through Moonlight.

---

**Installation and initial setup are now complete.**