# Desmond, the guide

Every page has an **Ask Desmond** button in the corner. Desmond answers questions about the portal in plain words: where a dataset is, how a tool works, how to cite something.

![Desmond](../assets/screenshots/desmond.png){ .gh-shot width="380" }

Desmond answers from the portal itself: its pages, its catalogue, the regions, districts and their capitals, and the indicators. So every answer links to a real page or file. Try:

- *Where can I download district boundaries?*
- *Tell me about Tamale*
- *How do I use Earth Engine here?*
- *What can I do in the Data Lab?*

## Questions that need thinking

For questions with figures, rankings, comparisons or trends, Desmond uses an AI model that works with the portal's own tools: it looks up the values, checks them, and then answers in plain words, with links and sources. While it works you see each lookup (*Looking up: Climate trend*), and the answer says which tools it used. Try:

- *Which districts in the Northern Region have the fewest working water points?*
- *How has daytime land surface temperature changed in Tamale since 2001?*
- *Do districts with more buildings have more polling stations?*

You choose how Desmond thinks under the **gear** in its header:

| Choice | Cost | What to know |
|---|---|---|
| **Free open model** (the default) | Free | An open model the portal runs for everyone, within a daily allowance that renews at midnight UTC |
| **My own AI key** | Free or paid, by provider | Google Gemini and Groq give free keys; OpenRouter, OpenAI (ChatGPT) and Anthropic (Claude) are paid. Your key stays in your browser and goes only to that provider |
| **A model on my computer** | Free | [Ollama](https://ollama.com) or LM Studio with a model that can use tools (qwen3, llama3.1, gpt-oss). Start Ollama with `OLLAMA_ORIGINS=https://www.ghanaopendata.com`. Private, works offline |
| **Built-in answers only** | Free | No AI: Desmond finds pages, datasets, places and figures himself |

If the free allowance is used up, or a model does not answer, Desmond says so and answers from the portal himself. Whatever the model, check important figures on the page Desmond links to.

The same tools are open to other assistants (Claude, ChatGPT and others) through the portal's [MCP server](../data/developers.md#connect-an-ai-assistant-mcp).

The conversation is kept only in your browser tab.
