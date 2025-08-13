# Secure Chat System (AES + Diffie-Hellman)

This project implements a **secure client-server chat system** with **user registration**, **login**, and **encrypted messaging**.  
It uses **Diffie-Hellman key exchange** for secure key sharing, **AES-128 CBC** for message encryption, and **SHA-256 + salt** for password hashing.

## Features
- **Registration**
  - Client sends encrypted email, username, and password to server.
  - Server checks username uniqueness, hashes password with SHA-256 & salt, and stores credentials in `creds.txt`.
- **Login**
  - New Diffie-Hellman exchange for key.
  - Client sends encrypted username and password.
  - Server verifies by hashing with stored salt and comparing with saved hash.
- **Secure Chat**
  - Diffie-Hellman key + username used as AES encryption key.
  - Messages encrypted with AES-128 CBC mode.
  - Session ends when "bye" is sent.
- **Security**
  - No plaintext password storage or transmission.
  - Random salt ensures unique hashes for same passwords.
  - All communication encrypted.
  - Option to encrypt `creds.txt` for extra protection.

## Tech Stack
- **Language:** Python (Socket programming)
- **Encryption:** AES-128 CBC
- **Key Exchange:** Diffie-Hellman
- **Hashing:** SHA-256 with random salt
- **Storage:** Text file (`creds.txt`) with restricted permissions

## How to Run
1. Compile and run **server** and **client** programs separately.
2. Start the server first, then connect via the client.
3. Follow prompts for registration, login, and chat.
---

## Security Highlights
- **Diffie-Hellman** ensures key secrecy.
- **AES-128 CBC** secures communication.
- **SHA-256 + salt** protects passwords from rainbow table attacks.

---
