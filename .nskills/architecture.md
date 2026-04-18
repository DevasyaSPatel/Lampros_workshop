# Architecture

## Dependency Graph

```mermaid
graph TD
  199b6ec1["Erc721-stylus (erc721-stylus)"]
  65bc3f7d["Frontend-scaffold (frontend-scaffold)"]
  a197ad39["Wallet-auth (wallet-auth)"]
  199b6ec1 --> 65bc3f7d
  65bc3f7d --> a197ad39
```

## Execution / Implementation Order

1. **Erc721-stylus** (`199b6ec1`)
2. **Frontend-scaffold** (`65bc3f7d`)
3. **Wallet-auth** (`a197ad39`)
