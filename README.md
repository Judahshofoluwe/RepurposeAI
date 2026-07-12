# RepurposeAI

An n8n workflow that turns any raw text — a project writeup, blog post, or reflection — into three ready-to-post formats: a LinkedIn post, a carousel outline, and a tweet thread. Paste content into a simple web form and get a Google Doc back with all three formats, written in a consistent, specific voice instead of generic AI output.

## Why I built this

Shipping a project is the fun part. Writing about it afterward — turning one writeup into a LinkedIn post, a carousel, and a tweet thread — usually got pushed to "later" and never happened. RepurposeAI collapses that into one step.

## How it works

1. **Form input** — an n8n Form Trigger provides a shareable web form where you paste source text
2. **AI processing** — GPT-4.1 Mini (via n8n's Basic LLM Chain) repurposes the text using a system prompt tuned to match a specific voice, reverse-engineered from a real past LinkedIn post
3. **Structured output** — a Structured Output Parser forces the response into three clean fields (linkedin_post, carousel_outline, tweet_thread) instead of one unstructured blob
4. **Delivery** — a new Google Doc is created and populated with all three formats, clearly labeled
5. **Confirmation** — the person submitting the form gets a direct link to the finished doc, right on the same page

## Stack

- n8n (workflow orchestration)
- GPT-4.1 Mini (content generation)
- Google Docs API (output delivery)
- n8n Structured Output Parser (JSON schema enforcement)

## A bug worth documenting

Early versions of the system prompt would sometimes fabricate a "built project" even when the input was just a personal reflection with no built artifact — once claiming I'd "built a job app tracker" when the input just described using a spreadsheet. Fixed by explicitly instructing the prompt to only describe something as "built" if the input said so, and to adapt the opening hook for reflections instead of forcing a launch-style headline every time. This is documented in `prompts/system-prompt.md`.

## Try it yourself

1. Import `workflow/RepurposeAI.json` into your n8n instance
2. Connect your OpenAI and Google Docs credentials
3. Publish the workflow to get your form's production URL
4. Paste in any writeup and get your repurposed content back in seconds

## Links

- 🔗 [Portfolio](https://judahshofoluwe.lovable.app)
- 🔗 [LinkedIn](https://linkedin.com/in/judah-shofoluwe-540237270)

---

Part of a growing portfolio of AI automation projects. See also: [SPIN AI]((https://github.com/Judahshofoluwe/spin-ai-telegram-bot)) and [FreshSpin AI]([link](https://github.com/Judahshofoluwe/freshspin-ai-laundry-bot)).
