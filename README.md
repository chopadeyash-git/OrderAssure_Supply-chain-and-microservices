# OrderAssure

**Intelligent Order Reconciliation System**

OrderAssure is a real-time, human-in-the-loop order reconciliation backend built with **Node.js**, **Express**, and **MongoDB (Mongoose)**. When a picker detects an issue (damaged, missing, or unavailable item), the system places the order on hold, escalates it to a manager, and coordinates customer consent to cancel, reroute, or approve changes.

## Architecture

The project is structured into three independent backend microservices:

- **`manager/`** — Manager service for handling escalated orders and reconciliation decisions.
- **`picker/`** — Picker service for flagging damaged, missing, or incorrect items.
- **`user/`** — Customer/user service for order tracking and consent actions.

## Tech Stack

- **Runtime:** Node.js (ES Modules)
- **Framework:** Express 5
- **Database:** MongoDB with Mongoose 8
- **Environment Config:** `dotenv`

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- MongoDB connection URI (local or MongoDB Atlas)

### Installation

Install dependencies in each service directory:

```bash
cd manager && npm install
cd ../picker && npm install
cd ../user && npm install
```

### Environment Variables

Create a `.env` file in each service directory (`manager/`, `picker/`, `user/`) with your MongoDB URI and port configuration (e.g. `PORT`, `MONGO_URI` / `DB_URL` as expected by each service's `config/dbConfig.js` and `config/serverConfig.js`).

### Running the Services

Start each service individually:

```bash
# Terminal 1 - Manager
cd manager && npm start

# Terminal 2 - Picker
cd picker && npm start

# Terminal 3 - User
cd user && npm start
```

For development with auto-reload (`nodemon`), use `npm run dev` in each service directory.
