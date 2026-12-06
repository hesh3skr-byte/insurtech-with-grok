# Insurtech with Grok

A first prototype of a Grok-powered insurance assistant that helps people understand policy wording, prepare a claim, and compare products. Answers point back to the text so the small print is easier to check.

**Live demo:** https://hesh3skr-byte.github.io/insurtech-with-grok/

## What works now

All core tools work offline with no API key and no external dependencies.

1. **Policy Q&A:** choose a fictional motor, health, or travel policy, or paste your own text. Ask in English or Arabic and get quoted clauses with source IDs. Unmatched questions receive an explicit no-match answer.
2. **Claim checklist:** select a sample policy and a relevant claim type. Tick off practical documents and read policy-specific limits, excesses, exclusions, approval rules, and deadlines with clause citations.
3. **Side-by-side comparison:** compare cover, limits, excess, exclusions, waiting periods, and fictional premiums. Differences are highlighted. Two motor products allow comparison within the same category; other category combinations carry a comparability note.
4. **Optional Grok answers:** add your own xAI API key for an additional explanation grounded in the retrieved clauses. The offline answer and quoted sources remain available if the API fails.

The interface and sample wording support English and Arabic, including right-to-left layout. Try “Is windscreen damage covered?” on Motor Essential, or select the Arabic example “ما هو مبلغ التحمل؟”.

## How it works

Plain HTML, CSS, and JavaScript; no backend, build step, or dependencies. Sample policies are defined as bilingual clauses. Pasted wording is split at line and sentence boundaries and assigned clause IDs. Retrieval normalizes English and Arabic text, matches keywords and a small bilingual synonym dictionary, and ranks clauses by overlap with extra weight for titles. A templated answer quotes the matches; it never adds a coverage conclusion. Simple retrieval can miss relevant conditions, so the complete wording is also available to read.

The optional browser request uses `POST https://api.x.ai/v1/chat/completions` with `grok-3`. It sends only the question, retrieved bilingual clauses, and grounding instructions. The model is asked to quote and cite the text and acknowledge missing information. Model output can still be wrong; check the cited wording. API/model, network, timeout, and browser CORS failures appear alongside the working offline result. There is no proxy.

The key is held in JavaScript memory for this tab only. The password input is cleared when committed, on blur, or when asking. It is never written to browser storage, cookies, URLs, logs, or files, and is sent only to `api.x.ai`. Remove it with **Remove key**; reloading also clears it. Pasted text stays in this tab in offline mode; with Grok enabled, only retrieved passages are sent with the question. Checklist progress is temporary and resets when its policy/type or language changes. Avoid pasting sensitive information into a public demo.

## Run locally

Open `index.html` directly, or serve the repository root:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. Once downloaded, the three tools need no internet connection. Optional Grok requests require connectivity, a valid xAI key, available credit/model access, and browser CORS support. Never commit a key to the repository.

For GitHub Pages, publish the repository root. `.nojekyll` keeps the static files served as-is.

## Milestones

- [x] Policy Q&A on fictional sample wordings
- [x] Claim document checklist for motor, health, and travel cover
- [x] Side-by-side policy comparison
- [x] Arabic and English support
- [ ] Pilot feedback from a small group of users

**Status:** first prototype (working demo).

## Disclaimer

This is a demonstration. It is not legal advice, not an insurance solicitation, and it does not decide claims. All sample policies, insurers, and premiums are fictional.
