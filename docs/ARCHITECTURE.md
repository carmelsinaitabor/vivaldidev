# Architecture — `vivaldidev`

```mermaid
flowchart LR
    A[Trigger SGT] --> B[vivaldidev] --> C[GitHub Actions] --> D[14pt PDF & Visual HTML]
    C -. failure .-> E[bot-hub Chief] -. fix .-> F[bot-hub Coder]
```
