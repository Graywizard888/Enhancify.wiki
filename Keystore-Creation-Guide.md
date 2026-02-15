### 💡 Feature Summary

# 🔐 Keystore Creation Guide (Enhancify)

![Platform](https://img.shields.io/badge/Platform-Android-green)
![Security](https://img.shields.io/badge/Security-Keystore-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-success)

---

## 📖 Overview

This guide explains how to generate a keystore using Termux for use with **Enhancify** or similar Android signing workflows.

It includes both:

- 🏛️ Classic JKS format
- ⭐ Recommended modern PKCS12 format

---

## 🎯 Benefits

- ✅ Required for APK signing
- ✅ Compatible with modern Android signing standards
- ✅ Secure private key storage
- ✅ Supports Enhancify and similar tools

---

# 🧰 Keystore Creation Methods

---

## 🏛️ Classic JKS Keystore (Legacy Support)

Run inside Termux:

```bash
keytool -genkeypair \
  -alias mykey \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -keystore mykeystore.jks
```

---

## ⭐ Recommended: Modern PKCS12 Keystore

Run inside Termux:

```bash
keytool -genkeypair \
  -alias mykey \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -keystore mykeystore.p12 \
  -storetype PKCS12
```

---

# 🧠 Parameter Explanation

| Parameter | Description |
|------------|------------|
| `-alias` | Name of your key |
| `-keyalg RSA` | Encryption algorithm |
| `-keysize 2048` | Key strength |
| `-validity 10000` | Key expiration in days |
| `-keystore` | Output keystore file |
| `-storetype PKCS12` | Modern keystore format |

---

# ✏️ Customization

Replace the following values:

```
mykey
mykeystore
```

With your preferred naming scheme.

---

# 🔐 Interactive Prompts

During generation, you will be asked for:

- Keystore password
- Key password
- Name / Organization
- Location / Country
- Confirmation details

⚠️ Store alias and passwords safely. Losing them prevents future signing. Also enhancify requires them for one time importing.

---

# 📂 Export Keystore to Device Storage

Example command to copy keystore into shared storage:

```bash
cp mykeystore.p12 ~/storage/shared/MyKeys/
```

---

## 📁 Example Storage Locations

You may replace:

```
MyKeys
```

With folders such as:

- Download
- Documents
- Custom signing folder

Example:

```bash
cp mykeystore.p12 ~/storage/shared/Download/
```

---

# 💻 Termux Prerequisite (If Storage Not Enabled)

If this is your first time using Termux storage access, run:

```bash
termux-setup-storage
```

Tap **Allow** when prompted.

---

# 🛠️ Expected Result

After successful execution:

- Keystore file is generated
- File can be used for signing workflows
- File is accessible in shared Android storage

---

# ⚠️ Troubleshooting

### keytool Not Found
Install Java inside Termux:

```bash
pkg install openjdk-21
```

---

### Permission Denied During Copy
Verify storage access:

```bash
termux-setup-storage
```

---

### Keystore Not Generated
Check for typos in command parameters.

---

# 📌 Compatibility

| Feature | Supported |
|----------|------------|
| Enhancify Signing | ✅ |
| Android APK Signing | ✅ |
| Termux | ✅ |
| PKCS12 Standard | ✅ |

---

# 🎥 Video Tutorials

## 🔑 Generate Your Key
https://t.me/Graywizard_projects/1/11146

---

## 📦 Import Key Into Enhancify
https://t.me/Graywizard_projects/1/11147

---

# 🔒 Security Best Practices

- Never share keystore files publicly
- Always backup keystore securely
- Use strong passwords
- Store passwords separately from keystore files

---

# 🤝 Contributing

Improvements, corrections, and additional signing workflows are welcome. Feel free to submit updates or open issues.

---

# 🙌 Acknowledgments

Thanks to the Android signing community.

# 🤝 Credits
Special thanks to [jairjacom](https://github.com/jairjacom) for their help! And providing guide steps . 