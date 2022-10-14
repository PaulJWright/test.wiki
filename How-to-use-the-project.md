Welcome to the `test` wiki!

### Installing the project requirements

```
conda create -n phase1 python==3.8
conda activate phase1
pip install -r requirements.txt
```

### API Keys

To access various APIs, Twitter API keys are required as environment variables, e.g.:

```
export 'CONSUMER_KEY'='<your_consumer_key>'
export 'CONSUMER_SECRET'='<your_consumer_secret>'
export 'BEARER_TOKEN'='<your_bearer_token>'
export 'ACCESS_TOKEN'='<your_access_token>'
export 'ACCESS_SECRET'='<your_access_secret>'
```
along with the RapidAPI key, for `botometer`

```
export 'RAPIDAPI_KEY'='<your_rapidAPI_key>'
```

and credentials to access google cloud
```
export 'GOOGLE_APPLICATION_CREDENTIALS'='<path_to_google_application_json>'
```

### Interacting with the project

```
pip install test-project
```