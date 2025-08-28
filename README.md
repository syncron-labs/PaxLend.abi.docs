[![Paxeer Network](https://img.shields.io/badge/Network-Paxeer-35b7ff?style=for-the-badge)](https://paxeer.network/)
[![PaxLend Protocol](https://img.shields.io/badge/Protocol-PaxLend-74f05a?style=for-the-badge)](https://paxeer.network/paxlend)
![Powered by Arbitrum](https://img.shields.io/badge/Powered%20by-Arbitrum-28A0F0?style=for-the-badge&logo=arbitrum&logoColor=white)
![Data Availability by Celestia](https://img.shields.io/badge/DA-Celestia-7B2BF9?style=for-the-badge&logo=celestia&logoColor=white)
![Built on Ethereum](https://img.shields.io/badge/Rollup%20of-Ethereum-627EEA?style=for-the-badge&logo=ethereum&logoColor=white)
![Status: In Development](https://img.shields.io/badge/Status-In%20Development-35b7ff?style=for-the-badge)
![Status: Mainnet Live](https://img.shields.io/badge/Status-Mainnet%20Live-74f05a?style=for-the-badge)

## Introduction

This document outlines the Application Binary Interface (ABI) for the Paxeer Lending Protocol. The system consists of four main contracts:

* **`PriceOracle.sol`**: A simple, owner-controlled oracle to set asset prices. The backend will likely read from this but not write to it.
* **`PaxLendRulebook.sol`**: The "brain" of the protocol. The backend engine will primarily write to this contract to set rates, collateral factors, and user borrow allowances.
* **`PaxLendDepositNFT.sol`**: The contract that mints and tracks deposit NFTs. The backend will read from this to determine a user's collateral.
* **`PaxLendVault.sol`**: The main contract holding all funds. The backend will monitor its events to keep the off-chain database synchronized with on-chain activity.

**Note:** All interactions should be directed at the **proxy addresses** deployed for the Rulebook, DepositNFT, and Vault contracts, using the ABI of the implementation contracts.

---
## `PriceOracle.sol`

Controls the asset prices used throughout the protocol.

### Write Functions (Owner Only)

| Function | Description |
| :--- | :--- |
| `setAssetPrice` | Sets the price for a given asset. The `owner` of this contract is responsible for keeping prices updated. |

**Parameters**
| Name | Type | Description |
| :--- | :--- | :--- |
| `_assetAddress` | `address` | The ERC20 token address of the asset. |
| `_price` | `uint256` | The price in USD, scaled by 10^18 (e.g., $3000.50 is `3000500000000000000000`). |

### Read Functions (Public)

| Function | Returns | Description |
| :--- | :--- | :--- |
| `getAssetPrice` | `uint256` | Returns the price of the specified asset, scaled by 10^18. |
| `DECIMALS` | `uint8` | Returns the number of decimals used for prices (always 18). |

### Events

| Event | Parameters | Description |
| :--- | :--- | :--- |
| `PriceUpdated` | `address indexed asset`, `uint256 price` | Emitted whenever an asset's price is updated. |

---
## `PaxLendRulebook.sol`

The primary contract for the backend engine to control the protocol's rules.

### Write Functions (Admin Only)

These are the core functions your backend engine will call. The `admin` key must be kept secure.

| Function | Description |
| :--- | :--- |
| `updateAssetConfig` | The main function to set market parameters for an asset. |
| `updateBorrowAllowance` | Sets the total amount a specific user is allowed to borrow for a specific asset, based on off-chain credit calculations. |
| `updateLoanDuration` | Sets the loan term (in seconds) for a user's next borrow action for a specific asset. |

**`updateAssetConfig` Parameters**
| Name | Type | Description |
| :--- | :--- | :--- |
| `_asset` | `address` | The ERC20 token address. |
| `_borrowRate` | `uint256` | The borrow interest rate per second, scaled by 10^18. |
| `_lendRate` | `uint256` | The lend interest rate per second, scaled by 10^18. |
| `_collateralFactor` | `uint256` | A value from 0-10000 representing 0-100% (e.g., 7500 for 75%). |

**`updateBorrowAllowance` Parameters**
| Name | Type | Description |
| :--- | :--- | :--- |
| `_user` | `address` | The user's wallet address. |
| `_asset` | `address` | The asset they are allowed to borrow. |
| `_newAmount` | `uint256` | The total borrow limit for that asset, scaled to the asset's decimals. |

 **`updateLoanDuration` Parameters**
| Name | Type | Description |
| :--- | :--- | :--- |
| `_user` | `address` | The user's wallet address. |
| `_asset` | `address` | The asset they are borrowing. |
| `_durationSeconds`| `uint256` | The length of the loan in seconds (e.g., `2592000` for 30 days). |

### Write Functions (Owner Only)

| Function | Description |
| :--- | :--- |
| `setMaxBorrowRate` | Sets a global safety limit on borrow rates to prevent admin error or compromise. |
| `setPriceOracle` | Updates the `PriceOracle` contract address. |

### Read Functions (Public)

| Function | Returns | Description |
| :--- | :--- | :--- |
| `getAssetConfig` | `AssetConfig struct` | Returns a struct containing `borrowRatePerSecond`, `lendRatePerSecond`, and `collateralFactor` for an asset. |
| `getSupportedAssets`| `address[]` | Returns an array of all asset addresses that have been configured. |
| `userBorrowAllowance`| `uint256` | Returns the specific borrow limit for a user and asset. |
| `userLoanDurations` | `uint256` | Returns the loan term for a user and asset. |
| `priceOracle` | `address` | Returns the address of the `PriceOracle` contract. |

### Events

| Event | Parameters | Description |
| :--- | :--- | :--- |
| `AssetConfigUpdated` | `address indexed asset`, `uint256 borrowRate`, `uint256 lendRate`, `uint256 collateralFactor` | Emitted when an asset's market parameters are set. |
| `BorrowAllowanceUpdated` | `address indexed user`, `address indexed asset`, `uint256 newAmount` | Emitted when a user's borrow limit is updated. |

---
## `PaxLendDepositNFT.sol`

The backend will read from this contract to get a user's collateral details.

### Read Functions (Public)

| Function | Returns | Description |
| :--- | :--- | :--- |
| `getDepositInfo` | `DepositInfo struct` | The primary read function. Takes a `tokenId` and returns a struct containing `asset`, `principalAmount`, and `depositTimestamp`. |
| `balanceOf` | `uint256` | Standard ERC721. Returns the number of deposit NFTs a user owns. |
| `tokenOfOwnerByIndex` | `uint256` | Crucial for calculating total collateral. Takes a `userAddress` and an `index` (from 0 to `balanceOf - 1`) and returns the `tokenId` at that index. |
| `ownerOf` | `address` | Standard ERC721. Returns the owner of a specific `tokenId`. |

### Events

| Event | Parameters | Description |
| :--- | :--- | :--- |
| `DepositMinted` | `address indexed owner`, `uint256 indexed tokenId`, `address indexed asset`, `uint256 amount` | Emitted when a user deposits funds and receives an NFT. |
| `Transfer` | `address indexed from`, `address indexed to`, `uint256 indexed tokenId` | Standard ERC721 event. The backend should monitor this to track when users transfer ownership of their deposits. |

---
## `PaxLendVault.sol`

The backend engine must monitor events from this contract to keep its database synchronized with on-chain user actions.

### Write Functions (Public - Called by Users/Liquidators)

The backend needs to be aware of these functions. The `liquidate` function is of special interest.

| Function | Description |
| :--- | :--- |
| `liquidate` | Allows a third-party (which could be the backend engine's wallet) to repay the debt of an unhealthy or overdue loan. The backend should monitor for accounts that meet liquidation criteria and trigger this function. |

**`liquidate` Parameters**
| Name | Type | Description |
| :--- | :--- | :--- |
| `_borrower` | `address` | The address of the user whose position is being liquidated. |
| `_repayAsset` | `address` | The ERC20 address of the asset being repaid. |
| `_repayAmount`| `uint256` | The amount of the debt to repay. |

### Read Functions (Public)

| Function | Returns | Description |
| :--- | :--- | :--- |
| `getAccountHealth`| `(uint256, uint256)` | The most important view function for the backend. Takes a `userAddress` and returns their `totalCollateralUSD` and `totalDebtUSD`, both scaled by 10^18. This is used to determine if a user is eligible for liquidation. |
| `userDebts` | `(uint256, uint256, uint256)` | The public getter for the `Debt` struct. Takes a `userAddress` and `assetAddress` and returns a tuple of `(principal, lastAccrualTimestamp, dueDate)`. |

### Events (Critical for Backend Monitoring)

Your backend engine **must** subscribe to and process these events to maintain an accurate off-chain state of user balances and debts.

| Event | Parameters | Description |
| :--- | :--- | :--- |
| `Deposit` | `address indexed user`, `address indexed asset`, `uint256 amount`, `uint256 indexed nftTokenId` | Emitted when a user deposits funds. |
| `Withdraw` | `address indexed user`, `address indexed asset`, `uint256 principal`, `uint256 interest`, `uint256 indexed nftTokenId` | Emitted when a user withdraws a deposit. |
| `Borrow` | `address indexed user`, `address indexed asset`, `uint256 amount` | Emitted when a user borrows funds. |
| `Repay` | `address indexed user`, `address indexed asset`, `uint256 amount` | Emitted when a user repays a portion of their debt. |
| `Liquidate` | `address indexed liquidator`, `address indexed borrower`, `address indexed asset`, `uint256 amount` | Emitted when a liquidation occurs. |
