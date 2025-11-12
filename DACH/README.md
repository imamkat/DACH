# Digital Art Commission Hub Smart Contract

## Overview

Digital Art Commission Hub is an innovative blockchain-powered platform built on the Stacks blockchain using Clarity smart contracts. The system manages digital art commissions, tracks artist productivity, and distributes commission payments through transparent, verifiable smart contract execution.

By leveraging blockchain transparency and immutability, the platform creates trustworthy records of artistic production while providing fair, automated compensation mechanisms that eliminate traditional payment disputes and intermediary friction.

## Features

- **Artist Registration**: Simple onboarding for digital creators
- **Project Management**: Establish commissions with piece-count requirements
- **Artwork Delivery**: Submit completed artwork batches with progress tracking
- **Commission Payments**: Automated token distribution upon project completion
- **Artist Accolades**: Earn permanent achievement badges for creative work
- **Mastery Ranking**: Progress through artist tiers based on creativity score
- **Fund Administration**: Secure gallery fund management

## Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) - Clarity development environment
- [Stacks Wallet](https://www.hiro.so/wallet) - For contract interactions
- Basic understanding of Clarity smart contracts
- Node.js (v14 or higher) for development tools

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/digital-art-commission-hub.git
cd digital-art-commission-hub
```

2. Install Clarinet:
```bash
brew install clarinet
```

3. Initialize project:
```bash
clarinet integrate
```

4. Run tests:
```bash
clarinet test
```

## Smart Contract Architecture

### Data Variables

- **gallery-curator** (principal): Administrative authority holder
- **art-fund** (uint): Token pool for commission payments
- **artist-community** (uint): Total number of registered artists

### Data Maps

#### digital-artists
Artist profile storage:
- `creativity-score` (uint): Accumulated reputation points
- `artworks-submitted` (uint): Total pieces delivered
- `mastery-rank` (uint): Current tier level
- `last-submission-time` (uint): Last activity timestamp
- `commission-earnings` (uint): Total income earned
- `open-projects` (uint): Active project count

#### art-projects
Project tracking records:
- `artwork-requirement` (uint): Target piece count
- `pieces-delivered` (uint): Current progress
- `project-expiration` (uint): Deadline timestamp
- `project-concluded` (bool): Completion status
- `commission-value` (uint): Payment amount
- `art-medium` (string-ascii 20): Creative category

#### artist-accolades
Achievement collections:
- List of up to 10 accolade titles per artist

## Functions

### Public Functions

#### `register-digital-artist()`
Registers a new artist in the hub.

**Returns**: `(ok true)` on success

**Errors**:
- `ERR-ARTIST-REGISTERED`: Already registered

**Example**:
```clarity
(contract-call? .art-commission-hub register-digital-artist)
```

#### `establish-art-project(piece-count, completion-deadline, medium-style)`
Creates a new commission project.

**Parameters**:
- `piece-count` (uint): Number of pieces to deliver
- `completion-deadline` (uint): Project deadline (future timestamp)
- `medium-style` (string-ascii 20): Art medium classification

**Returns**: `(ok project-ref)`

**Example**:
```clarity
(contract-call? .art-commission-hub establish-art-project u10 u1735000000 "Digital Painting")
```

#### `deliver-artwork-batch(project-ref, piece-quantity)`
Submits completed artwork for project.

**Parameters**:
- `project-ref` (uint): Project identifier
- `piece-quantity` (uint): Pieces completed in batch

**Returns**: `(ok {delivered: uint, concluded: bool, score: uint})`

**Example**:
```clarity
(contract-call? .art-commission-hub deliver-artwork-batch u1 u4)
```

#### `claim-commission-payment(project-ref)`
Withdraws payment for concluded project.

**Parameters**:
- `project-ref` (uint): Completed project ID

**Returns**: `(ok commission-value)`

**Example**:
```clarity
(contract-call? .art-commission-hub claim-commission-payment u1)
```

### Read-Only Functions

#### `query-artist-record(artist)`
Retrieves complete artist profile.

**Parameters**:
- `artist` (principal): Artist address

**Returns**: Artist profile or none

#### `query-project-record(artist, project-ref)`
Fetches specific project details.

**Parameters**:
- `artist` (principal): Artist address
- `project-ref` (uint): Project identifier

**Returns**: Project data or none

#### `query-artist-accolades(artist)`
Returns earned accolade list.

**Parameters**:
- `artist` (principal): Artist address

**Returns**: Accolade list or none

#### `query-hub-statistics()`
Provides platform statistics.

**Returns**: `{community-size: uint, fund-balance: uint}`

### Administrative Functions

#### `allocate-art-fund(funding-amount)`
Adds funds to commission pool (curator only).

**Parameters**:
- `funding-amount` (uint): Token amount to deposit

**Returns**: `(ok true)`

#### `delegate-curator-role(successor-curator)`
Transfers contract ownership (curator only).

**Parameters**:
- `successor-curator` (principal): New curator address

**Returns**: `(ok true)`

## Usage Examples

### Complete Commission Workflow

```clarity
;; 1. Register as artist
(contract-call? .art-commission-hub register-digital-artist)

;; 2. Create a commission project
(contract-call? .art-commission-hub establish-art-project 
  u20            ;; Deliver 20 pieces
  u1735000000    ;; Deadline
  "3D Modeling"  ;; Medium
)
;; Returns: (ok u1)

;; 3. Deliver artwork in batches
(contract-call? .art-commission-hub deliver-artwork-batch u1 u8)
;; Returns: (ok {delivered: u8, concluded: false, score: u80})

(contract-call? .art-commission-hub deliver-artwork-batch u1 u7)
;; Returns: (ok {delivered: u15, concluded: false, score: u150})

(contract-call? .art-commission-hub deliver-artwork-batch u1 u5)
;; Returns: (ok {delivered: u20, concluded: true, score: u200})

;; 4. Claim commission payment
(contract-call? .art-commission-hub claim-commission-payment u1)
;; Returns: (ok u2000)

;; 5. View artist profile
(contract-call? .art-commission-hub query-artist-record tx-sender)

;; 6. Check accolades
(contract-call? .art-commission-hub query-artist-accolades tx-sender)
```

### Curator Operations

```clarity
;; Allocate funds (curator only)
(contract-call? .art-commission-hub allocate-art-fund u150000)

;; Delegate curator role
(contract-call? .art-commission-hub delegate-curator-role 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

## Testing

Execute test suite:

```bash
clarinet test
```

Example tests:

```clarity
;; Test artist registration
(define-public (test-artist-registration)
  (let ((result (contract-call? .art-commission-hub register-digital-artist)))
    (asserts! (is-ok result) (err u1))
    (ok true)
  )
)

;; Test project creation
(define-public (test-project-creation)
  (begin
    (unwrap! (contract-call? .art-commission-hub register-digital-artist) (err u1))
    (let ((project (contract-call? .art-commission-hub establish-art-project u15 u1735000000 "Animation")))
      (asserts! (is-ok project) (err u2))
      (ok true)
    )
  )
)
```

## Deployment

### Testnet Deployment

1. Configure Clarinet.toml:
```toml
[network]
name = "testnet"
```

2. Deploy contract:
```bash
clarinet deploy --testnet
```

### Mainnet Deployment

1. Update configuration
2. Deploy:
```bash
clarinet deploy --mainnet
```

3. Allocate art fund immediately

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u100 | ERR-PERMISSION-DENIED | Curator privileges required |
| u101 | ERR-ARTIST-REGISTERED | Artist already registered |
| u102 | ERR-ARTIST-UNKNOWN | Artist profile not found |
| u103 | ERR-SPECIFICATION-FAILED | Invalid project parameters |
| u104 | ERR-GALLERY-EMPTY | Insufficient fund balance |
| u105 | ERR-PAYMENT-FAILED | Invalid payment amount |
| u106 | ERR-SUBMISSION-FAILED | Invalid artwork submission |
| u107 | ERR-PROJECT-FAILED | Project not found |

## Scoring System

### Creativity Score
- Each piece delivered = 10 creativity points
- Formula: `score += piece-quantity * 10`

### Mastery Rank
- Rank = 1 + (enhanced-score / 1000)
- Progression:
  - Rank 1: 0-999 points
  - Rank 2: 1000-1999 points
  - Rank 3: 2000-2999 points

### Commission Value
- Base rate: 100 tokens per piece
- Formula: `commission = 100 * (piece-count / 100)`

## Integration Guide

### Frontend Integration

```javascript
import { openContractCall } from '@stacks/connect';

// Register artist
const registerArtist = async () => {
  await openContractCall({
    contractAddress: 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM',
    contractName: 'art-commission-hub',
    functionName: 'register-digital-artist',
    functionArgs: [],
  });
};

// Create project
const createProject = async (pieces, deadline, medium) => {
  await openContractCall({
    contractAddress: 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM',
    contractName: 'art-commission-hub',
    functionName: 'establish-art-project',
    functionArgs: [
      uintCV(pieces),
      uintCV(deadline),
      stringAsciiCV(medium)
    ],
  });
};
```

## Use Cases

1. **Freelance Marketplaces**: Manage commissions with transparent payment terms
2. **NFT Creation Studios**: Track artist contributions and distribute payments
3. **Corporate Design Departments**: Internal project management and performance tracking
4. **Art Education**: Student portfolio building with verifiable credentials
5. **Artist Cooperatives**: Collective commission management with equitable splits

## Security Features

- Curator-only fund management
- Project deadline enforcement
- Duplicate registration prevention
- Fund balance validation
- Input parameter sanitization

## Roadmap

- [ ] Multi-artist collaboration projects
- [ ] Milestone-based partial payments
- [ ] Client review and approval workflow
- [ ] IPFS artwork storage integration
- [ ] NFT minting upon completion
- [ ] Reputation-based commission rates

## Contributing

Contributions welcome:

1. Fork the repository
2. Create feature branch (`git checkout -b feature/art-feature`)
3. Commit changes (`git commit -m 'Add art feature'`)
4. Push to branch (`git push origin feature/art-feature`)
5. Open Pull Request
