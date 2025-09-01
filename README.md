# Simple Ethereum Event Scanner – E-Commerce Demo

This project demonstrates how to use **Ethereum smart contract events** in the context of a simple **E-Commerce Shop**. \
It connects a Solidity smart contract with a web frontend to track and react to blockchain events such as product creation, purchase, updates, and low stock alerts.

## 🛠 Tech Stack
- **Smart Contract**: Solidity
- **Blockchain Interaction**: Web3.js, Node.js
- **Frontend**: HTML, CSS, Bootstrap, jQuery
- **Other Tools**: MetaMask, Ganache, Remix IDE

##⚡ Setup Instructions
1. **Install MetaMask** extension in your browser: [Download here](https://metamask.io/download/)
2. **Install Ganache**: [Download here](https://trufflesuite.com/ganache/)
   > Ganache provides a **local Ethereum test network** with 10 pre-funded accounts. \
   > This allows you to deploy and test the smart contract **without paying real gas fees**.
4. Set **Ganache port** to `8545`.
5. **Compile and deploy** the smart contract using [Remix IDE](https://remix.ethereum.org/). 
6. Copy the **ABI** and **contract address** from Remix after deployment, then update the variables in `eventScanner.js`:
```javascript
const contractAddress = "0x...";
const abi = [...];  
```
6. Install dependencies:
```bash
npm install
```

## 📌 System Overview
The Event Scanner allows users to:
- Register, log in, and purchase products
- View and subscribe/unsubscribe to events
- Track transactions and search history

Admins can manage products and inventory.

## 🚀 Running the Project
After setup, open the project in your browser and interact with the shop using your MetaMask wallet connected to Ganache.

## 📖 Notes
- This is a demo project for learning purposes.
- Make sure Ganache and MetaMask are running with the correct network settings before testing.

