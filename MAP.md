# Project Map: BMD Legacy (Inside-Out View)

This map provides a comprehensive overview of the project, connecting the internal technical architecture with the external business context.

## 1. The "Inside" (Technical Architecture)
This diagram shows the internal structure of the BMD Legacy platform.

```mermaid
graph TD
    subgraph Frontend [UI Layer]
        A[Dashboard] --> B[Accounting Reports]
        A --> C[Investor Portal]
        A --> D[Risk Visualization]
    end

    subgraph Backend [Logic & API Layer]
        E[API Gateway] --> F[Accounting Engine]
        E --> G[Investor Management]
        E --> H[Document Generator]
        F --> I[Ledger Logic]
        G --> J[Investor Type Rules]
    end

    subgraph Data [Persistence Layer]
        K[(Financial Database)]
        L[(Document Store)]
    end

    B --- E
    C --- E
    F --- K
    G --- K
    H --- L
```

## 2. The "Out" (Business Context & Documentation)
This diagram maps the project to its external ecosystem and the provided Tripoli Hub context.

```mermaid
graph LR
    subgraph Business_Strategy [Strategy]
        BMD[BMD Legacy] --- TH[Tripoli Hub Partnership]
    end

    subgraph Stakeholders [Investors]
        Inv[Investors] --- Pitch[Investor Pitch]
        Inv --- Types[Investor Types]
    end

    subgraph Documentation [Context Files]
        Pitch --- P1[Tripoli_Hub_Investor_Pitch.pptx]
        Types --- P2[HOW TO HANDLE EACH INVESTOR TYPE.docx]
        TH --- P3[Tripoli_Hub_Financial_and_Risk_Documentation]
    end

    BMD --> Frontend
    TH --> Backend
```

## 3. The 8D Project Model
The project is organized into 8 dimensions for holistic management.

```mermaid
mindmap
  root((BMD Legacy 8D))
    D1: Strategy & Context
    D2: Logic & Process
    D3: Architecture & Tech
    D4: Timeline & Roadmap
    D5: Finance & Cost
    D6: Sustainability & Growth
    D7: Operations & Security
    D8: Risk & Investor Relations
```

## Documentation Links
- [8D Model Framework](docs/8D_Model/Framework.md)
- [D1: Strategy & Context](docs/8D_Model/D1_Strategy_Context.md)
- [D2: Logic & Process](docs/8D_Model/D2_Logic_Process.md)
- [D3: Architecture & Tech](docs/8D_Model/D3_Architecture.md)
- [D4: Timeline & Roadmap](docs/8D_Model/D4_Timeline.md)
- [D5: Finance & Cost](docs/8D_Model/D5_Finance_Cost.md)
- [D6: Sustainability & Growth](docs/8D_Model/D6_Sustainability.md)
- [D7: Operations & Security](docs/8D_Model/D7_Operations.md)
- [D8: Risk & Investor Relations](docs/8D_Model/D8_Risk_Investor.md)
