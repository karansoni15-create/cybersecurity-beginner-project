# cybersecurity-beginner-project


## At a glance

| | |
|---|---|
| **What it is** | Four small Python command-line tools for learning security basics: a password strength checker, a Caesar cipher, a multi-threaded TCP port scanner and a hash generator. |
| **Why it matters** | Each tool shows one core idea in a few dozen lines: what makes a password strong, why classical ciphers break, how open ports are found, and how hashes check integrity. |
| **How it works** | Plain Python standard library (`hashlib`, `socket`, `threading`, `re`), one script per tool, no packages to install. |
| **Run it** | `python port_scanner.py` (or any of the other three scripts) |
| **Limits** | Learning tools, not production software. Only scan systems you own or have permission to test. |

---

## 📦 Tools Included

| Tool | File | Description |
|------|------|-------------|
| 🔑 Password Strength Checker | `password_strength_checker.py` | Analyzes password strength with score & tips |
| 🔤 Caesar Cipher | `caesar_cipher.py` | Encrypt/decrypt messages + brute force mode |
| 🌐 Port Scanner | `port_scanner.py` | Multi-threaded TCP port scanner |
| #️⃣ Hash Generator | `hash_generator.py` | MD5, SHA1, SHA256, SHA512 hash generator & verifier |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.x installed → [Download Python](https://www.python.org/downloads/)

### Clone the Repo
```bash
git clone https://github.com/karansoni15-create/cybersecurity-beginner-project.git
cd cybersecurity-beginner-project
```

### Run the Tools
```bash
python password_strength_checker.py
python caesar_cipher.py
python port_scanner.py
python hash_generator.py
```

---

## 🧰 Tool Details

### 🔑 Password Strength Checker
Checks how strong your password is based on:
- Length
- Uppercase & lowercase letters
- Numbers
- Special characters

### 🔤 Caesar Cipher
A classic substitution cipher. Supports:
- Encryption with a custom shift key
- Decryption with the same key
- Brute force attack (tries all 25 shifts)

### 🌐 Port Scanner
Scans a target IP or hostname for open TCP ports. Features:
- Custom port range
- Multi-threaded for speed
- Displays open ports in real time

### #️⃣ Hash Generator
Generate and verify cryptographic hashes:
- MD5
- SHA1
- SHA256
- SHA512

---

## 📚 What You'll Learn
- Basic cryptography concepts
- Password security best practices
- Network fundamentals (ports, TCP)
- Hashing and data integrity

---

## ⚠️ Disclaimer
> This project is for **educational purposes only**.  
> Only scan systems and networks you own or have explicit permission to test.  
> Unauthorized scanning or hacking is **illegal and unethical**.

---

## 📝 License
MIT License, see [LICENSE](LICENSE).

---

## 🙌 Contributing
Pull requests are welcome! Feel free to add new tools or improve existing ones.
