# DirViewer Wiki
## Overview
DirViewer is a powerful, lightweight command-line tool that allows users to navigate directories, list files and subdirectories, and view the current working directory in a quick and intuitive way. Built with Python, DirViewer aims to enhance productivity for users who prefer terminal-based interactions over graphical file managers. This wiki provides all the necessary information to get started with DirViewer, including installation steps, usage details, troubleshooting tips, and more.

## Getting Started
Prerequisites
Before getting started with DirViewer, ensure that you meet the following requirements:

**Python 3.x** or higher installed on your system.

A basic understanding of command-line interface (CLI) usage, including how to navigate directories and run Python scripts.

## Installation
DirViewer is easy to install. Follow these steps based on your operating system:

For macOS and Linux:
Clone the repository to your local machine by running the following command in your terminal:

```bash
git clone https://github.com/ecodersteam/DirViewer.git
```

Navigate into the project directory using the cd command:

```bash
cd DirViewer
```

Once you're inside the project directory, run the script using Python:

```bash
python dirviewer.py
```

For _Windows_:
First, make sure you have Python 3.x installed. If not, download and install it from the official [Python website](https://www.python.org/downloads/).

Clone the repository to your local machine using the following command in Command Prompt or PowerShell:

```bash
git clone https://github.com/ecodersteam/DirViewer.git
```

Navigate into the project directory:

```bash
cd DirViewer
```

Ensure you have Python 3.x added to your system's PATH environment variable.

Once you're inside the project directory, run the script using Python in Command Prompt or PowerShell:

```bash
python dirviewer.py
```
---

### Requirements
_Python 3.x_
---

No additional packages are needed for basic functionality.

---

## Usage Guide
### Running DirViewer
After starting the script, you will be presented with the current working directory, displaying the folder you are in.

To navigate to a different directory, simply type its name and press Enter. If the directory exists, DirViewer will switch to it.

The program will automatically list all the files and folders in the selected directory.

You can type exit at any time to quit the program.

## Directory Navigation
DirViewer allows you to use either relative or absolute paths when switching directories. Here are some examples:

- **Relative Path:** Documents (if you're in the Home directory, DirViewer will go into the Documents directory inside Home).

- **Absolute Path:** /Users/username/Documents (if you're on macOS or Linux).

## Listing Files and Directories
Once you switch to a directory, DirViewer will list all the files and folders present. This allows you to easily explore and interact with the directory's contents.

## Error Handling
DirViewer is designed to gracefully handle errors that may arise during usage:

- Directory Not Found: If the specified directory does not exist, DirViewer will display an error message and prompt you to try again.

- Permission Denied: If you do not have the required permissions to access a directory, DirViewer will notify you accordingly.

- Unexpected Errors: In the rare case of an unexpected error, the program will notify you and provide a chance to correct the issue.

## Exit Command
At any time, you can type **exit** to quit the program and return to your terminal.

## Troubleshooting
Here are some common issues and troubleshooting steps to resolve them:

### Common Issues
1. **Directory Not Found:**

- Double-check the spelling of the directory name.

- If you're unsure of the exact path, use absolute paths to avoid confusion.

- Ensure the directory exists in the specified location.

2. **Permission Denied:**

- Some directories may require administrative privileges to access. If you encounter this issue, try running the script as an administrator.

- For Linux/macOS, you can use sudo to run the program with elevated permissions.

- On Windows, right-click the script and select "Run as Administrator."

3. **Unexpected Errors**:

- If the program crashes or behaves unexpectedly, try restarting it.

- Ensure your Python version is up to date.

## Additional Help
If you need further assistance or encounter bugs, please open an issue on the [GitHub Repository](https://github.com/ecodersteam/DirViewer) to get support.

## License
DirViewer is open-source and available under the MIT License. You are free to use, modify, and distribute the project under the terms of the MIT License.

## Credits
DirViewer is developed and maintained by E-Coders Team.

Thank you for using DirViewer!