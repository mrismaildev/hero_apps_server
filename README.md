# ⚙️ Hero Apps - Backend

A fast, scalable RESTful API built to serve the Hero Apps frontend. It handles robust data querying, including server-side pagination, dynamic sorting, and search capabilities.

## ✨ Features

- **Advanced Querying:** Supports pagination (`limit`, `skip`), sorting (`sort`, `order`), and regex-based search (`search`) via query parameters.
- **Optimized Database:** Built with MongoDB for efficient data storage and retrieval.
- **RESTful Architecture:** Clean, secure, and predictable API endpoints.

## 🛠️ Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB (Native Driver / Mongoose)
- **Utilities:** CORS, dotenv

## ⚙️ Local Setup & Installation

Run the following commands in your terminal to set up and start the backend server locally:

```bash
# 1. Clone the repository and enter the directory
git clone <repository-url>
cd hero-apps-server

# 2. Install dependencies
npm install

# 3. Create env file and add your MongoDB URI and Port
echo -e "PORT=5000\nMONGO_URI=your_mongodb_connection_string_here" > .env

# 4. Start the server (using nodemon or node)
npm run dev
