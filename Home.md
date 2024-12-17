# Welcome to the AI-Workshop-103 wiki!

# 1. Pinokio Installation Guide

To install Pinokio on your computer, follow the steps outlined below. Pinokio is a tool for managing and running multiple operating systems and environments, so the installation process can depend on your specific operating system. I'll provide instructions for a general guide for both Windows and Linux (Ubuntu) systems. Make sure to check the official website or documentation for any specific requirements.

## Step-by-Step Installation Guide for Pinokio

### Prerequisites:
Before you begin, ensure that you have the following prerequisites:
- A modern computer (Windows or Linux-based system).
- Administrative rights on your computer (you may need to enter an administrator password).
- Stable Internet Connection for downloading the necessary packages.

---

### For Windows: https://pinokio.computer/

#### Step 1: Download the Pinokio Installer
- Go to the official Pinokio website.
- Find the **Download** section for Windows.
- Click the **Download for Windows** button to download the installer.

#### Step 2: Install Pinokio
- Once the installer is downloaded, locate the `.exe` file (usually in your "Downloads" folder).
- Double-click the installer to begin the installation process.
- Follow the installation prompts:
  - Accept the terms of service.
  - Choose the installation directory (the default should be fine for most users).
  - Click **Install** to begin the installation.

#### Step 3: Run Pinokio
- After the installation is complete, Pinokio should automatically launch.
- If it doesn’t, you can search for **Pinokio** in your Start menu and click the application to open it.

#### Step 4: Configure Pinokio
- Pinokio will require you to set up any necessary configurations, like virtual environments or OS settings.
- Follow the on-screen instructions for setting up environments or configurations as required.

---

### For Linux (Ubuntu/Debian-based distributions):

#### Step 1: Install Dependencies
- Open the terminal on your Linux machine.
- Before installing Pinokio, make sure your system is up to date. Run the following command:

    ```bash
    sudo apt update && sudo apt upgrade
    ```

- Install any necessary dependencies. You might need to install software such as `curl` and `wget` if not already installed:

    ```bash
    sudo apt install curl wget
    ```

#### Step 2: Download the Pinokio Package
- Visit the official Pinokio website.
- Look for the **Linux** download section and download the `.tar.gz` file or follow the provided command-line instructions for installation.

#### Step 3: Extract the Package
- Once the `.tar.gz` file is downloaded, navigate to your **Downloads** directory (or wherever the file is saved).
- Extract the downloaded file using the following command:

    ```bash
    tar -xvzf pinokio-linux.tar.gz
    ```

#### Step 4: Install Pinokio
- After extracting the package, navigate to the extracted directory:

    ```bash
    cd pinokio-linux
    ```

- Run the installation script:

    ```bash
    sudo ./install.sh
    ```

- Follow the on-screen instructions to complete the installation process.

#### Step 5: Run Pinokio
- After the installation is complete, you can run Pinokio from the terminal by typing:

    ```bash
    pinokio
    ```

- If you prefer, you can create a desktop shortcut or application launcher, depending on your system.

#### Step 6: Configure Pinokio
- Once Pinokio is running, you'll need to configure it to set up virtual environments or other system settings.
- Follow the on-screen prompts to complete the configuration process.

---

## Troubleshooting
If you encounter any issues during installation, consider the following tips:
- **Windows:**
  - Ensure you have administrator rights to install the software.
  - If Pinokio doesn’t launch after installation, try running it as an administrator by right-clicking the shortcut and selecting **Run as administrator**.
  
- **Linux:**
  - Make sure all dependencies are installed, and your system is up to date.
  - Check for any missing libraries or packages that could cause installation issues.

---

For more detailed instructions, troubleshooting, or updates, always refer to the [official Pinokio documentation](https://pinokio.example.com).

Happy installing!

# 2. Installing bolt.new to Pinokio

This guide will walk you through the process of installing **bolt.new** to **Pinokio**, enabling you to easily integrate and manage your workflows across multiple environments.

## Prerequisites

Before you begin, ensure you have the following:
- **Pinokio** installed on your system (either Windows or Linux).
- A stable internet connection to download necessary dependencies.
- Administrative privileges to install packages.

## Step-by-Step Installation Guide

### 1. Open Pinokio
Launch **Pinokio** on your system. If you haven't done so already, follow the steps in the [Pinokio Installation Guide](https://example.com) to set up **Pinokio**.

---

### 2. Download bolt.new Package

#### For Windows:
- Visit the **bolt.new** official website or the release page for **Windows**.
- Download the latest **.exe** installer for Windows.
  
#### For Linux (Ubuntu/Debian-based distributions):
- Open a terminal window and use `wget` or `curl` to download the **bolt.new** installation package. For example:

    ```bash
    wget https://example.com/bolt.new-linux.tar.gz
    ```

    Or:

    ```bash
    curl -LO https://example.com/bolt.new-linux.tar.gz
    ```

---

### 3. Extract the Package (Linux Only)
For Linux users, once the `.tar.gz` file is downloaded, navigate to your **Downloads** directory and extract the package using the following command:

```bash
tar -xvzf bolt.new-linux.tar.gz
```

---
### 4. Install bolt.new

#### For Windows:
- Once the `.exe` installer is downloaded, locate the file (usually in the "Downloads" folder).
- Double-click the installer and follow the on-screen prompts to install **bolt.new**.

#### For Linux:
- Navigate to the extracted folder (if you haven’t already):

    ```bash
    cd bolt.new-linux
    ```

- Install **bolt.new** by running the installation script:

    ```bash
    sudo ./install.sh
    ```

---

### 5. Integrate bolt.new with Pinokio

Once **bolt.new** is installed, you can integrate it with **Pinokio** to manage your workflows:

1. Open **Pinokio** and go to the **Configuration** tab.
2. Select the **bolt.new** option from the available environment tools.
3. Follow the on-screen prompts to link **bolt.new** with the desired environments or workflows.

---

### 6. Run bolt.new

After successful integration, you can run **bolt.new** from within **Pinokio**:

#### For Windows:
- Open the **Start Menu** and search for **bolt.new**.
- Click to launch the application.

#### For Linux:
- Open the terminal and run the following command:

    ```bash
    bolt.new
    ```

# How to Install Ollama

Ollama allows you to run and interact with models locally, including LLaMA-based models. Follow the steps below to install and set up **Ollama** on your system.

---

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Installing Ollama](#installing-ollama)
   - [macOS](#macos)
   - [Linux](#linux)
   - [Windows](#windows)
3. [Verifying the Installation](#verifying-the-installation)
4. [Running Your First Model](#running-your-first-model)
5. [Uninstalling Ollama](#uninstalling-ollama)

---

## Prerequisites
Before you begin, ensure the following prerequisites are met:

- **Operating System**:
  - macOS
  - Linux
  - Windows (via WSL 2)
- A **64-bit CPU** with at least 8GB RAM (16GB recommended).
- **Docker** (optional, for containerized environments).
- Administrative privileges on your system.

---

# **3. Installing Ollama**

### macOS
Follow these steps to install Ollama on macOS:

1. Open your terminal.
2. Run the following command to install Ollama via Homebrew:
   ```bash
   brew install ollama
   ```
3. Start the Ollama service:
   ```bash
   ollama run llama2
   ```
4. (Optional) Verify the installation:
   ```bash
   ollama --version
   ```

---

### Linux

#### 1. Install Ollama for Linux

1. Open your terminal.
2. Run the following commands to download and install Ollama:
   ```bash
   curl -fsSL https://ollama.com/install.sh | sh
   ```
3. Ensure Ollama is in your `PATH` and executable by running:
   ```bash
   ollama --version
   ```

#### 2. Install dependencies (if needed)
For Ubuntu/Debian-based systems, you may need to install required dependencies:
   ```bash
   sudo apt-get update
   sudo apt-get install -y build-essential curl
   ```

---

### Windows (via WSL 2)

Ollama can run on Windows using **WSL 2** (Windows Subsystem for Linux).

1. **Enable WSL 2**:
   - Open PowerShell as Administrator and run:
     ```bash
     wsl --install
     ```
   - Restart your computer.

2. **Install a Linux Distribution**:
   - Open Microsoft Store, search for "Ubuntu", and install it.
   - Open Ubuntu and complete the setup process.

3. **Install Ollama** in WSL 2 (Ubuntu):
   - Inside the Ubuntu terminal, run:
     ```bash
     curl -fsSL https://ollama.com/install.sh | sh
     ```
   - Start the Ollama service:
     ```bash
     ollama run llama2
     ```

---

## Verifying the Installation
To ensure Ollama is installed correctly, run the following command:

```bash
ollama --version
```

You should see the current version of Ollama.

---

## Running Your First Model
Once Ollama is installed, you can run a model locally. For example:

```bash
ollama run llama2
```

This command downloads and runs the LLaMA2 model locally.

- To interact with the model, type your input into the terminal.
- Press `Ctrl+C` to stop the model.

---

## Uninstalling Ollama
To remove Ollama from your system:

### macOS
```bash
brew uninstall ollama
```

### Linux
```bash
sudo rm -rf /usr/local/bin/ollama ~/.ollama
```

### Windows (WSL 2)
Remove the Ubuntu distribution or Ollama inside WSL:
```bash
sudo rm -rf /usr/local/bin/ollama ~/.ollama
```

---

## Troubleshooting
- **Issue**: Installation fails due to missing dependencies.
  - **Solution**: Run `sudo apt-get update` and ensure required packages are installed.
- **Issue**: WSL 2 installation issues.
  - **Solution**: Follow the [WSL 2 setup guide](https://learn.microsoft.com/en-us/windows/wsl/).

For more details, visit the [official Ollama documentation](https://ollama.com).

---

### Enjoy Running Models Locally with Ollama! 🚀

# **How to Install LM Studio**

LM Studio allows you to run and interact with large language models locally on your machine. Follow the steps below to install and set up **LM Studio**.

---

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Installing LM Studio](#installing-lm-studio)
   - [macOS](#macos)
   - [Windows](#windows)
   - [Linux](#linux)
3. [Verifying the Installation](#verifying-the-installation)
4. [Running Your First Model](#running-your-first-model)
5. [Uninstalling LM Studio](#uninstalling-lm-studio)

---

## Prerequisites
Before you begin, ensure the following prerequisites are met:

- **Operating System**:
  - macOS
  - Windows
  - Linux
- A **64-bit CPU** with at least 8GB RAM (16GB recommended).
- Sufficient disk space for downloading and running models.
- Administrative privileges on your system.

---

## Installing LM Studio

### macOS
Follow these steps to install LM Studio on macOS:

1. Visit the [official LM Studio download page](https://lmstudio.ai/).
2. Download the **DMG file** for macOS.
3. Open the downloaded DMG file and drag the **LM Studio** application into your `Applications` folder.
4. Launch LM Studio from the `Applications` folder or Spotlight search.
5. (Optional) Verify the installation:
   ```bash
   open /Applications/LM\ Studio.app
   ```

---

### Windows
Follow these steps to install LM Studio on Windows:

1. Visit the [official LM Studio download page](https://lmstudio.ai/).
2. Download the **EXE installer** for Windows.
3. Run the installer and follow the on-screen instructions.
4. Once installed, launch LM Studio from the Start Menu or Desktop shortcut.
5. (Optional) Verify the installation by checking for LM Studio in the Start Menu.

---

### Linux
Follow these steps to install LM Studio on Linux:

1. Visit the [official LM Studio download page](https://lmstudio.ai/).
2. Download the **AppImage** file for Linux.
3. Make the AppImage executable by running the following command in the terminal:
   ```bash
   chmod +x LM-Studio-*.AppImage
   ```
4. Run LM Studio using the following command:
   ```bash
   ./LM-Studio-*.AppImage
   ```
5. (Optional) Add LM Studio to your system menu for easier access.

---

## Verifying the Installation
To ensure LM Studio is installed correctly:

1. Launch the LM Studio application.
2. Confirm that the user interface opens without errors.
3. Verify that you can access the model selection and download options.

---

## Running Your First Model
Once LM Studio is installed, you can run a model locally:

1. Open LM Studio.
2. Browse the available models from the library.
3. Download a model (e.g., **LLaMA 2** or similar).
4. Click **Run** to start interacting with the model.
5. Type your input in the chat interface and observe the responses.

---

## Uninstalling LM Studio

### macOS
1. Open the `Applications` folder.
2. Drag the **LM Studio** app to the Trash.
3. Empty the Trash to complete the uninstallation.

### Windows
1. Open **Control Panel** > **Programs and Features**.
2. Find **LM Studio** in the list and click **Uninstall**.

### Linux
1. Delete the AppImage file:
   ```bash
   rm LM-Studio-*.AppImage
   ```
2. Remove any associated configuration files:
   ```bash
   rm -rf ~/.config/LMStudio
   ```

---

## Troubleshooting
- **Issue**: LM Studio fails to launch.
  - **Solution**: Ensure your system meets the minimum requirements and reinstall the application.
- **Issue**: Models fail to download.
  - **Solution**: Check your internet connection and available disk space.

For more details, visit the [official LM Studio documentation](https://lmstudio.ai).

---

### Enjoy Running Models Locally with LM Studio! 🚀



# **Reference Links**

* https://lmstudio.ai/
* https://bolt.new/
* https://platform.openai.com/docs/overview
* https://openrouter.ai/
* https://console.cloud.google.com/apis
* https://groq.com/
* https://console.anthropic.com/
* https://accounts.x.ai/
* https://platform.deepseek.com/
* https://auth.mistral.ai/
* https://ollama.com/
* https://github.com/marketplace/models


