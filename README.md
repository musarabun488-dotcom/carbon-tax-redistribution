
A blockchain-based platform that collects carbon taxes from registered entities and redistributes funds transparently to verified ecological restoration projects. The system ensures accountability through on-chain governance, milestone-based fund releases, and comprehensive audit trails.

## Overview

This smart contract manages the complete lifecycle of carbon tax collection and redistribution:

- **Tax Collection**: Entities register and submit carbon tax payments based on their emissions
- **Project Registration**: Environmental projects apply for funding with detailed proposals
- **Governance**: Token-weighted voting system for project approval and fund allocation decisions
- **Distribution**: Milestone-based fund releases to approved projects with verification requirements
- **Transparency**: Complete on-chain records of all transactions and project progress

## Key Features

### Tax Collection & Management
- Entity registration with emission profiles
- Quarterly tax payment submission
- Automated tax calculation based on emission levels
- Payment history tracking per entity

### Project Funding
- Detailed project proposal submission
- Budget and milestone planning
- Multi-stage approval process
- Escrow-based fund management

### Governance System
- Stake-based voting rights
- Proposal creation and voting periods
- Quorum requirements for decisions
- Vote weight calculations

### Fund Distribution
- Milestone-based payment releases
- Verification requirements before payments
- Progress tracking for all funded projects
- Automated fund allocation from tax pool

### Transparency & Auditing
- Public access to all tax payments
- Project status and funding visibility
- Complete transaction history
- Real-time statistics and metrics

## Contract Functions

### Administrative Functions
- `initialize`: Set up contract with governance parameters
- `register-entity`: Register tax-paying entities
- `register-project`: Submit project proposals for funding

### Tax Operations
- `submit-tax-payment`: Record tax payments from entities
- `get-entity-info`: Retrieve entity registration details
- `get-total-taxes-collected`: View total tax pool

### Project Management
- `approve-project`: Governance approval for projects
- `submit-milestone`: Projects report milestone completion
- `verify-milestone`: Validators confirm milestone achievement
- `distribute-funds`: Release funds for verified milestones

### Governance
- `stake-tokens`: Lock tokens for voting power
- `unstake-tokens`: Withdraw staked tokens
- `create-proposal`: Submit governance proposals
- `vote-on-proposal`: Cast votes on active proposals
- `execute-proposal`: Apply approved proposal changes

### Queries
- `get-project-details`: Full project information
- `get-milestone-info`: Milestone status and verification
- `get-proposal-details`: Governance proposal data
- `get-staking-info`: User stake and voting power
- `get-statistics`: System-wide metrics

## Data Structures

### Entity Profile
- Entity ID and registration timestamp
- Emission levels and tax status
- Total taxes paid and payment history
- Current compliance status

### Project Record
- Project details and funding requirements
- Milestone breakdown and budget allocation
- Approval status and voting results
- Funds distributed and remaining balance

### Governance Proposal
- Proposal parameters and voting period
- Vote tallies (for/against)
- Execution status and results
- Quorum tracking

## Security Considerations

- Only registered entities can submit tax payments
- Projects must be approved before receiving funds
- Milestone verification required before fund release
- Voting power proportional to staked tokens
- Time-locked governance periods prevent manipulation
- Read-only functions for data transparency

## Usage Flow

1. **Entity Registration**: Carbon-emitting entities register with emission data
2. **Tax Submission**: Entities submit quarterly tax payments
3. **Project Application**: Environmental projects submit proposals
4. **Governance Review**: Stakeholders vote on project approvals
5. **Fund Allocation**: Approved projects receive budget allocation
6. **Milestone Execution**: Projects complete and report milestones
7. **Verification**: Validators verify milestone completion
8. **Fund Distribution**: Verified milestones trigger payment releases
9. **Progress Tracking**: Public monitoring of project advancement

## Development

Built with Clarinet and Clarity smart contract language.

### Setup
```bash
clarinet check
```

### Testing
Run contract verification to ensure syntax correctness.

## License

This project is open-source and available for environmental impact initiatives.
