# AI Policy

This policy applies to every contribution to every project in this organization: commits, pull requests, issues, comments, and reviews.
It builds on the [OpenJS Foundation Policy on Use of AI Coding Assistants](https://ai-coding-assistants-policy.openjsf.org/), and is stricter.

## You are responsible

You are responsible for everything you submit, no matter how much of it an AI tool produced.
- Review all of it, and submit only what you understand and can explain.
- It must comply with the project's license.

## Disclosure is required

If an AI tool helped produce any part of a contribution, you must say so.
- Every such commit must include an `Assisted-by` trailer naming the tool and model:
  ```
  Assisted-by: Tool Name (model name)
  ```
- Pull requests, issues, and comments must say so in their text.

Contributions with undisclosed AI use may be closed without review.

## Only humans are authors

An AI tool can never be an author or a co-author of anything.
- A commit's author must be the human who submits it.
- Never list an AI tool in a `Co-authored-by` trailer.
- An AI tool must never add a `Signed-off-by` trailer: only a human can make that certification.

Use `Assisted-by` instead.

## No unattended agents

A human must review and approve every submission before it is posted.
AI agents must not open pull requests or issues, or post comments or reviews, on their own.
