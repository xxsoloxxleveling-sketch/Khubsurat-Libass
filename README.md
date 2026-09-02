# 👗 Khubsurat Libas | Luxury Bridal & Haute Couture

> **An ultra-luxury South Asian bridal wear and haute couture digital atelier featuring bespoke craftsmanship, dynamic collections, and an integrated catalog management suite.**

---

## 📌 Project Overview
**Khubsurat Libas** is a couture digital storefront showcasing handcrafted bridal lehengas, bespoke sherwanis, and formal evening wear. Built with modern React and an Express/Mongoose backend, it blends editorial lookbooks with an intuitive in-line catalog management system that allows administrators to modify dress descriptions, fabrics, and pricing directly on the live interface.

---

## ✨ Key Features
- **👑 Editorial Bridal Collection:** High-resolution galleries displaying detailed zari, dabka, and thread work with zoomable product showcases.
- **⚡ In-Line Catalog Edit Modal:** Administrative edit modal (`InlineEditModal.tsx`) allowing authorized managers to update product titles, prices, and descriptions in real time.
- **🔐 Secure Role-Based Authentication:** JWT-powered authentication provider (`AuthContext.tsx`) for managing staff and admin permissions.
- **📦 Dual Database Architecture:** Configured for seamless operation with MongoDB (Mongoose) and lightweight local SQLite storage.
- **📸 Media Upload Engine:** Integrated Multer pipeline for uploading high-resolution lookbook assets.
- **📱 Fluid Responsive Architecture:** Optimized for bridal shoppers browsing across mobile devices, tablets, and wide-screen desktops.

---

## 🛠️ Tech Stack
- **Frontend:** React 18, Vite, TypeScript
- **Styling & UI:** Tailwind CSS, Framer Motion, Lucide React
- **Backend:** Node.js, Express.js
- **Database:** MongoDB (Mongoose), SQLite3
- **Security & Uploads:** JWT (`jsonwebtoken`), Bcrypt.js, Multer, CORS
- **AI Integrations:** Google GenAI SDK (`@google/genai`)

---

## 📂 Project Structure
```text
src/
├── components/
│   ├── Header.tsx           # Luxury header with bridal collection links & cart
│   ├── Footer.tsx           # Atelier information, sizing guide & social channels
│   └── InlineEditModal.tsx  # Dynamic admin modal for modifying product details
├── context/
│   └── AuthContext.tsx      # Admin authentication context & token storage
├── data/
│   └── products.ts          # Default product catalog & fabric specifications
├── pages/
│   ├── HomePage.tsx         # Hero showcase, trending bridals & couture story
│   ├── ProductPage.tsx      # Individual product view with detail inspection
│   └── BridalEditPage.tsx   # Curated bridal collection view & quick editing
├── App.tsx                  # App routes with React.lazy code splitting
└── main.tsx                 # Client bootstrap
```

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+)
- [npm](https://www.npmjs.com/)

### Installation
```bash
git clone git@github.com:xxsoloxxleveling-sketch/Khubsurat-Libass.git
cd Khubsurat-Libass
npm install
```

### Running Locally
```bash
# Start frontend
npm run dev

# Start backend server
npm run server
```

---

## 👤 Author
- **xxsoloxxleveling** ([GitHub](https://github.com/xxsoloxxleveling-sketch))\n