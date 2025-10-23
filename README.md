# Split Bill App 💸

A simple React app that helps you split bills with friends — inspired by Jonas Schmedtmann’s *Eat-n-Split* project.

## 🧩 Features
- View your friends and balances  
- Add new friends with name + avatar  
- Select a friend to split a bill  
- Dynamic balance updates  

## 🧠 Components Overview
- **App** → Main logic (state for friends, selected friend, add friend form)  
- **FriendList / Friend** → Display each friend with balance info  
- **FormAddFriend** → Add new friends  
- **FormSplitBill** → Split bills and show who owes whom  
- **Button** → Reusable button component  

## ⚙️ Tech Stack
- React (useState Hook)  
- Vite  
- UUID via `crypto.randomUUID()`  
- Avatar API: [pravatar.cc](https://i.pravatar.cc)

## 🚀 Run Locally
```bash
npm install
npm run dev
