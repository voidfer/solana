- Concept
  - Solana account model
    - Account ownership
    - Lamports and data
    - Signers and writable accounts    
    - Program-derived addresses (PDAs)
    - Account initialization and serialization

  - Native Solana programs
    - Account validation
    - Instruction processing
    - Cross-program invocations (CPI)
    - System program interactions
    - Rent and account lifecycle

  - Anchor framework
    - Account constraints
    - Seeds and bumps
    - Signer validation
    - has_one
    - init, close and realloc

  - Security vulnerabilities
    - Missing signer checks
    - Account substitution
    - Missing ownership validation
    - PDA validation mistakes
    - Arithmetic errors
    - Incorrect CPI authorization

  - Real auditing practice
    - Study historical audit reports
    - reproduce vulnerabilities in local test environments 
    - write professional findings with impact and remediation.

  - Resources worth studying
    - Solana official documentation 
    - Anchor documentation 
    - Sealevel attack examples 
    - Solana program examples 
    - Cantina security competitions 

- Theory
  - What fields does an account have, and what does the owner field control?
  - Why are programs stateless, and where does state live?
  - What are lamports, and what is rent exemption?
  - What's the difference between a signer and an authority?
  - What is a PDA, why does it have no private key, and what does invoke_signed do?
  - What is a CPI, and why is it risky when the program being called isn't verified?
  - What does the 8-byte Anchor discriminator protect against?
  - Why does the caller control all instruction data, and what does that mean for 
    validation?

- Spec

- Plain Actions
  - psudocode
  - data flow
  - archtecture pattern

- Implementation
  - domain
  - primitive
  - dumbest version work
    - struggle 15-20
    - search
    - example
    - dumbest idea work

- Integrate
- Review 
- Security Review
