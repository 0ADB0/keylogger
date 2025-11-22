## Overview

"SilentLog" is a proof-of-concept Keylogger designed for educational purposes and authorized security auditing. It demonstrates how malware captures user input and exfiltrates data from a compromised machine.

This tool runs in the background, hooks into the system's keyboard events using the `pynput` library, records keystrokes, and periodically sends the logs to an attacker-controlled email address via SMTP.

**Warning:** This tool is strictly for Red Team operations and educational use. Deploying keyloggers on unauthorized systems is a severe violation of privacy laws and cybercrime regulations.

## Features

-   **Keystroke Capture:** Records all alphanumeric keys and handles special characters (Space, Enter, Backspace).
-   **Automated Reporting:** Uses Python `threading` to send logs at a defined time interval (e.g., every 60 seconds) without interrupting the recording process.
-   **Email Exfiltration:** Connects to an SMTP server (default: Gmail) to securely transfer the captured logs to the attacker.
-   **Object-Oriented Design:** Modular class structure allowing easy integration into larger frameworks (like our Nexus-C2 project).

## Requirements

-   Python 3.x
-   `pynput` library (`pip install pynput`)
-   A sender email account (Gmail requires an App Password).

## Setup & Usage

**1. Install Dependencies**
```bash
pip install pynput
2. Configuration Open keylogger.py and modify the following variables:

Python

EMAIL_ADDRESS = "your_email@gmail.com"
EMAIL_PASSWORD = "your_app_password" # Use App Password, NOT login password
REPORT_INTERVAL = 60 # Seconds
3. Execution Run the script on the target machine.

Bash

python keylogger.py
The script will run silently. Check your email inbox after 60 seconds to see the logs.

Technical Details
Why Threading? The keyboard listener is a blocking operation. To send emails periodically without stopping the listener, the reporting function runs on a separate thread using threading.Timer.

SMTP: The tool uses port 587 with starttls() to ensure the exfiltrated data is encrypted in transit.

Disclaimer
This software is provided for educational purposes only. The developer assumes no liability for any misuse or damage caused by this program.