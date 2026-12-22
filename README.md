<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/district-dark.webp">
  <img width="100%" src="./assets/district-light.webp" alt="Banya Labs’ illustrated Southern African Innovation District skyline">
</picture>

# Seward Mupereri

**Computer engineer and founder of [Banya Labs](https://banyalabs.com/)**

I started Banya Labs to build software and AI models for people across Africa, starting here in Southern Africa. I work on problems I recognise close to home. Can a meeting app follow us when we switch languages? Can a restaurant keep serving lunch when the internet drops?

Those questions shape everything from the speech data I collect to the hardware I design for.

## Sangano · Speech AI for Southern Africa

A meeting can start in English, switch to Shona for a debate and return to English for the decision. If the transcript misses the debate, the notes can tell you what changed and lose the reason why.

My goal with [Sangano](https://sangano.banyalabs.com/) is to build speech models that understand our languages, accents and the way we move between them. Private meeting notes are the first place I’m putting that research to work. Recordings stay on the user’s device for transcription and summarisation.

My current speech research focuses on Shona, Zimbabwean Northern Ndebele and Southern African English. I’m studying how to identify the language being spoken as it changes. I look at precision and recall for each language separately because a good overall score can hide how often the system misses one language.

## Systems I’m building at Banya Labs

### Ndiro · A restaurant till on the devices you already own

Buying a dedicated till and kitchen display can be a big expense for a small restaurant. I’m designing Ndiro around the phones, tablets and computers a team already has.

When a cashier takes an order, the customer gets a ticket number and the kitchen gets the order. When the food is ready, a bell sounds and a voice calls the number. The cashier can repeat the call if the customer misses it.

The owner can review sales from those same orders. Today, the counter and kitchen need an internet connection. My next goal is to keep both stations talking over the local network during an outage, then sync sales when the connection returns.

### Muyeni · Visitor access

In [Muyeni](https://muyeni.banyalabs.com/), a resident can share a QR pass before a visit. I also designed for the visitor who arrives without one. A guard can record the arrival directly, and the estate team can review the visit later. Both paths need to leave a clear record of who came in and where they were going.

## How I build

**What happens if the till sends the same order twice?** The server might have saved it just before the connection dropped. In Ndiro, I give each order request a key. If the till retries with that key, the server returns the original order. The kitchen gets one ticket.

<details>
<summary>Under the hood · TypeScript, Prisma and PostgreSQL</summary>

I lock the restaurant’s row inside a PostgreSQL transaction before checking the request key. If two requests arrive together, the second waits for the first to finish. That keeps ticket allocation in sequence without making another restaurant wait on the same lock.
</details>
My go-to stack is **TypeScript, React and Next.js** for applications, **Python and SQL** for data work, and **Docker and Linux** for deployment. I especially enjoy the point where data engineering meets systems design, whether I’m measuring which languages a model misses or deciding what a till should remember after a connection drops.

## Public code

- [**School Foundry**](https://github.com/Jiggabyte-Technology-Limited/school-foundry) · Offline-first desktop software for schools. Staff can mark attendance, update pupil records and track fees without internet access.
- [**Supply chain data pipeline**](https://github.com/sewardrichard/agentic-knowledge-engineering-data-pipeline) · Preparing supply chain information for retrieval by AI assistants.
- [**MFZ chatbot**](https://github.com/sewardrichard/mfz-ai-chatbot) · Connecting customer enquiries to automated lead distribution.

## Get in touch

Which language does your software struggle to understand? What stops working when your internet goes down? If you’re working on either problem in Africa, I’d love to compare notes.

[Email me](mailto:sewardrichardmupereri@gmail.com) · [LinkedIn](https://www.linkedin.com/in/seward-mupereri/) · [Banya Labs](https://banyalabs.com/)
