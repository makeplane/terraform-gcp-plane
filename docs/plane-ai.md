# Plane AI

**Plane AI isn't available in this version of the module**, which refuses `enable_components.pi` at plan with a Plane
release tag. This page describes its settings.

Off by default. `enable_components = { pi = true }` turns it on, and the module then sets up everything it needs: a
chat model and semantic search, on the same GCS bucket (keyless, through Plane's Workload Identity: no new IAM) and the
`plane_pi` database the module already creates. Plane AI reads its models from its environment, which the module sets;
there is nothing to configure in the admin UI. It needs:

- **`opensearch.enabled`** (the default): at its first start, Plane AI creates the embedding model in the in-cluster
  OpenSearch (an ML connector to the provider), its pipelines and its indexes. With pi on, the module gives OpenSearch
  a 1.5 GB heap in a 3 GiB memory limit (chart 4.1.0+).
- **`plane_version`**: a Plane release with Plane AI on Cloud Storage. This version of the module accepts no release tag
  for it.
- **A chat key and a Cohere key.** Both are required: the module refuses Plane AI without them. Any vendor key, or a
  custom model with its endpoint, model and key, turns Plane AI's features on.

**Chat** (`pi.api_keys.chat_provider`), one of:

| `chat_provider` | Key (env var Plane AI reads) | What you get |
|---|---|---|
| `openai` (default) | `OPENAI_API_KEY` | OpenAI's built-in models, with web search |
| `anthropic` | `CLAUDE_API_KEY` | Anthropic's built-in models, with web search |
| `xai` | `XAI_API_KEY` | xAI's built-in models, with web search |
| `baseten` | `BASETEN_API_KEY` | Baseten's built-in models, no web search |
| `meta` | `META_API_KEY` | Meta's built-in models, with web search |
| `custom` | `CUSTOM_LLM_API_KEY` | Your own model on any OpenAI-compatible API (Plane AI's custom LLM): exactly one model, used for every chat and internal call, no web search |

A vendor key needs nothing else: Plane AI calls the vendor's official API, offers its built-in models in the model
picker, picks the default and uses the vendor's cheaper models for its internal calls. `custom` also needs
`pi.api_keys.chat_base_url` and `chat_model` (the model ID that API expects), and optionally `chat_model_name` (shown
in Plane AI, default `chat_model`) and `chat_max_tokens` (the model's context window, default 128000); the module
refuses these four with a vendor key.

> [!IMPORTANT]
> `custom` requires an **OpenAI-compatible API**: the OpenAI Chat Completions API at `chat_base_url` (for example
> `https://my-llm.example.com/v1`, serving `/chat/completions`), with a bearer key. For example Azure OpenAI, vLLM,
> Ollama, LiteLLM, OpenRouter, or Vertex AI's OpenAI-compatible endpoint. Other APIs, such as Anthropic's native API or
> Vertex AI's native Gemini API, don't work with `custom`: use the vendor value (`anthropic`), or put an
> OpenAI-compatible endpoint or gateway such as LiteLLM in front.
> With a newer OpenAI model that uses the Responses API as `chat_model`, Plane AI calls that API, so the endpoint
> must also serve `/responses`; to use OpenAI itself, prefer `chat_provider = "openai"`.

**Choosing a custom model:**

- The model must support tool calling and structured output (JSON schema) on the OpenAI Chat Completions API.
- Plane AI's quality depends on the model. A small model may miss answers about your workspace.
- `chat_max_tokens` is the model's context window, as shown to Plane AI. It isn't sent to the endpoint as a limit on
  answers.
- Plane AI has one chat provider at a time: no vendor key alongside a custom model. So no Plane AI call goes to a
  provider you didn't choose.

**Embeddings** on Cohere (`pi.api_keys.embedding_model`, default `cohere/embed-v4.0`; or another model below).

**Keys:** store them in Secret Manager, **in `project_id`**, and pass them as `projects/<project_id>/secrets/<name>`.
A plain-text secret holds just the key; a JSON secret can hold both, with `chat_key_json_field` and
`embedding_key_json_field` naming each field:

```bash
printf %s "$OPENAI_API_KEY" | gcloud secrets create plane-openai-key --project my-plane-project \
  --replication-policy=user-managed --locations=us-central1 --data-file=-
printf %s "$COHERE_API_KEY" | gcloud secrets create plane-cohere-key --project my-plane-project \
  --replication-policy=user-managed --locations=us-central1 --data-file=-
```

```hcl
enable_components = { pi = true }
pi = {
  api_keys = {
    chat_key_secret      = "projects/my-plane-project/secrets/plane-openai-key" # chat_provider = "openai" (default)
    embedding_key_secret = "projects/my-plane-project/secrets/plane-cohere-key"
  }
}
```

Your own model on an OpenAI-compatible API, with both keys in one JSON secret
(`{"llm_key":"<key>","cohere_key":"<key>"}`):

```hcl
pi = {
  api_keys = {
    chat_provider            = "custom"
    chat_base_url            = "https://my-llm.example.com/v1" # serves /chat/completions
    chat_model               = "gpt-oss-120b"
    chat_key_secret          = "projects/my-plane-project/secrets/plane-ai-keys"
    chat_key_json_field      = "llm_key"
    embedding_key_secret     = "projects/my-plane-project/secrets/plane-ai-keys"
    embedding_key_json_field = "cohere_key"
  }
}
```

The module lets External Secrets read the key secrets (and nothing else of yours) and copies each into the env var
Plane AI reads (the chat key as in the table above, the Cohere key as `COHERE_API_KEY`) in the `plane-ai-providers`
Secret, which the chart mounts on the Plane AI workloads; the keys never pass through Terraform or Helm values.

**Embedding model:** one of Plane AI's Cohere models, and its vector dimension:

| `pi.api_keys.embedding_model` | Dimension |
|---|---|
| `cohere/embed-v4.0` (default) | 1536 |
| `cohere/embed-english-v3.0` | 1024 |
| `cohere/embed-english-v2.0` | 4096 |

**Choose the embedding model before the first install**, even if you turn Plane AI on later. Plane's own search
indexes (work items, pages) are created at the first install with the model's dimension, whether Plane AI is on or not
(the module sets `OPENSEARCH_EMBEDDING_DIMENSION` from it). The model is registered in OpenSearch at Plane AI's first
start, and its dimension fixes Plane AI's indexes too. Changing the embedding model afterwards needs Plane's search
indexes and Plane AI's indexes recreated. The chat model changes with an apply.

**Egress:** the pi pods call the chat provider's API, and the OpenSearch pod calls the embedding provider's API, over
the internet through the module's Cloud NAT. If you restrict egress, allow HTTPS to the providers you use (for
example `api.openai.com`, `api.anthropic.com`, `api.x.ai`, `api.cohere.ai`, or your `chat_base_url` host).

**Rotating keys:** add a new version of the secret. It's picked up within an hour, and Reloader restarts the pi
workloads. That's all the chat key needs. To sync now:
`kubectl -n plane annotate externalsecret plane-ai-providers force-sync=$(date +%s) --overwrite`.

**The embedding (Cohere) key** is different. When Plane AI creates the embedding model in the in-cluster OpenSearch,
it copies the key's value into the OpenSearch connector. The connector holds the key itself, not a reference to the
secret, and Plane AI never updates an existing connector.

- **Moving the key** to another secret or JSON field, same value: change `embedding_key_secret` or
  `embedding_key_json_field` and apply. The sync is all it needs; the connector keeps working.
- **A new key value** (rotation): the connector keeps the old key until you re-point it. Once the new value is synced
  and the pi workloads have restarted, create a new connector with the new key, then restart pi-api and pi-worker.
  It's the same Cohere model, so stored vectors stay valid. Revoke the old key only after this.

```bash
kubectl -n plane exec deploy/plane-pi-api-wl -- python -m pier.cli opensearch model --force --yes
kubectl -n plane rollout restart deploy/plane-pi-api-wl deploy/plane-pi-worker-wl
```
