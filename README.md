# dressing-store

An online clothing shopping platform built with the MERN stack (MongoDB, Express, React, Node.js).

## Features

- User registration & login (JWT auth)
- Browse products by category
- Add to cart, update/remove items
- Checkout & order placement
- Order history for users
- Admin panel: manage products, view/update orders

## Tech Stack

- Frontend: React (Vite), React Router, Axios, Tailwind CSS
- Backend: Node.js, Express
- Database: MongoDB (Atlas)
- Auth: JWT, bcrypt

## Project Structure

dressing-store/
├── client/     # React frontend
└── server/     # Express backend

## Getting Started

### Prerequisites

- Node.js installed
- MongoDB Atlas account (connection string)

### Setup

1. Clone the repo

git clone https://github.com/FasnaAjwath/dressing-store.git
cd dressing-store

2. Install dependencies

cd client && npm install
cd ../server && npm install

3. Create a .env file inside server/ with:

MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000

4. Run the backend

cd server
npm run dev

5. Run the frontend (in a separate terminal)

cd client
npm run dev

## Branching Workflow

- main — stable, production-ready code
- dev — active development, integration branch
- feature/<name> — individual feature branches, merged into dev via Pull Request


## Status

 In development
