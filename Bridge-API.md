## How is the bridge

We need to create a bridge between the Replicate API and the Tinybird API.

``` mermaid

flowchart TD
    R([Replicate API])
    T([Tinybird API])
    B[[Bridge]]
    I{{Idea Model}}

   R --> B
   T --> B
   B --> I
   T -. Model is equal .-> I
```

This problem is caused because the two models of the APIs are bit different. So we need to transpose all data to the main Idea model. And this idea model is the model to ingest data on Tinybird.

