# AI Digital Twin Template

An AI Digital Twin is an AI version of your expertise that prospects and clients can chat with when you are not available. This repository is a free, plain-text template for planning one before you pick any tool: what it knows, how it works, what it must refuse, how it sounds, and who it should book.

It is written for coaches, consultants, trainers and advisors. It is maintained by [AcadeXa](https://www.acadexa.ai/?utm_source=github&utm_medium=readme&utm_campaign=digital-twin&utm_content=readme-intro), where experts build and run their own Digital Twin, but the template works with any platform.

## Why plan a twin on paper first?

Most twins that go wrong fail on missing material and missing boundaries, long before the model matters. A twin with no written limits will fill gaps with plausible answers in your voice. Writing the plan first makes those gaps visible.

## The four pillars

| Pillar | What you write down | Example |
| --- | --- | --- |
| Knowledge | The only sources the twin may answer from | Offers page, FAQ, talk transcripts, case notes |
| Methods | The frameworks and steps you actually use | "Discovery, diagnosis, 90-day plan" |
| Boundaries | Topics it must not touch and when it hands over | No pricing exceptions, no legal advice |
| Tone | How you sound, shown with real replies | Three or four real emails you were proud of |

## How do you use the template?

1. Copy [`twin-plan.yaml`](#twin-planyaml) below into your own file.
2. Fill in every section in your own words. Leave nothing to "the AI will figure it out".
3. Collect twenty real questions past clients asked you.
4. Load the plan into the tool you choose, then test it with those twenty questions.
5. Read every answer, fix the material where it slips, and repeat until the corrections stop.

## twin-plan.yaml

```yaml
expert:
  name: ""
  role: ""            # e.g. leadership coach, fractional CMO
  audience: ""        # who you serve, by situation

knowledge:            # the ONLY sources the twin may answer from
  - offers.md
  - faq.md
  - talks/
  - case-notes/

methods:
  - name: ""
    steps: []

boundaries:
  never_discuss: []   # e.g. legal, medical or financial advice
  never_promise: []   # e.g. results, timelines, discounts
  hand_off_when:
    - "the question needs my judgment on a new situation"
    - "the answer is not in my knowledge sources"

tone:
  describe: ""        # two or three lines, in your words
  example_replies: [] # paste real replies you wrote

fit_rules:            # who should be offered a call
  good_fit: []
  not_a_fit: []

booking:
  link: ""            # your own calendar link, e.g. Calendly
  on_fit: offer_booking_link
  on_unclear: hand_off_to_expert
  on_no_grounding: decline_and_hand_off

disclosure: "You are chatting with an AI version of <name>, trained on their own material."
```

## What should a twin never do?

- Promise outcomes, prices or timelines you never stated.
- Hide from people that they are talking to an AI.
- Book someone who failed a fit rule because they pushed.
- Answer a question its knowledge sources do not cover.

## Further reading

- [How to create an AI twin of yourself, in six steps](https://acadexa.substack.com/p/how-to-create-an-ai-twin-of-yourself)
- [AI lead qualification for consultants](https://dev.to/acadexa/ai-lead-qualification-for-consultants-how-a-grounded-ai-twin-decides-who-books-41d0)
- [What is an AI Digital Twin for business?](https://medium.com/@netseeds.social/what-is-an-ai-digital-twin-for-business-a-guide-for-coaches-and-consultants-7d1564723380)
- [AcadeXa hub on AI Digital Twins](https://sites.google.com/view/acadexa-ai)

## About AcadeXa

AcadeXa builds you a Digital Twin that answers, qualifies and books clients for you, and gives you four AI agents that turn your expertise into courses, books and a business plan. On AcadeXa, experts build their twin on the same four pillars as this template, and each expert reviews their own twin's conversations. There is a Free plan; see [acadexa.ai](https://www.acadexa.ai/?utm_source=github&utm_medium=readme&utm_campaign=digital-twin&utm_content=readme-about) for current plans.

AcadeXa is not for sellers of physical products, or for anyone looking for income without putting in their own knowledge and work.

AcadeXa was founded by [Deborah Realini](https://www.linkedin.com/in/deborahrealini) and is incubated by NetSeeds AI Tech Lab in Milan, Italy.

*AcadeXa (acadexa.ai) is not acadexa.com (a student study app) or acadexai.com (a school ERP).*
