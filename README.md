# Insurtech with Grok

A build plan for a Grok-powered assistant that helps people understand
and use their insurance: what a policy covers, how to file a claim, and
which documents they need.

## The problem

Insurance policies are long and written for lawyers. Customers find out
what they are covered for only when they make a claim, and insurers lose
time answering the same questions and chasing missing documents.

## What it will do

1. **Explain a policy.** Upload a policy document and ask questions in
   plain English or Arabic. Answers quote the clause they come from.
2. **Check a claim before it is filed.** Describe what happened and get a
   checklist of the documents the insurer will ask for.
3. **Compare products.** Put two policies side by side on cover, limits,
   exclusions and price.
4. **Hand off cleanly.** Produce a short claim summary the customer can
   send to the insurer or an agent.

## How it will be built

- Grok API for reading documents and answering questions, with every
  answer tied back to the source text.
- A small web front end for uploading documents and chatting.
- Guardrails: the assistant explains and organises, it does not give
  legal advice or decide claims.

## Milestones

- [ ] Policy Q&A on sample public policy wordings
- [ ] Claim document checklist for motor and health cover
- [ ] Side-by-side policy comparison
- [ ] Arabic and English support
- [ ] Pilot feedback from a small group of users

## Status

Planning and early prototyping.































