# Blockchain-Based Fake Product Detection System

## Overview
This project implements a blockchain-based solution for detecting counterfeit products by tracking them through the supply chain. The system uses Ethereum smart contracts to register products, track their movement, and verify their authenticity.

## Features
- **Product Registration**: Manufacturers can register new products with unique identifiers
- **Supply Chain Tracking**: Products can be tracked as they move from manufacturer to distributor to retailer
- **Product Verification**: Consumers can verify product authenticity by checking the product ID
- **Immutable History**: Complete product history is stored on the blockchain for transparency

## Technology Stack
- **Smart Contracts**: Solidity
- **Blockchain Development**: Hardhat
- **Frontend**: React.js
- **Web3 Integration**: ethers.js
- **Styling**: Bootstrap

## Project Structure
```
├── contracts/            # Smart contract code
├── frontend/            # React frontend application
├── scripts/             # Deployment scripts
├── test/                # Smart contract tests
└── hardhat.config.js    # Hardhat configuration
```

## Setup Instructions

### Prerequisites
- Node.js (v14+)
- npm or yarn
- MetaMask browser extension

### Installation

1. Clone the repository

2. Install dependencies
   ```
   npm install
   ```

3. Install frontend dependencies
   ```
   cd frontend
   npm install
   cd ..
   ```

### Deployment

1. Start a local Hardhat node
   ```
   npx hardhat node
   ```

2. Deploy the smart contract to the local network
   ```
   npx hardhat run scripts/deploy.js --network localhost
   ```

3. Update the contract address in `frontend/src/App.js` with the deployed contract address

4. Start the frontend application
   ```
   cd frontend
   npm start
   ```

5. Open your browser and navigate to `http://localhost:3000`

## Usage Guide

### For Manufacturers
1. Connect your MetaMask wallet
2. Navigate to "Register Product"
3. Enter product details (serial number, ID, name, manufacturer)
4. Submit the transaction

### For Distributors/Retailers
1. Connect your MetaMask wallet
2. Navigate to "Transfer Product"
3. Enter the product's serial number
4. Verify product details
5. Enter a new product ID
6. Submit the transaction

### For Consumers
1. Navigate to "Verify Product"
2. Enter the product's serial number and ID
3. The system will verify if the product is authentic

## Testing

Run the test suite to verify the smart contract functionality:
```
npx hardhat test
```

## License
MIT