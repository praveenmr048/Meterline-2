# Pricing - LLM Model Prices (per 1M Tokens)

| Model | Input Price | Output Price | Best For |
| --- | --- | --- | --- |
| GPT-4o | $5.00 | $15.00 | High quality, complex tasks |
| GPT-4o-mini | $0.15 | $0.60 | Cheap, fast, simple tasks |
| Claude Sonnet 4 | $3.00 | $15.00 | Coding, reasoning |
| Gemini 1.5 Flash | $0.35 | $1.05 | Cheap, Google ecosystem |

## How Meterline Saves Money

1. **Model Switch:** GPT-4o -> GPT-4o-mini = 97% cheaper
2. **Caching:** If 40% requests repeat, 40% cost saved
3. **Batch API:** Non-urgent requests = 50% off

## Example Calculation
- 100,000 requests x 2000 tokens = 200M tokens
- GPT-4o Cost = $1600/month
- GPT-4o-mini + Cache + Batch = $36.48/month
- Saving = $1563.52 (98%)

Source: OpenAI, Anthropic, Google official pricing pages (2026)
