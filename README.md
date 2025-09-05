# 🔒 Password Checker (Have I Been Pwned API)

This is a simple command-line tool that checks whether your password has ever appeared in a data breach.  
It uses the [Have I Been Pwned](https://haveibeenpwned.com/Passwords) **Pwned Passwords API** to securely verify passwords without ever sending the full password over the internet.

---

## 🚀 Features

- Check if your password has been compromised in known data breaches.
- Uses the **k-anonymity model** (only the first 5 characters of the SHA-1 hash are sent).
- Works directly from the command line.
- Protects your privacy: your full password is never transmitted.

---

## 🛠️ Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/password-checker.git
   cd password-checker
   ```

## Flow chart

flowchart TD
A[🔑 Enter Password] --> B[SHA-1 Hashing]
B --> C[Send First 5 Characters of Hash to API]
C --> D[API Returns Matching Hash Suffixes + Counts]
D --> E[Compare Full Hash Locally]
E --> F{Found in Database?}
F -- Yes --> G[⚠️ Password Compromised! Show Count]
F -- No --> H[✅ Password Not Found]
