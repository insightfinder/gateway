# Gateway
The LLM Gateway service for InsightFinder AI.

# Usage
Our Gateway service can be accessible via the OpenAI Python SDK.
We just need to do the following changes during OpenAI SDK initialization:
1. Set the base_url to the InsightFinder Gateway service URL.
2. Set the api_key to the following format: `api_key="<IF_USERNAME>|<IF_LICENSE_KEY>"`.
3. Set the model to "gateway".

```python
from openai import OpenAI

client = OpenAI(
    api_key="<IF_USERNAME>|<IF_LICENSE_KEY>",
    base_url="https://ai-stg.insightfinder.com"
)

completion = client.chat.completions.create(
    model="gateway",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Hello!"}
    ],
    stream=True
)

for chunk in completion:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end='', flush=True)
```

## Gitleaks setup

To help prevent secrets from being committed, developers can install Gitleaks locally and enable the repository hooks:

* Install Gitleaks. On macOS, Homebrew is a common option: `brew install gitleaks`. On Linux, users can install it using the package manager or download a release binary from the official project page at [https://github.com/gitleaks/gitleaks/releases](https://github.com/gitleaks/gitleaks/releases).
* If needed, install pre-commit. The official installation guide is available at [https://pre-commit.com/](https://pre-commit.com/). Common options include `pipx install pre-commit`, `brew install pre-commit`, or the package manager approach described there.
* Enable the hooks in this repository: `pre-commit install`
* To keep the hook definitions current, you can also run `pre-commit autoupdate` periodically.

This will run the Gitleaks checks automatically before each commit.
