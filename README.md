# Web3 Assignment - Storage Smart Contract

This project contains a simple `Storage` smart contract implemented and deployed using both **Hardhat** and **Foundry** frameworks across **Lisk Sepolia** and **Arcology Testnet**.

## Project Structure

- `hardhat/`: Hardhat project for deployment on both Lisk and Arcology.
- `foundry_arc/arc/`: Foundry project specifically for Arcology Testnet.
- `foundry_lisk/lisk/`: Foundry project specifically for Lisk Sepolia.

---

## Deployment Addresses

### 1. Lisk Sepolia (Chain ID: 4202)
Standard and alternative deployments found across Hardhat and Foundry.

| Deployment Type | Framework | Address |
| :--- | :--- | :--- |
| **Primary (Ignition)** | Hardhat | `0xC020D89ee694EA39A168dBa25c0B3D4215A85bA0` |
| **Foundry Run #1** | Foundry | `0x5d43267c50b457b58cb94577aa977c5cd21cc071` |
| **Foundry Run #2** | Foundry | `0x9fb0b50b9238239cd7292c36ea3f879813d3f993` |
| **Deployer Wallet** | - | `0xffc7099a31466aae1d9e275e015bebeafea02871` |

### 2. Arcology Testnet (Chain ID: 5042002)
Standard and alternative deployments found across Hardhat and Foundry.

| Deployment Type | Framework | Address |
| :--- | :--- | :--- |
| **Primary (Ignition)** | Hardhat | `0x9Fb0B50b9238239cd7292C36ea3F879813D3f993` |
| **Foundry Deployment** | Foundry | `0x5d43267c50b457b58cb94577aa977c5cd21cc071` |
| **Alternative/Suspected**| - | `0x9fb0b50b9238239cd7292c36ea3f879813d3f993` |
| **Deployer Wallet** | - | `0xffc7099a31466aae1d9e275e015bebeafea02871` |

---

## Network Details

### Lisk Sepolia
- **RPC URL:** `https://rpc.sepolia-api.lisk.com`
- **Chain ID:** `4202`
- **Explorer:** [https://sepolia-blockscout.lisk.com](https://sepolia-blockscout.lisk.com)

### Arcology Testnet
- **RPC URL:** `https://rpc.testnet.arc.network`
- **Chain ID:** `5042002`
- **Explorer:** [https://testnet.arcscan.app](https://testnet.arcscan.app)

---

## How to Interact

### Using Hardhat
Navigate to the `hardhat` directory:
```bash
cd hardhat
npx hardhat help
```

### Using Foundry
Navigate to either foundry directory:
```bash
# For Arcology
cd foundry_arc/arc

# For Lisk
cd foundry_lisk/lisk
```
Interact using `cast`:
```bash
# Read value
cast call <CONTRACT_ADDRESS> "retrieve()(uint256)" --rpc-url <RPC_URL>

# Store value
cast send <CONTRACT_ADDRESS> "store(uint256)" <VALUE> --rpc-url <RPC_URL> --private-key <YOUR_PRIVATE_KEY>
```
