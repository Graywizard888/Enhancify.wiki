### 💡 Feature Summary

# 🧩 Shizuku + Rish-Termux Setup Guide

![Platform](https://img.shields.io/badge/Platform-Android-green)
![Root Support](https://img.shields.io/badge/Root-Optional-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-success)

---

## 📖 Overview

This guide explains how to configure **Shizuku** with **Termux** to allow terminal scripts to access Shizuku permissions.

This setup supports both **rooted** and **non-rooted** Android devices and provides a streamlined workflow for running scripts that require elevated service access

---

# 🧰 Phase 1 — Preparation & Setup

---

## 🔧 Step 1: Configure Shizuku

### 📱 Non-Rooted Devices

1. Open the **Shizuku** app  
2. Navigate to:

```
Phone Settings → Developer Options
```

3. Enable:

- ✅ Wireless Debugging

4. Pair Shizuku using the pairing code

📘 Official Setup Guide:  
https://shizuku.rikka.app/guide/setup/?hl=en-US

---

### 🔓 Rooted Devices

1. Open **Shizuku**
2. Start the service directly

---

## 📂 Step 2: Export Shizuku Files

1. Open **Shizuku**
2. Tap:

```
Use Shizuku in terminal apps
```

3. Select:

```
Export Files
```

4. Choose destination folder:

```
/storage/emulated/0/Download
```

---

### 📦 Exported Files

Shizuku will export:

```
rish
rish_shizuku.dex
```

---

## 📥 Step 3: Make Setup Script

Create the bash script with code below and name it setup_shizuku.sh

```
#!/bin/bash

# v3: Corrects permissions for rish_shizuku.dex, which was the final bug.

echo "Starting Shizuku setup for Termux (v3)..."

# --- Step 1: Storage Access ---
echo "[1/5] Requesting storage access..."
termux-setup-storage
sleep 3

# --- Step 2: Verify Files in Downloads ---
DOWNLOADS_PATH=~/storage/shared/Download
echo "[2/5] Checking for rish files in '$DOWNLOADS_PATH'..."
if [ ! -f "$DOWNLOADS_PATH/rish" ] || [ ! -f "$DOWNLOADS_PATH/rish_shizuku.dex" ]; then
  echo "Error: 'rish' files not found in Downloads folder."
  exit 1
fi
echo "Files found!"
cd "$DOWNLOADS_PATH"

# --- Step 3: Edit the 'rish' file ---
echo "[3/5] Modifying 'rish' script..."
sed -i 's/PKG=".*"/PKG="com.termux"/' rish
echo "Script modified."

# --- Step 4: Install Files and Set Permissions ---
echo "[4/5] Installing files and setting correct permissions..."
TARGET_DIR="/data/data/com.termux/files/usr/bin"
mkdir -p "$TARGET_DIR"
mv rish rish_shizuku.dex "$TARGET_DIR/"

# Set permissions for BOTH files correctly
chmod 755 "$TARGET_DIR/rish" # rwxr-xr-x
chmod 644 "$TARGET_DIR/rish_shizuku.dex" # rw-r--r--

echo "Files installed and permissions set."

# --- Step 5: Final Test ---
echo "[5/5] Running final test..."
echo "A Shizuku popup should appear now. Please choose 'Allow all the time'."
sleep 2
rish -c "echo '✅ Shizuku setup is complete and working!'"

echo ""
echo "-----------------------------------------------------"
echo "Setup finished! 'Enhancify' should now detect rish."
echo "-----------------------------------------------------"

```

Move or save the script into the same **Download** folder.

---

### ✅ Folder Verification

Your Download folder should contain:

```
setup_shizuku.sh
rish
rish_shizuku.dex
```

---

# 💻 Phase 2 — Termux Execution

---

## 🚀 Open Termux

---

## 🔐 Prerequisite: Grant Storage Permission

If Termux is newly installed, run:

```bash
termux-setup-storage
```

Tap **Allow** when prompted.

---

## ⚡ One-Line Automatic Setup

Copy and paste this command into Termux:

```bash
mv ~/storage/shared/Download/setup_shizuku.sh . && chmod +x setup_shizuku.sh && ./setup_shizuku.sh
```

---

# 🧠 Command Breakdown (Troubleshooting)

If the one-line command fails, execute the steps manually.

---

## 📦 Move Script

```bash
mv ~/storage/shared/Download/setup_shizuku.sh .
```

Moves the script from the Download folder to the Termux home directory.

---

## 🔑 Grant Execute Permission

```bash
chmod +x setup_shizuku.sh
```

Allows the script to run.

---

## ▶️ Run Script

```bash
./setup_shizuku.sh
```

Executes the setup process.

---

# 🛠️ Expected Result

After successful execution:

- Shizuku terminal integration is configured
- Runtime files become accessible in Termux
- Scripts requiring Shizuku permissions can be executed

---

# ⚠️ Troubleshooting

### Script Not Found
Verify files exist in the Download folder.

### Permission Denied
Re-run:

```bash
chmod +x setup_shizuku.sh
```

### Shizuku Not Running
Confirm Shizuku service is active before running the script.

---

# 📌 Compatibility

| Feature | Supported |
|----------|------------|
| Rooted Devices | ✅ |
| Non-Root Devices | ✅ |
| Android | ✅ |
| Termux | ✅ |

---

# 🤝 Contributing

Suggestions, corrections, and improvements are welcome. Feel free to open an issue or submit a pull request.

---

# 📚 References

- Shizuku Official Documentation  
https://shizuku.rikka.app

- Termux Official Project  
https://termux.dev


---

# 🙌 Acknowledgments

Thanks to the developers and maintainers of Shizuku and Termux for enabling powerful Android automation workflows

# 🤝 Credits 
Special thanks to [jairjacom](https://github.com/jairjacom) for their help! And providing guide steps . 
