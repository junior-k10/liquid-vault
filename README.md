# LiquidVault 🪙

## Next-Generation Bitcoin Collateral Lending Protocol

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Stacks](https://img.shields.io/badge/Stacks-2.1+-orange.svg)](https://stacks.org/)
[![Clarity](https://img.shields.io/badge/Clarity-Smart%20Contracts-purple.svg)](https://clarity-lang.org/)

## Overview

LiquidVault is a sophisticated DeFi protocol that transforms how users interact with their Bitcoin holdings by creating a trustless lending ecosystem where digital assets work harder for their owners. Through cutting-edge smart contract architecture, users can unlock instant liquidity while preserving their Bitcoin exposure.

### Key Features

- **🔒 Bitcoin-Backed Lending** - Use Bitcoin as collateral to access instant liquidity
- **⚡ AI-Driven Risk Assessment** - Advanced algorithms for intelligent loan evaluation
- **📊 Real-Time Market Monitoring** - Dynamic pricing and risk management
- **🛡️ Fail-Safe Liquidation** - Automated protection for lenders and borrowers
- **💎 Multi-Asset Support** - Supports BTC and STX as collateral assets
- **🎯 Dynamic Risk Management** - Adjustable parameters for market conditions

## Architecture

### Core Components

```text
├── Smart Contract Layer
│   ├── Loan Management System
│   ├── Collateral Vault
│   ├── Price Oracle Integration
│   └── Liquidation Engine
│
├── Risk Management
│   ├── Collateral Ratio Monitoring (150% minimum)
│   ├── Liquidation Threshold (120% trigger)
│   └── Interest Rate Calculation (5% annual)
│
└── Data Management
    ├── User Portfolio Tracking
    ├── Loan Lifecycle Management
    └── Platform Analytics
```

### Protocol Flow

```mermaid
graph TD
    A[User Deposits Collateral] --> B[System Validates Collateral]
    B --> C[User Requests Loan]
    C --> D[Risk Assessment & Approval]
    D --> E[Loan Issued]
    E --> F[Ongoing Monitoring]
    F --> G{Collateral Ratio Check}
    G -->|Healthy| F
    G -->|Below Threshold| H[Liquidation Triggered]
    E --> I[User Repays Loan]
    I --> J[Collateral Released]
```

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v1.0+
- [Node.js](https://nodejs.org/) v16+
- [Stacks Wallet](https://wallet.hiro.so/) for testnet interaction

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/junior-k10/liquid-vault.git
   cd liquid-vault
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Initialize Clarinet project**

   ```bash
   clarinet check
   ```

### Local Development

1. **Start local development environment**

   ```bash
   clarinet console
   ```

2. **Run contract checks**

   ```bash
   clarinet check
   ```

3. **Execute tests**

   ```bash
   npm test
   ```

## Contract Interface

### Core Functions

#### Platform Management

```clarity
;; Initialize the platform (Owner only)
(define-public (initialize-platform))

;; Deposit collateral to the vault
(define-public (deposit-collateral (amount uint)))
```

#### Loan Operations

```clarity
;; Request a loan with collateral
(define-public (request-loan (collateral uint) (loan-amount uint)))

;; Repay loan and release collateral
(define-public (repay-loan (loan-id uint) (amount uint)))
```

#### Administrative Functions

```clarity
;; Update collateral requirements
(define-public (update-collateral-ratio (new-ratio uint)))

;; Update liquidation threshold
(define-public (update-liquidation-threshold (new-threshold uint)))

;; Update asset prices (Oracle integration)
(define-public (update-price-feed (asset (string-ascii 3)) (new-price uint)))
```

#### Read-Only Functions

```clarity
;; Get loan details
(define-read-only (get-loan-details (loan-id uint)))

;; Get user's active loans
(define-read-only (get-user-loans (user principal)))

;; Get platform statistics
(define-read-only (get-platform-stats))

;; Get supported assets
(define-read-only (get-valid-assets))
```

## Usage Examples

### Requesting a Loan

```clarity
;; Step 1: Initialize platform (admin only)
(contract-call? .liquid-vault initialize-platform)

;; Step 2: Set BTC price (admin only)
(contract-call? .liquid-vault update-price-feed "BTC" u50000000000) ;; $50,000

;; Step 3: User deposits collateral
(contract-call? .liquid-vault deposit-collateral u200000000) ;; 2 BTC

;; Step 4: Request loan (auto-calculated based on collateral ratio)
(contract-call? .liquid-vault request-loan u200000000 u66666666666) ;; ~$66,666 loan
```

### Repaying a Loan

```clarity
;; Repay loan with interest
(contract-call? .liquid-vault repay-loan u1 u67000000000) ;; Includes interest
```

## Risk Parameters

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| **Minimum Collateral Ratio** | 150% | Required over-collateralization |
| **Liquidation Threshold** | 120% | Automatic liquidation trigger |
| **Interest Rate** | 5% annually | Fixed interest rate |
| **Platform Fee** | 1% | Protocol fee on loans |

## Error Codes

| Code | Error | Description |
|------|-------|-------------|
| `u100` | `ERR-NOT-AUTHORIZED` | Unauthorized access attempt |
| `u101` | `ERR-INSUFFICIENT-COLLATERAL` | Collateral below minimum requirement |
| `u102` | `ERR-BELOW-MINIMUM` | Amount below minimum threshold |
| `u103` | `ERR-INVALID-AMOUNT` | Invalid amount specified |
| `u104` | `ERR-ALREADY-INITIALIZED` | Platform already initialized |
| `u105` | `ERR-NOT-INITIALIZED` | Platform not initialized |
| `u106` | `ERR-INVALID-LIQUIDATION` | Invalid liquidation attempt |
| `u107` | `ERR-LOAN-NOT-FOUND` | Loan does not exist |
| `u108` | `ERR-LOAN-NOT-ACTIVE` | Loan is not active |
| `u109` | `ERR-INVALID-LOAN-ID` | Invalid loan identifier |
| `u110` | `ERR-INVALID-PRICE` | Invalid price feed data |
| `u111` | `ERR-INVALID-ASSET` | Unsupported asset type |

## Testing

### Running Tests

```bash
# Run all tests
npm test

# Run specific test file
npm test liquid-vault.test.ts

# Run with coverage
npm run test:coverage
```

### Test Coverage

The test suite covers:

- ✅ Platform initialization
- ✅ Collateral deposit functionality
- ✅ Loan request and approval
- ✅ Interest calculation accuracy
- ✅ Repayment processing
- ✅ Liquidation scenarios
- ✅ Administrative functions
- ✅ Error handling

## Security Considerations

### Implemented Safeguards

1. **Access Control** - Owner-only administrative functions
2. **Input Validation** - Comprehensive parameter checking
3. **Overflow Protection** - Safe arithmetic operations
4. **State Validation** - Platform initialization checks
5. **Asset Validation** - Multi-layer price feed verification

### Audit Recommendations

- [ ] External security audit
- [ ] Formal verification of critical functions
- [ ] Stress testing under extreme market conditions
- [ ] Oracle manipulation resistance testing

## Deployment

### Testnet Deployment

```bash
# Deploy to testnet
clarinet deployments apply -p testnet

# Verify deployment
clarinet deployments check -p testnet
```

### Mainnet Deployment

```bash
# Deploy to mainnet (requires careful review)
clarinet deployments apply -p mainnet
```

## Roadmap

### Phase 1 - Core Protocol ✅

- [x] Basic lending functionality
- [x] Collateral management
- [x] Interest calculation
- [x] Liquidation mechanism

### Phase 2 - Enhanced Features 🚧

- [ ] Multiple collateral types
- [ ] Variable interest rates
- [ ] Governance token integration
- [ ] Advanced oracle integration

### Phase 3 - Ecosystem Integration 📋

- [ ] DEX integration
- [ ] Cross-chain bridges
- [ ] Mobile application
- [ ] Analytics dashboard

## Contributing

We welcome contributions to LiquidVault! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Setup

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Ensure all tests pass
6. Submit a pull request

### Code Style

We follow the [Clarity Style Guide](https://book.clarity-lang.org/ch02-00-clarity-style-guide.html) and use:

- Consistent naming conventions
- Comprehensive documentation
- Error handling best practices

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
