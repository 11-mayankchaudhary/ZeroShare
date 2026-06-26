```md
# 🔐 ZeroShare

> **Secure, Zero-Knowledge Secret Sharing**

ZeroShare is a secure Pastebin-like web application that enables users to share sensitive information such as passwords, API keys, access tokens, or confidential notes through encrypted links.

Unlike conventional sharing platforms, **plaintext never reaches the server**. Data is encrypted entirely within the browser using **AES-256 encryption**, and only the encrypted ciphertext is stored in the database.

---

## ✨ Features

- 🔒 Client-side AES-256 encryption
- 🛡️ Zero-knowledge architecture
- ⏳ Configurable expiration time
- 👀 Read-once or limited-read secrets
- 🔗 Secure shareable links
- 💾 Encrypted data storage using MongoDB
- ⚡ Fast and responsive UI with Next.js
- 🚀 Deployed on Vercel

---

## 🛠 Tech Stack

### Frontend

- Next.js
- React.js
- JavaScript
- Tailwind CSS

### Backend

- Node.js
- Express.js

### Database

- MongoDB Atlas

### Security

- Web Crypto API
- AES-256 Encryption
- Zero-Knowledge Design

---

## 🏗 Architecture

```

```
             User
               │
               ▼
    Enter Secret in Browser
               │
               ▼
  Generate Encryption Key
               │
               ▼
   Encrypt using AES-256
               │
               ▼
  Store Ciphertext in MongoDB
               │
               ▼
  Generate Shareable Link
               │
               ▼
```

Recipient Opens Link → Browser Decrypts Secret

```

---

## 🔐 How It Works

1. The user enters a secret.
2. A unique encryption key is generated in the browser.
3. The secret is encrypted locally using AES-256.
4. Only the encrypted ciphertext is sent to the backend.
5. MongoDB stores the encrypted data along with expiry and read-limit metadata.
6. The encryption key is embedded within the shareable URL.
7. When the recipient opens the link, the browser decrypts the secret locally.
8. Since the server never receives the plaintext or encryption key, it cannot access the original data.

---

## 📂 Folder Structure

```

ZeroShare/
│
├── client/
│   ├── app/
│   ├── components/
│   ├── lib/
│   ├── public/
│   └── package.json
│
├── server/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   ├── utils/
│   └── package.json
│
└── README.md

````

---

## 🚀 Getting Started

### Clone the repository

```bash
git clone https://github.com/11-mayankchaudhary/ZeroShare.git

cd ZeroShare
````

### Install Dependencies

#### Frontend

```bash
cd client
npm install
```

#### Backend

```bash
cd server
npm install
```

---

## ⚙️ Environment Variables

### Backend (.env)

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string
```

### Frontend (.env.local)

```env
NEXT_PUBLIC_API_URL=http://localhost:5000
```

---

## ▶️ Running the Application

### Backend

```bash
npm run dev
```

### Frontend

```bash
npm run dev
```

Visit:

```
http://localhost:3000
```

---

## 🔒 Security Highlights

* Client-side encryption
* Zero-knowledge architecture
* Plaintext never reaches the server
* AES-256 encryption
* Configurable expiration times
* Configurable read limits
* Automatic secret deletion after expiry




## 🚀 Deployment

| Service  | Platform      |
| -------- | ------------- |
| Frontend | Vercel        |
| Backend  | Render        |
| Database | MongoDB Atlas |

---

## 💡 Future Enhancements

* Password-protected secrets
* End-to-end encrypted file sharing
* QR code generation
* Dark mode
* User authentication
* Secret history
* Anonymous analytics
* Rate limiting
* Email-based sharing
* Mobile-friendly PWA

---

## 👨‍💻 Author

**Mayank Chaudhary**

* GitHub: https://github.com/11-mayankchaudhary



