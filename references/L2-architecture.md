# L2 Architecture

<!-- The whiteboard view. A senior engineer reads this before a first change.
     Under every heading, write one first sentence of at most 100 characters that says what the section covers.
     If a section needs a list, a table or a diagram, put a plain sentence before it.
     A section that passes about 100 lines moves to its own file in L2-architecture/ (nothing left behind).
     The moved file has no "#" title and starts at its "## <Section>" heading, with its sections still "###": cut and paste,
     no level changes. -->

## Tech stack

{One sentence naming the main technologies.}

{Then one line per item, each with a short reason.}

## Project structure

{One sentence on how the repository is laid out.}

```
{project}/
  {dir}/    {purpose}
  {dir}/    {purpose}
```

## Subsystems

{One sentence naming the three to seven major parts.}

{For each: what it does, where the code lives, the entry points. Start with a diagram if it helps.}

## Data flow

{One sentence on how data moves from its source to the user.}

{A short text diagram or numbered list. A diagram is nearly always worth it here; sketch it first, then write around it.}

### Scenario

{Optional. One sentence naming the one request or event you trace.}

{A single short trace of it through the parts above, ten lines at most. Delete this subsection if it adds nothing.}

## Data model

{One sentence naming the few entities someone needs on day one.}

{How they relate. Not a full schema. Start with a diagram if it helps.}

## Glossary

{One sentence on the domain words this project defines once, for team, docs and code.}

<!-- Cross-cutting, but its home is L2. Think Domain Driven Design -> ubiquitous language. Covers the business domain, and only that; no general programming terms. One sentence per definition. Notes stay empty unless a disambiguation matters. Alphabetical. Delete this section if the project keeps no glossary. -->

<!-- The two rows below are examples. Delete them and add the project's own terms. -->

| Term | Definition | Notes |
|---|---|---|
| Account (example) | The paying entity that owns subscriptions and invoices. | Not the sign-in identity: that is `User`. Always name the context. |
| Booking (example) | A confirmed reservation of one time slot with one host. | |

## Key decisions

{One sentence on the big decisions.}

{One line per decision, linking to its ADR. Leave this section out if the team keeps no ADRs.}
