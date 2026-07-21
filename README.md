# 🔐 Encryption Decryption Tool Using Java GUI

A Java Swing desktop application for encrypting and decrypting text and files using password-based AES-GCM authenticated encryption.

This project demonstrates practical Java development, GUI programming, file handling, and applied cybersecurity concepts through a functional desktop application.

---

## 📌 Project Overview

The **Encryption Decryption Tool Using Java GUI** allows users to:

- Encrypt text using a password
- Decrypt encrypted text using the correct password
- Encrypt files
- Decrypt encrypted files
- Copy encrypted text for easy transfer
- Handle incorrect passwords and corrupted encrypted data
- Display clear success and error messages

The application is designed as an educational project demonstrating how modern encryption can be implemented using Java's built-in security libraries.

---

## 🎯 Problem Statement

Sensitive information such as notes, configuration files, reports, and other documents should not be stored or shared as plain text.

This application provides a local desktop tool that converts readable data into encrypted data and restores it only when the correct password is provided.

```text
Plaintext / File
       ↓
Password
       ↓
PBKDF2 Key Derivation
       ↓
AES-GCM Encryption
       ↓
Encrypted Data
