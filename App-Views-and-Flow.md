## Views

In this application we find them with 5 main views, which are made up of:

- SplashView: Loading view
- HomeView: A list of Ideas components
- DetailView: A detail view of the selected idea
- NewArtworkView: A form for generate the prompt
- LoadingView: A view showed during the generation


## Secuence Diagram

Once all the previous views are displayed, this would be the main flow of the application:

```mermaid
---
title: Main Secuence Diagram 
---

sequenceDiagram

    participant SPLASH as SplashView
    participant HOME as HomeView
    participant DETAIL as DetailView
    participant NEWART as NewArtworkView
    participant LOAD as LoadingView

    SPLASH->>HOME: Chargue data
    HOME->>DETAIL: User pulse the IdeaComponent
    HOME->>NEWART: User pulse the NewArtworkButton
    NEWART->>LOAD: User pulse the GenerateButton
    LOAD->>DETAIL: After generation

    DETAIL->>HOME: User pulse the returnButton

```