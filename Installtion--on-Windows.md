# 🪟 WireTapper — Windows Installation Guide
 
Welcome! Here's how to get **WireTapper** up and running on Windows. 🚀
 
 
## ✅ Requirements
 
- 🖥️ Windows 10 or 11 (64-bit)
- 🌐 Internet connection (for API lookups — Wigle, wpa-sec, OpenCellID, Shodan)
- 🛡️ Admin rights (some wireless scanning features need elevated permissions)
## 📦 Option 1: Standalone `.exe` (Easiest)
 
No Python required — just download and run.
 
1. ⬇️ **Download** the latest build:
   [`WireTapper-Windows.exe`](https://github.com/h9zdev/WireTapper/releases/download/WireTapper/WireTapper-Windows.exe)
2. 📁 Move it to a folder of your choice, e.g.:
```
   C:\Tools\WireTapper\
```
 
3. 🖱️ Right-click the `.exe` → **Run as administrator**
   *(needed for wireless interface access)*
4. 🎉 That's it — WireTapper should launch!
> ⚠️ **Windows SmartScreen warning?** Click **More info** → **Run anyway**. This happens because the binary isn't code-signed yet.
 
 
## 🐍 Option 2: Install via PyPI (pip)
 
For the latest features and easier updates.
 
1. 🐍 Install **Python 3.10+** from [python.org](https://www.python.org/downloads/windows/) if you don't have it.
   ✅ Check "Add Python to PATH" during install!
2. 🔎 Verify Python is installed:
```powershell
   python --version
```
 
3. 📥 Install WireTapper:
```powershell
   pip install wiretapper
```
 
4. ▶️ Run it:
```powershell
   wiretapper
```
 
5. 🔄 To update later:
```powershell
   pip install --upgrade wiretapper
```
 
 
## 🧰 Option 3: Run from Source (Developers)
 
1. 📂 Clone the repo:
```powershell
   git clone https://github.com/h9zdev/WireTapper.git
   cd WireTapper
```
 
2. 🧪 (Recommended) Create a virtual environment:
```powershell
   python -m venv venv
   venv\Scripts\activate
```
 
3. 📦 Install dependencies:
```powershell
   pip install -r requirements.txt
```
 
4. ▶️ Launch:
```powershell
   python main.py
```
 
 
## 🔑 API Key Setup
 
WireTapper uses a few external services. You can set your keys either before launch or live from the UI:
 

 
*   **Option A: In-App Settings UI**
    Open the application dashboard in your browser and click the **⚙️ Settings** gear icon in the navigation bar to enter or update your API credentials at runtime — no server restart needed.
## 🩹 Troubleshooting
 
| ⚠️ Issue | 🛠️ Fix |
|---|---|
| "Not recognized as a command" | Reopen terminal after install, or re-check PATH |
| SmartScreen blocks the `.exe` | Click *More info → Run anyway* |
| Wireless scan finds nothing | Run terminal/exe **as Administrator** |
| Missing DLL error | Install [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) |
 
 
## 🎯 You're all set!
 
Fire up WireTapper and start mapping. 📡🛰️🔍
 
⭐ If it's useful, consider starring the repo: [github.com/h9zdev/WireTapper](https://github.com/h9zdev/WireTapper)
 
