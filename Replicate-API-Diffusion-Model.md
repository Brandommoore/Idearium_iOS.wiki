# Understanding the API

There are some of my notes to understand how the API works and how i can get the call.

## API Workflow

After read the documentation of the API we can know that the workflow is like this:

```mermaid
---
title: API Workflow
---
flowchart LR;
    A[POST API Call]  -- API Returns a JSON --> B[API JSON Response] -- `status` is starting --> C[API Prediction Refetch] -- `status` is completed --> D[Prediction Completed]

```

The api returns a JSON, into this JSON there is a property called ```status```, and its value is starting in the first time. We need to use the ```id``` param to refetch the call to the API to get the final prediction. 

For more details about how this workflow is implemented, go to the implement section of the wiki. -- WE NEED TO INSERT A LINK --

## Creating a call

For create a call to the replicate API through HTTPs call we need a model version,  input prompt and  AuthorizationToken. On the replicate web we have an example of the call but using CURL. We need to transform this example into a Swift URLRequest.

``` bash
# This is the example on replicate Web

curl -s -X POST \
  -d '{"version": "ac732df83cea7fff18b8472768c88ad041fa750ff7682a21affe81863cbe77e4", "input": {"prompt": "a vision of paradise. unreal engine"}}' \
  -H "Authorization: Token $REPLICATE_API_TOKEN" \
  "https://api.replicate.com/v1/predictions" | jq

# On CURL: -d is Data and -H is Header
```

After this example, we have five main things to use in our call:

    - Http Method: POST
    - Model Version: "ac72...7e4"
    - Input-prompt: "paradise..."
    - Authorizarion: TOKEN
    - CALL URL: "api.replicate..."

