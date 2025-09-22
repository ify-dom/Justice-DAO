# Justice DAO - Crowdsourced Legal Research Platform

A decentralized autonomous organization (DAO) built on the Stacks blockchain that enables collaborative legal research with expert validation and tokenized incentives.

## Overview

Justice DAO creates a trustless platform where legal researchers can submit their work, and qualified legal experts can validate submissions through a democratic voting process. The system rewards quality research and accurate expert validation with STX tokens, fostering a self-sustaining ecosystem of legal knowledge.

## Key Features

- **Decentralized Research Submission**: Anyone can submit legal research with IPFS storage
- **Expert Validation System**: Registered legal experts vote on research quality
- **Tokenized Incentives**: Automatic STX rewards for validated research and correct expert votes
- **Reputation Scoring**: Dynamic reputation system for experts based on voting accuracy
- **Transparent Governance**: All processes are recorded on-chain for full transparency

## Contract Architecture

### Data Structures

#### Research Submissions
Each research submission contains:
- `researcher`: Principal of the submitter
- `title`: Research title (max 100 characters)
- `description`: Research description (max 500 characters)
- `category`: Legal category (max 50 characters)
- `ipfs-hash`: IPFS hash for full research document
- `status`: Current validation status
- `created-at`: Block height when submitted
- `reward-claimed`: Whether researcher has claimed rewards
- `validation-votes` & `rejection-votes`: Vote counts

#### Expert Registry
Registered experts have:
- `expert`: Principal address
- `name`: Expert name (max 50 characters)
- `specialization`: Area of expertise (max 100 characters)
- `reputation-score`: Dynamic score based on voting accuracy
- `total-validations`: Number of research items reviewed
- `active`: Whether the expert is currently active

#### User Contributions
Track user statistics:
- `total-submissions`: Number of research submissions
- `validated-submissions`: Number of accepted submissions
- `tokens-earned`: Total STX earned from the platform

## Research Status Flow

1. **SUBMITTED (1)**: Initial state after research submission
2. **UNDER_REVIEW (2)**: Minimum expert votes received, review in progress
3. **VALIDATED (3)**: Research approved by expert majority
4. **REJECTED (4)**: Research rejected by expert majority

## Core Functions

### Public Functions

#### `submit-research`
```clarity
(submit-research title description category ipfs-hash)
```
Submit new legal research for expert validation.

**Parameters:**
- `title`: Research title
- `description`: Brief description
- `category`: Legal category
- `ipfs-hash`: IPFS hash of full document

**Returns:** Research ID (uint)

#### `register-expert`
```clarity
(register-expert name specialization)
```
Register as a legal expert validator.

**Parameters:**
- `name`: Expert's name
- `specialization`: Area of legal expertise

**Returns:** Expert ID (uint)

#### `vote-on-research`
```clarity
(vote-on-research research-id validate comment)
```
Expert votes on submitted research quality.

**Parameters:**
- `research-id`: ID of research to vote on
- `validate`: true to approve, false to reject
- `comment`: Optional comment (max 200 characters)

**Requirements:**
- Caller must be registered active expert
- Cannot vote twice on same research
- Research must be in SUBMITTED status

#### `finalize-research-status`
```clarity
(finalize-research-status research-id)
```
Finalizes research status once minimum votes are received.

#### `claim-expert-reward`
```clarity
(claim-expert-reward research-id)
```
Experts claim rewards for correct votes on finalized research.

### Read-Only Functions

#### `get-research-submission`
Retrieve research submission details by ID.

#### `get-expert`
Get expert information by expert ID.

#### `get-expert-by-principal`
Get expert information by principal address.

#### `is-expert`
Check if a principal is a registered active expert.

#### `get-user-contributions`
Get user's contribution statistics.

## Economic Model

### Rewards Structure
- **Research Reward**: 1 STX (1,000,000 microSTX) for validated submissions
- **Expert Reward**: 0.5 STX (500,000 microSTX) for correct votes
- **Reputation Bonus**: +10 points for correct expert votes

### Minimum Requirements
- **Expert Votes**: 3 minimum votes required to finalize research status
- **Consensus**: Simple majority determines validation outcome

### Reputation System
- Experts start with 100 reputation points
- +10 points for each correct vote (matching final outcome)
- No points deducted for incorrect votes (encourages participation)
- Reputation affects expert credibility but not voting weight

## Security Features

### Access Controls
- Only contract owner can modify system parameters
- Only registered active experts can vote
- One vote per expert per research submission
- Rewards only claimable after finalization

### Error Handling
- `ERR_UNAUTHORIZED (1001)`: Insufficient permissions
- `ERR_NOT_FOUND (1002)`: Resource doesn't exist
- `ERR_ALREADY_EXISTS (1003)`: Duplicate registration attempt
- `ERR_INSUFFICIENT_FUNDS (1004)`: Not enough STX for transfer
- `ERR_INVALID_STATUS (1005)`: Invalid research status for operation
- `ERR_ALREADY_VOTED (1006)`: Expert already voted on research
- `ERR_NOT_EXPERT (1007)`: Caller is not registered expert

## Admin Functions

### `set-min-expert-votes`
Adjust minimum number of expert votes required for finalization.

### `set-research-reward` & `set-expert-reward`
Modify reward amounts (in microSTX).

### `deactivate-expert`
Deactivate an expert (emergency measure).

## Getting Started

### Prerequisites
- [Clarinet](https://docs.hiro.so/clarinet) for local development
- STX tokens for contract deployment and rewards
- IPFS node or service for document storage

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd justice-dao
```

2. Install dependencies:
```bash
npm install
```

3. Check contract syntax:
```bash
clarinet check
```

4. Run tests:
```bash
npm test
```

### Deployment

1. Configure network in `Clarinet.toml`
2. Deploy contract:
```bash
clarinet deploy --network testnet
```

3. Fund contract with STX for rewards
4. Register initial experts
5. Begin accepting research submissions

## Usage Examples

### Submitting Research
```clarity
;; Submit research on contract law
(contract-call? .justice-dao submit-research 
  "Smart Contract Liability Framework" 
  "Analysis of liability models in smart contract failures"
  "Contract Law"
  "QmYwAPJzv5CZsnA625s3Xf2nemtYgPpHdWEz79ojWnPbdG")
```

### Expert Registration
```clarity
;; Register as contract law expert
(contract-call? .justice-dao register-expert 
  "Dr. Jane Smith"
  "Smart Contract Law and Blockchain Regulations")
```

### Voting on Research
```clarity
;; Vote to validate research
(contract-call? .justice-dao vote-on-research 
  u1 
  true 
  "Well-researched analysis with solid legal precedents")
```

## Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## Roadmap

### Phase 1 (Current)
- ✅ Core research submission and validation
- ✅ Expert registration and voting system
- ✅ Basic reward distribution

### Phase 2 (Planned)
- [ ] Advanced reputation algorithms
- [ ] Research categorization and filtering
- [ ] Citation and reference tracking
- [ ] Integration with legal databases

### Phase 3 (Future)
- [ ] Multi-language support
- [ ] Advanced governance features
- [ ] Integration with other legal tech platforms
- [ ] Mobile application

## Technical Considerations

### IPFS Integration
- Research documents stored on IPFS for decentralization
- Only hashes stored on-chain to minimize costs
- Consider pinning services for document persistence

### Gas Optimization
- Batch operations where possible
- Use efficient data structures
- Consider layer-2 solutions for high-volume usage

### Scalability
- Current design handles moderate transaction volumes
- Consider sharding or off-chain computation for scaling
- Monitor contract size limits
