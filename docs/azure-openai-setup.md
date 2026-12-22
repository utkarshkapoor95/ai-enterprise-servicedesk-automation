# Azure OpenAI (Azure-ready, switched off)

## Result of the attempt (21 Dec 2026)

- Azure for Students was approved (US$100 credit, no card).
- A Foundry project `ai-servicedesk` was created in Japan East. Many regions are blocked for student accounts by a policy that only allows a short list (Japan East, Korea Central and some India regions).
- Deploying a chat model failed with "Insufficient quota". The quota page showed 0 tokens per minute for every chat model on the student subscription.
- The "Request quota" button is disabled with the message "Free Tier subscriptions are not eligible to make quota requests."

So Azure OpenAI cannot run on this account. The workflow runs on Groq, and the Azure path is built and switched off.

Background reading:
- https://learn.microsoft.com/en-us/answers/questions/6101140/azure-for-students-all-gpt-model-deployments-block
- https://learn.microsoft.com/en-us/answers/questions/5949792/azure-for-students-unable-to-deploy-any-azure-open
- https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits

## How the switch works

The AI call is built once in the OpenAI chat-completions format (Build AI Prompt). The `LLM Provider` switch sends it to Groq or to Azure OpenAI depending on `llm_provider` in `Config`. Azure takes the same format; the model name lives in the deployment URL instead of the request.

## To turn Azure on (with a paid or company subscription)

1. In the Foundry project, deploy a small chat model (for example a current GPT mini model, Global Standard).
2. In n8n, add a Header Auth credential named `api-key` with the Azure key.
3. In `Config`: `llm_provider` = `azure`, `azure_endpoint` = `https://NAME.openai.azure.com/openai/deployments/DEPLOYMENT/chat/completions?api-version=...` (use the version the portal shows).
4. Switch on `AI Triage (Azure OpenAI)`, pick the credential, save, and run the same tests.

Cost on a paid account comes from Azure's per-token prices; each help desk message uses roughly 1,000 tokens. Check the Azure pricing page before turning it on, because it showed no figures on 21 Dec 2026.

## Why Groq runs the live demo

The AI step is provider-neutral. It runs on Groq today and has an Azure OpenAI path ready behind one setting. The student Azure account tried on 21 Dec 2026 has zero quota for chat models, so Groq stays live until a paid Azure subscription is used.
