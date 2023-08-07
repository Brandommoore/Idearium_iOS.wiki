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






## API Return Codes and Data

The replicate API return two types of JSONs and StatusCodes. There are:

### getPrediction()
```bash
Status: 201 Created
```
```json
{
	"id": "7dgovbbbny7xmamt44ljhjqvzu",
	"version": "ac732df83cea7fff18b8472768c88ad041fa750ff7682a21affe81863cbe77e4",
	"input": {
		"prompt": "iridiscent butterfly with a lot of rainbow eyes"
	},
	"logs": "",
	"error": null,
	"status": "starting",
	"created_at": "2023-08-07T07:08:54.646162995Z",
	"urls": {
		"cancel": "https://api.replicate.com/v1/predictions/7dgovbbbny7xmamt44ljhjqvzu/cancel",
		"get": "https://api.replicate.com/v1/predictions/7dgovbbbny7xmamt44ljhjqvzu"
	}
}
```

### refetchPrediction()
```bash
Status: 200 OK
```
```json
{
	"id": "7dgovbbbny7xmamt44ljhjqvzu",
	"version": "ac732df83cea7fff18b8472768c88ad041fa750ff7682a21affe81863cbe77e4",
	"input": {
		"prompt": "iridiscent butterfly with a lot of rainbow eyes"
	},
	"logs": "Using seed: 11614\n  0%|          | 0/50 [00:00<?, ?it/s]\n  4%|▍         | 2/50 [00:00<00:02, 19.32it/s]\n 10%|█         | 5/50 [00:00<00:02, 21.50it/s]\n 16%|█▌        | 8/50 [00:00<00:01, 22.17it/s]\n 22%|██▏       | 11/50 [00:00<00:01, 22.44it/s]\n 28%|██▊       | 14/50 [00:00<00:01, 22.59it/s]\n 34%|███▍      | 17/50 [00:00<00:01, 22.70it/s]\n 40%|████      | 20/50 [00:00<00:01, 22.77it/s]\n 46%|████▌     | 23/50 [00:01<00:01, 22.80it/s]\n 52%|█████▏    | 26/50 [00:01<00:01, 21.97it/s]\n 58%|█████▊    | 29/50 [00:01<00:00, 22.20it/s]\n 64%|██████▍   | 32/50 [00:01<00:00, 22.36it/s]\n 70%|███████   | 35/50 [00:01<00:00, 22.54it/s]\n 76%|███████▌  | 38/50 [00:01<00:00, 22.63it/s]\n 82%|████████▏ | 41/50 [00:01<00:00, 22.69it/s]\n 88%|████████▊ | 44/50 [00:01<00:00, 22.74it/s]\n 94%|█████████▍| 47/50 [00:02<00:00, 22.26it/s]\n100%|██████████| 50/50 [00:02<00:00, 22.40it/s]\n100%|██████████| 50/50 [00:02<00:00, 22.40it/s]\n",
	"output": [
		"https://pbxt.replicate.delivery/aMiaLWSKxGLYAxcXjgwqSguUVAxgm2yfyzCeWFcmfHZYUJviA/out-0.png"
	],
	"error": null,
	"status": "succeeded",
	"created_at": "2023-08-07T07:08:54.646162Z",
	"started_at": "2023-08-07T07:08:58.265568Z",
	"completed_at": "2023-08-07T07:09:01.637841Z",
	"metrics": {
		"predict_time": 3.372273
	},
	"urls": {
		"cancel": "https://api.replicate.com/v1/predictions/7dgovbbbny7xmamt44ljhjqvzu/cancel",
		"get": "https://api.replicate.com/v1/predictions/7dgovbbbny7xmamt44ljhjqvzu"
	}
}
```





## Prediction Model

We need to transform all the data of the prediction into a model with only our needs.

```mermaid

---
title: Prediction Model
---

classDiagram

    note for RefecthPrediction "Data model that return refetchPrediction() call"
    note for GetPrediction "Data model that return getPrediction() call"
    note for Prediction "Final Prediction Data Model"

    GetPrediction --> Prediction
    RefecthPrediction --> Prediction

    class GetPrediction {
        id: String
        version: String
        input-prompt: String
        logs: String
        error: String
        status: String
        createdAt: String
        urls: Urls
    }

    class RefecthPrediction {
    id, version: String
    input: Input
    logs: String
    output: [String]
    error: JSONNull?
    status: String
    createdAt, startedAt, completedAt: String
    metrics: Metrics
    urls: Urls
    }

    class Prediction {
        id: String?
	    inputPrompt: String?
	    output: String?
	    status: String?
    }

```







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

So finally, for our URLSession we need:

```mermaid
---
title: Conforming the URLSession
---

classDiagram

    Method --> URLSession
    Headers --> URLSession
    Body --> URLSession
    Server --> URLSession

    class Method {
        httpMethod = "POST"
    }

    class Headers {
        forHTTPHeaderField: "Authorization" -> "Token r8_"
        forHTTPHeaderField: "Content-Type" -> "application/json"
    }

    class Body {
        BodyData -> "Version, Prompt"
    }

    class Server {
        URL -> "api.replicate..."
    }

    class URLSession {

    }
```





## API Implementation

After everything mentioned above, we need to implement the calls to obtain a final prediction. As the call is to a broadcast model, the generation time can vary, but is usually around 3-4 seconds. For this reason, and to optimize calls to the API, we make a wait of 3 seconds in the refetchPrediction call. With a maximum of 9 seconds for the generation of the final prediction

```mermaid
---
title: State Diagram Replicate API Implementation
---

flowchart LR

GP --> SS
SS --> STATUS
STATUS -- Yes --> SC --> FP
STATUS -- NO --> WAIT 
WAIT --> RP --> STATUS

GP["getPrediction()"]
RP["refetchPrediction()"]
STATUS{Status is succeed?}
WAIT[/Wait 3 seconds/]
SS[Status: starting]
SC[Status: succeed]
FP[Final Prediction]

style FP stroke:#0f0
style STATUS stroke:#00f
style WAIT stroke:#f66,stroke-dasharray: 5 5
```
