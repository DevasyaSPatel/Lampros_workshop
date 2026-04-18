# Integration Map

How components connect and what data flows between them.

### Erc721-stylus --> Frontend-scaffold

- **Source**: Erc721-stylus (`199b6ec1`)
  - Output ports: NFT Contract (contract)
- **Target**: Frontend-scaffold (`65bc3f7d`)
  - Input ports: Contract ABI (contract), Network Config (config)

### Frontend-scaffold --> Wallet-auth

- **Source**: Frontend-scaffold (`65bc3f7d`)
  - Output ports: App Context (config)
- **Target**: Wallet-auth (`a197ad39`)
  
