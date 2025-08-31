# 🚀 Express + TypeScript Backend

A starter backend project built with **Node.js, Express, and TypeScript**.  
This setup includes hot-reloading with `ts-node-dev`, type definitions, and a clean folder structure for scalable development.

---

## 📂 Project Structure
tic_tac_toe_backend/
┣ src/
┃ ┣ routes/ # API routes
┃ ┣ controllers/ # Request handlers
┃ ┣ middleware/ # Custom middleware
┃ ┣ config/ # Config & environment
┃ ┗ index.ts # Entry point
┣ dist/ # Compiled JavaScript (auto-generated)
┣ .gitignore
┣ package.json
┣ tsconfig.json
┗ README.md


---

## ⚡ Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/ronvizy/tic_tac_toe_backend.git
cd express-ts-app

2. Install Dependencies
npm install

3. Run in Development
npm run dev
Starts server with hot reload on file changes.

4. Build for Production
npm run build
Compiles TypeScript to JavaScript in the dist folder.

5. Run in Production
npm start
⚙️ Environment Variables
Create a .env file in the root directory for sensitive config:
PORT=5000
DB_URL=mongodb+srv://user:pass@cluster/dbname
JWT_SECRET=your-secret-key
📜 Available Scripts
npm run dev → Run in development with hot-reload
npm run build → Compile TypeScript to JavaScript
npm start → Run compiled code from dist
✅ Features
TypeScript for type safety
Express framework for API handling
Nodemon-style hot reload with ts-node-dev
Production-ready build setup
Clean project structure
🛠 Tech Stack
Node.js
Express.js
TypeScript
🤝 Contributing
Fork the repo
Create your feature branch (git checkout -b feature/xyz)
Commit changes (git commit -m "Add xyz feature")
Push to branch (git push origin feature/xyz)
Open a Pull Request