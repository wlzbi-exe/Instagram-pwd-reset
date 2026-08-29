# Instagram-pwd-reset
A simple instagram password reset request sending tool made using python
🔐 IG PWD TOOL

<p align="center">
  <b>Instagram Account Recovery Response Checker</b>
</p><p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python">
  <img src="https://img.shields.io/badge/WLZBI-Project-00ff00?style=for-the-badge">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge">
</p><p align="center">
  <a href="https://t.me/rejerks">
    <img src="https://img.shields.io/badge/Telegram-@rejerks-26A5E4?style=for-the-badge&logo=telegram">
  </a>
  <a href="https://t.me/parithings">
    <img src="https://img.shields.io/badge/Join-@parithings-26A5E4?style=for-the-badge&logo=telegram">
  </a>
</p>---

📌 About

IG PWD TOOL is a lightweight Python utility designed to interact with Instagram's account-recovery search flow and determine whether the supplied username produces a recovery-code response.

The tool provides a simple terminal interface powered by WLZBI branding.

«⚠️ This project does not recover, reveal, or change passwords.»

---

✨ Features

- ⚡ Fast username checking
- 🌐 HTTP/2 networking
- 🔄 Randomized request host selection
- 🆔 Dynamic device/session identifiers
- 🖥️ Clean terminal interface
- 🎨 WLZBI-powered terminal branding
- 📦 Lightweight dependencies
- 🐍 Python-based and easy to deploy

---

📦 Requirements

- Python 3.9 or newer
- Internet connection
- "wlzbi"
- "httpx" with HTTP/2 support

Install dependencies

pip install -r requirements.txt

Or install manually:

pip install wlzbi "httpx[http2]"

---

🚀 Usage

Run the script:

python main.py

Enter the requested username:

[ # ] - Enter username: example

The tool will return one of the following results:

[RESULT] good

[RESULT] bad

or, if a request error occurs:

[RESULT] error - ...

---

📄 requirements.txt

wlzbi
httpx[http2]

---

🔍 Result Meaning

Result| Meaning
"good"| Instagram returned a recovery-code response
"bad"| Expected recovery response was not detected
"error"| A network or runtime exception occurred

---

⚠️ Disclaimer

This project is provided for educational, testing, and authorized security research purposes only.

Do not use this tool to access, interfere with, or attempt to compromise accounts that you do not own or have explicit permission to test.

The developer is not responsible for misuse of this software.

---

🛠️ Credits

<p align="center">
  <b>WLZBI</b>
  <br>
  Built & maintained by <b>@rejerks</b>
</p><p align="center">
  <a href="https://t.me/rejerks">
    <img src="https://img.shields.io/badge/Developer-@rejerks-00ff00?style=for-the-badge&logo=telegram">
  </a>
  <a href="https://t.me/parithings">
    <img src="https://img.shields.io/badge/Channel-@parithings-00ff00?style=for-the-badge&logo=telegram">
  </a>
</p>---

<p align="center">
  <b>— @rejerks | WLZBI</b>
</p><p align="center">
  Made with ⚡ by WLZBI
</p>
