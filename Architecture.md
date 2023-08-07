## Architecture

This app is developed with an MVVM architecture. And their flow is this:

```mermaid
---
title: MVVM Flow 
---

flowchart LR

    REPO[Repository]
    REPLRDS[RemoteDataSource]
    VIEWMODEL[ViewModel]
    VIEW[View]
    
    REPLRDS --> REPO --> VIEWMODEL --> VIEW
```