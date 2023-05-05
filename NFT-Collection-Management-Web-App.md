<br />
<p align="center">
  <img src="https://user-images.githubusercontent.com/41997352/236561800-7d726001-4a7e-4c8d-be8a-8e8331b3563b.png" width="50%" />
</p>
<br />

***

<br />

This project is a secure web app that allows users to register and save their NFT collection, royalty information, and transaction history based on their roles (admin, artist, and company). The app is built using Next.js 13, TypeScript, JWT, MetaMask, ethers.js, and Alchemy API.

<br />

## High-Level Architecture

1. [**Frontend**: Next.js 13 with TypeScript](#frontend)
2. [**Backend**: Next.js API routes or separate Node.js server with TypeScript](#backend)
3. [**Database**: MongoDB or PostgreSQL to store user, NFT collection, and transaction data](#database)
4. [**Authentication**: JWT for secure user authentication](#authentication)
5. [**Blockchain**: MetaMask for user wallets, ethers.js for Ethereum interaction, and Alchemy API for reading Ethereum blockchain](#blockchain)

<br />

## Project Setup

<br />

### Frontend

In the frontend, use Next.js with TypeScript for building the user interface. Start by initializing a new Next.js project with TypeScript:

```sh
npx create-web3-app/@latest --example with-typescript your-app-name
cd your-app-name
```

Install the required dependencies:

```sh
npm install ethers @ethersproject/providers jwt-decode @walletconnect/web3-provider
```

<br />

### Backend

You can use Next.js API routes or a separate Node.js server for backend logic. For simplicity, we will use Next.js API routes with TypeScript.

Create a `.env.local` file in your project root and add the following secrets:

```
ALCHEMY_API_KEY=your_alchemy_api_key
JWT_SECRET=your_jwt_secret
```

<br />

### Database

Choose a suitable database like MongoDB or PostgreSQL to store user, NFT collection, and transaction data. Set up database models and connection logic in the backend.

<br />

### Authentication

To implement JWT authentication, create a helper function to generate and verify tokens.

`lib/auth.ts`:

```typescript
import jwt from 'jsonwebtoken';

const JWT_SECRET = process.env.JWT_SECRET;

export function generateToken(payload: object) {
  return jwt.sign(payload, JWT_SECRET, { expiresIn: '1h' });
}

export function verifyToken(token: string) {
  return jwt.verify(token, JWT_SECRET);
}
```

<br />

### Blockchain

To interact with the Ethereum blockchain, you can use ethers.js and Alchemy API. Create a helper file for blockchain interactions.

`lib/ethers.ts`:

```typescript
import { ethers } from 'ethers';
import { AlchemyProvider } from '@ethersproject/providers';

const ALCHEMY_API_KEY = process.env.ALCHEMY_API_KEY;

export const provider = new AlchemyProvider(1, ALCHEMY_API_KEY);

export async function getAccountTransactions(address: string) {
  // Fetch transaction history using Alchemy API
}

export async function getNFTDetails(contractAddress: string, tokenId: number) {
  // Fetch NFT details using ethers.js
}
```

<br />

### Connecting MetaMask

Create a helper function for connecting MetaMask or other web3 wallets.

`lib/connectWallet.ts`:

```typescript
import { Web3Provider } from '@ethersproject/providers';
import Web3Modal from 'web3modal';
import WalletConnectProvider from '@walletconnect/web3-provider';

export async function connectWallet() {
  const providerOptions = {
    walletconnect: {
      package: WalletConnectProvider,
      options: {
        infuraId: 'your_infura_id',
      },
    },
  };

  const web3Modal = new Web3Modal({
    network: 'mainnet',
    cacheProvider: true,
    providerOptions,
  });

  const provider = await web3Modal.connect();
  return new Web3Provider(provider);
}
```
<br />
<br />

With these building blocks, you can now create frontend components and API routes to handle user registration, NFT collection management, and transaction history based on user roles.