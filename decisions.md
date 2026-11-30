# Transaction decisions
- APPROVE: Required checks passed.
- VERIFY: The transaction needs manual review.
- DECLINE: The transaction failed a required check.

### DECLINE clarification
Mandatory checks include identity verification, sufficient funds, and transaction-limit validation.
Example: if identity verification fails, the transaction must be declined, even if the other checks pass.
