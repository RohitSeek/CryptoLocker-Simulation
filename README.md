# 🛡️ CryptoLocker Simulation

> **⚠️ ACADEMIC DISCLAIMER:** This project is a closed-environment, educational simulation developed exclusively for a Master of Computer Applications (MCA) thesis at the National Institute of Technology Karnataka (NITK) Surathkal. It is designed to demonstrate cryptographic concepts, system-level execution, and Command & Control (C&C) architecture for cybersecurity analysis. **Do not use this code for malicious purposes.** It is hardcoded to target only a specific isolated `TestFolder` and lacks self-propagation capabilities.

## 📖 Project Overview
The CryptoLocker Simulation is a full-stack, hybrid-cryptography malware simulator. It demonstrates the complete lifecycle of a modern ransomware infection, from localized file encryption and UI hijacking to secure key exfiltration via an external C&C server. 

By separating the heavy computational task of file encryption on the client from the secure key management on the remote server, this project provides a safe, observable environment to study advanced persistent threats (APTs) and defensive incident response strategies.

## ✨ Key Features
* **Hybrid Cryptographic Workflow:** Utilizes **AES-256 (CBC mode)** for rapid local file encryption and **RSA-2048** to securely wrap the symmetric key before network transmission.
* **Command & Control (C&C) API:** A Node.js backend acting as a secure vault, receiving hardware identifiers and encrypted payloads via RESTful endpoints.
* **System-Level Persistence:** Demonstrates OS-level manipulation by automatically altering the Windows Desktop wallpaper via `ctypes` and establishing relaunch persistence through local registry/file flags.
* **Recovery Dashboard:** A native Python `Tkinter` GUI that simulates the extortion phase, featuring a countdown timer and a decryption gateway to reverse the cryptographic locks.

## 🛠️ Technology Stack
* **Client-Side Payload:** Python 3.x, `PyCryptodome`, `Tkinter`, `ctypes`
* **Backend Infrastructure:** Node.js, Express.js
* **Database Layer:** JSON / NoSQL Document Storage
* **Compilation:** PyInstaller (Bundled as `.exe`)

## ⚙️ Installation & Setup

### 1. The C&C Server (Backend)
1. Navigate to the `server/` directory.
2. Install dependencies:
   ```bash
   npm install
3. Create a .env file in the server/ directory and configure your ports and environment variables.

4. Start the server:

Bash
node server.js
2. The Payload (Client)
Ensure Python 3.x is installed.

Navigate to the client/ directory.

Install cryptographic dependencies:

Bash
pip install pycryptodome requests
Create a folder named TestFolder on your Desktop and place sample .txt, .png, or .pdf files inside it.

Run the payload:

Bash
python ransomwareMainFile.py
(To compile into a standalone Windows executable, use pyinstaller --onefile --noconsole ransomwareMainFile.py)

🔬 Simulation Flow
Infection: The Python payload maps the TestFolder and encrypts targeted files, appending .encrypted to their extensions.

Exfiltration: The AES key is wrapped via RSA-2048 and securely POSTed to the Node.js server along with a unique Machine ID.

Hijacking: The desktop wallpaper is replaced with a warning image, and the Tkinter Decryptor Dashboard is launched.

Recovery: By retrieving the decrypted AES key from the server logs and entering it into the dashboard, the system completely reverses the encryption and restores the original wallpaper.

🎓 Author
Rohit Kumar Master of Computer Applications (MCA)

National Institute of Technology Karnataka (NITK), Surathkal

Year: 2026
