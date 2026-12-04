# AFREEN AI STUDIO — Multi-provider free LLM starter

Mobile-friendly Next.js starter with a server-side AI provider fallback chain.

## Provider order
1. Google Gemini (`gemini-2.5-flash`)
2. Groq (`openai/gpt-oss-120b`)
3. Cloudflare Workers AI (`@cf/meta/llama-3.1-8b-instruct`)
4. OpenRouter (`openrouter/free`)

Only providers with the required environment variables are attempted. On HTTP errors, rate limits, temporary capacity failures, or network timeouts, the router tries the next configured provider. It does not retry indefinitely.

## Important free-tier limits
- Gemini: selected models have a free tier; exact project/model limits are shown in AI Studio and can change. Google's free-tier terms say submitted content may be used to improve Google products.
- Groq: free plan has organization/model-specific request and token limits; check the account's Limits page.
- Cloudflare Workers AI: Workers Free includes 10,000 Neurons/day. Some models require paid billing; check current model eligibility.
- OpenRouter: free `:free` model variants generally have 20 requests/minute and 50 requests/day on a free account. Failed requests can count toward the daily cap. The `openrouter/free` router selects an available free model.

These quotas are independent only to the extent each provider defines them. Fallback does not combine quotas into a guaranteed capacity and cannot bypass a provider's terms or usage restrictions.

## Providers deliberately not included
- Mistral Free mode currently includes Vibe/Studio trial usage, not API inference; API requests require a plan or prepaid usage.
- Cerebras free access may be a time-limited trial requiring payment verification; not treated as a permanent free fallback.
- Hugging Face Inference API does not currently provide a dependable recurring free inference allowance for this use case.

## Setup
1. Install Node.js 20.9+.
2. Run `npm install`.
3. Copy `.env.example` to `.env.local`.
4. Add one or more provider credentials.
5. Run `npm run dev`.

## Vercel deployment
Import this repository into Vercel. Add provider environment variables under Project Settings → Environment Variables, then redeploy. Do not commit `.env.local` or expose secrets in browser code.

## Current scope
This starter generates text prompts and storyboards only. It does not create images, audio, or MP4 video. Those require separate generation services, storage, and compute capacity. No unlimited/free video rendering is promised.
