Welcome to the conda-setup-windows 
# Setting Up Conda on Windows

This guide will help you set up Conda on Windows, using either Anaconda or Miniconda.

## 1. Download and Install Anaconda or Miniconda

- **Anaconda**: Comes with many pre-installed data science packages and tools, recommended for most users.
- **Miniconda**: A smaller, lightweight version of Anaconda with only Conda and Python installed, allowing you to install packages as needed.

Download either one from the official website:
- [Anaconda](https://docs.anaconda.com/anaconda/install/windows/)
- [Miniconda](https://docs.conda.io/en/latest/miniconda.html#)

Choose the installer for Windows, 64-bit or 32-bit, depending on your system.

## 2. Run the Installer

- Open the downloaded `.exe` file and follow the installer instructions.
- During installation, consider the following options:
  - **"Add Anaconda to my PATH environment variable"**: This simplifies command-line access but is optional.
    - *Note*: If you prefer to manage PATH manually or want to avoid conflicts with other Python installations, you can leave this unchecked. You can still access Conda through the Anaconda Prompt.
  - **"Register Anaconda as the system Python 3.x"**: Select this if you want Conda's Python to be the default.

## 3. Verify Installation

After installation, open a **Command Prompt** or **Anaconda Prompt** and run:

```bash
conda --version

If the installation was successful, you should see the version number displayed.


## 4. (Optional) Initialize Conda in Shells
If you didn't add Conda to PATH, you can initialize it by running:conda init

```bash
conda init

