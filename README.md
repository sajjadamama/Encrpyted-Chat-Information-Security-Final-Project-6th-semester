# 🌸 Mini Encrypted Chat App

**Course:** Information Security · Spring 2026
**Instructor:** Sir Umar Aftab
**Members:** Amama Sajjad (23f-6014) · Kainat Zahra (23F-0713)
**University:** NUCES, Department of Computer Science

---

## About

A secure real-time chat application built in Python that implements end-to-end encryption between two users. The server acts purely as a relay — it only ever sees ciphertext and can never read the actual messages.

---

## Security Features

| Feature | Implementation |
|---|---|
| **Confidentiality** | AES-GCM encryption |
| **Key Exchange** | Elliptic Curve Cryptography (ECC) |
| **Integrity** | SHA-256 hashing per message |
| **Authentication** | Username & password login |

---

## How It Works

1. **Login** — Both users authenticate via the GUI login screen
2. **Connect** — Both clients connect to the server (server only bridges, never reads)
3. **Key Exchange** — ECC key pairs generated locally; public keys exchanged via server, private keys never leave the client
4. **Send** — Message is AES-GCM encrypted + SHA-256 hashed, then sent as ciphertext
5. **Receive** — Receiver decrypts locally, verifies hash, displays message if integrity check passes

---

## Project Structure

```
SecureChat/
├── server.py               # Relay server (forwards ciphertext only)
├── client_A.py             # Chat client for User A
├── client_B.py             # Chat client for User B
├── crypto_utils.py         # ECC, AES-GCM, SHA-256 helper functions
└── SecureChat_Jupter_Guide.ipynb   # Testing & experimentation notebook
```

---

## Setup & Run

**Install dependency:**
```bash
pip install cryptography
```

**Run in 3 separate terminals — server first:**
```bash
# Terminal 1
python server.py

# Terminal 2
python client_A.py

# Terminal 3
python client_B.py
```

---

## Tech Stack

- **Python** — Core language
- **Tkinter** — GUI (lavender & pink theme)
- **Socket Programming** — Client-server communication
- **`cryptography` library** — ECC, AES-GCM, SHA-256

---

## Limitations

- Two users only (no group chat)
- Local network only (no internet/cloud deployment)
- No database — credentials are hardcoded
- No chat history storage

## Future Enhancements

- Multi-user support
- Database integration & cloud deployment
- File sharing over encrypted channel
- Digital signatures & post-quantum cryptography
