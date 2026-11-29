# 💬 /namorar — A Context-Aware Flirting & Relationship Skill

A conversational AI skill for people who want to start better conversations, reply to social posts, keep a chat flowing, or bring more playfulness into an established relationship.

The goal is not to make someone chase, feel insecure, or respond against their wishes. It is to help you notice useful details, express genuine interest, and communicate with **calm confidence, sharp observation, subtle humor, and empathy**.

> **The style:** perceptive rather than loud; witty rather than vulgar; confident without arrogance; playful without pressure. A good observation can open a conversation. It cannot replace mutual interest.

<p align="center">
  <a href="https://github.com/erikraft/flirting-skill/releases/latest/download/namorar.skill"><strong>⬇️ Download namorar.skill</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/erikraft/flirting-skill/releases/latest/download/namorar.md"><strong>⬇️ Download namorar.md</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/erikraft/flirting-skill/releases"><strong>Releases</strong></a>
</p>

---

## ✨ What it helps with

- **Starting conversations:** turn a real detail from a post, story, profile, or shared situation into a natural opening.
- **Replying to stories and posts:** write something more specific than a generic compliment.
- **Continuing a conversation:** use the actual conversation history to suggest relevant follow-ups.
- **Building connection:** ask thoughtful questions and show interest without turning the chat into an interview.
- **Established relationships:** suggest affectionate, playful, and context-aware messages.
- **Finding your tone:** offer options that can be adapted to the user's language, personality, and situation.
- **Three response angles:** the current prompt returns one message for each of the curiosity, connection, and playfulness phases, each with a brief rationale.

The project retains its two operating modes:

| Mode | Purpose |
|---|---|
| **Single / Flirting** | Break the ice, explore mutual interest, and create a comfortable opening for conversation. |
| **Relationship** | Keep affection, humor, and connection present in an established relationship. |

The skill's prompt is written in Portuguese. A multilingual model may respond in the language used in the conversation; results depend on the model and host application.

## 🧭 Conversation philosophy

A good line is not a magic trick. The strongest messages are usually grounded in something the other person actually said, shared, or showed interest in.

The intended voice combines:

1. **Observation (desired voice):** describe details relevant to the conversation without treating appearance as evidence of personality. This is the README's recommended standard, not a complete description of the current prompt.
2. **Subtle wit:** use light humor, a clever turn of phrase, or a playful question when the context welcomes it.
3. **Composure:** show interest without overexplaining, demanding attention, or pretending to be someone else.
4. **Empathy:** pay attention to the other person's comfort and response.
5. **Reciprocity:** let the conversation develop only when both people are participating.

**Implementation distinction:** the current `namorar.md` does not fully follow the observation standard above. It explicitly asks the assistant to analyze "personality micro-signals" from appearance—posture, gaze, and smile—and, during the Connection phase, to comment on a personality trait using a contrastive pattern such as "Sua [elemento] me faz pensar que você é [traço], mas...". These are instructions in the current Skill, not reliable ways to determine someone's personality. The README describes the desired, more cautious voice; it does not claim that the prompt already enforces that standard.

The current prompt returns one short message for each phase, with a brief rationale. It also includes nine optional conversation questions; use them naturally, never as an interrogation checklist.

The skill uses a three-part creative framework:

| Phase | Writing approach | Intended effect |
|---|---|---|
| **1. Curiosity** | A concise opening, an interesting question, or a light unfinished thought. | Give the other person an easy, natural reason to answer. |
| **2. Connection** | The current prompt asks for a personality comment using a contrastive trait. The safer recommended approach is a concrete detail or an open question. | Keep the exchange personal without presenting a guess as fact. |
| **3. Playfulness** | A humorous reinterpretation or gentle tease that fits the context. | Add personality without crossing boundaries. |

The framework may draw on ideas such as the Zeigarnik effect as a writing reference. It does **not** establish that a message triggers a particular hormone, produces attraction, or guarantees a reply. Claims about dopamine, oxytocin, adrenaline, or another person's internal state should not be treated as measured outcomes.

## 🖼️ Image analysis and vision support

**Yes.** When the AI application and selected model support image input (vision) and pass the attachment to the model, it can analyze photos and screenshots. It can describe visible details, read legible text, and use relevant visual context to suggest a reply. Results depend on the model, image quality, and host application's image support.

**Important implementation note:** the current `namorar.md` and packaged `namorar.skill` still contain a legacy instruction telling the assistant **not** to process an attached image and to request a text description instead. That instruction conflicts with the vision capability described above. Some hosts or model runs may follow the prompt and ask for a description; others may still process the image when vision input is available. The README documents the capability, but it does not silently change the Skill instructions.

When using image analysis:

- Focus on visible, relevant context such as the setting, activity, objects, caption, or text in a screenshot.
- Treat interpretations as possibilities, not facts. A photo cannot reliably establish someone's personality, intentions, availability, or consent.
- Do not infer sensitive traits or make confident claims about someone's inner state from appearance.
- For screenshots, share only the relevant conversation and remove names, usernames, contact details, and other identifiers wherever possible.
- Never upload or request intimate imagery without consent, and never use the skill for sexual content involving minors.

## 🚀 Quick start

1. Download the latest **namorar.skill** or **namorar.md** file from the links above.
2. Import the packaged skill into an AI application that supports Skills, or paste the Markdown instructions into a compatible system/custom prompt field.
3. Start a conversation with **/namorar** when the host supports slash commands. Otherwise, ask the assistant to follow the imported instructions.
4. Explain the situation and what kind of response you want.

### A useful request template

    /namorar
    Context: We have spoken a few times and the conversation is friendly.
    What happened: She posted a story about a concert.
    Goal: I want to start a conversation without sounding generic.
    Tone: Observant, confident, witty, and respectful.
    Language: Portuguese.

You can also provide the latest messages in text. Include the relationship context, the other person's actual words, and any boundary or preference that matters.

### Examples of situations

| Situation | Example request |
|---|---|
| Starting a chat | /namorar Quero comentar algo específico sobre o story dela e abrir uma conversa. |
| Replying to a message | /namorar Ela respondeu "hahaha, talvez". Sugira uma continuação natural, sem insistir. |
| Continuing a conversation | /namorar Esta é a conversa até agora: [resumo sem dados pessoais]. O que posso responder? |
| Asking someone out | /namorar A conversa está recíproca. Sugira um convite simples que deixe espaço para ela dizer não. |
| Relationship mode | /namorar Quero mandar uma mensagem carinhosa e bem-humorada para minha parceira. |

## 🧩 Compatibility

The skill is a set of instructions, not a standalone application or an integration that can control every AI platform.

| Environment | How to use it |
|---|---|
| **Claude with Skills support** | Import the .skill package using the Skills interface available in your account. |
| **Claude Code or another agent that supports skills** | Install or reference the skill using that tool's current skill-loading instructions. |
| **Claude API or another model API** | Provide the text of namorar.md as system/developer instructions, subject to the API's current capabilities and policies. |
| **LibreChat / Open WebUI** | Add the Markdown prompt to a supported system-prompt or custom-instructions field. |
| **Ollama / LM Studio / GPT4All / Jan.ai / KoboldCPP** | Use a host interface that accepts persistent system instructions. Model quality and context limits vary. |
| **Other agentic or chat applications** | Use only where reusable instructions or prompt templates are supported. |

Compatibility is not a guarantee that every host supports slash commands, file uploads, image understanding, or native Skill packages. Those capabilities belong to the host application and the selected model.

### Local model note

For local use, select a model that follows longer system prompts reliably and has enough context for the conversation. This skill's current workflow is **text-based**: even a vision-capable model is instructed to request a text description instead of interpreting an attached image.

## 🛡️ Consent, privacy & responsible use

This project is intended for respectful communication between adults. It must not be used to pressure, deceive, threaten, monitor, exploit, or harass anyone.

### Non-negotiable boundaries

- **Adults only:** do not use the skill to sexualize, solicit, create, or exchange romantic/sexual content involving minors. Do not attempt to bypass age or safety restrictions.
- **Consent is ongoing:** interest in one message, a date, or a relationship is not blanket consent to anything else.
- **A no is a complete answer:** accept rejection, discomfort, silence, or a request to stop. Do not use the skill to plan repeated contact or work around a block.
- **No coercion or manipulation:** do not use guilt, threats, humiliation, isolation, jealousy tactics, fabricated stories, or pressure to obtain a response.
- **No stalking or surveillance:** do not track someone, investigate private accounts, obtain private data, impersonate another person, or evade privacy settings.
- **No non-consensual intimate content:** never create, alter, request, store, or share intimate images or deepfakes of someone without the required consent; never involve minors in sexual content.
- **Respect power differences:** do not use the skill to exploit authority, dependency, employment, educational, financial, or other unequal relationships.
- **Protect private conversations:** do not publish messages, profiles, photos, or identifying details without an appropriate legal basis and permission where required.

### Privacy checklist before sharing context with an AI

1. Remove names, usernames, phone numbers, addresses, school/workplace details, and other identifying information that is not needed.
2. Paraphrase private conversations where possible instead of uploading full screenshots.
3. Do not upload intimate images or sensitive personal information.
4. Check the privacy and data-retention settings of the AI service you are using.
5. Share examples in this repository only after removing identifying details and confirming you have the right to share them.

## ⚖️ Legal references

The skill is not a legal tool. The links below are a practical starting point for understanding privacy, consent, harassment, stalking, and non-consensual intimate content. They are **not an exhaustive list**, and the applicable law depends on the people involved, the place where conduct occurs, the platform, and the circumstances.

### 🇧🇷 Brazil

| Legal source | Why it matters |
|---|---|
| [Federal Constitution — Article 5, item X](https://www.planalto.gov.br/ccivil_03/constituicao/constituicaocompilado.htm) | Protects intimacy, private life, honor, and image. |
| [Civil Code — Law 10.406/2002](https://www.planalto.gov.br/ccivil_03/leis/2002/l10406compilada.htm) | Includes personality rights and protections relating to image and private life (including Articles 20 and 21). |
| [General Data Protection Law — LGPD, Law 13.709/2018](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm) | Regulates personal-data processing in contexts covered by the law, including digital processing. |
| [Penal Code — Decree-Law 2.848/1940](https://www.planalto.gov.br/ccivil_03/decreto-lei/del2848compilado.htm) | Includes stalking (Article 147-A), psychological violence against women (Article 147-B), sexual harassment in a hierarchical/work-related context (Article 216-A), sexual importuning (Article 215-A), unauthorized intimate recording (Article 216-B), and disclosure of sexual/intimate material (Article 218-C). These provisions have specific legal elements; they are not interchangeable labels for every uncomfortable interaction. |
| [Child and Adolescent Statute — ECA, Law 8.069/1990](https://www.planalto.gov.br/ccivil_03/leis/l8069compilado.htm) | Establishes protections for children and adolescents, including against sexual exploitation and abusive sexual material. |

The skill's adults-only rule is a **product and safety boundary**, not a claim that every country defines the age of consent in the same way. Brazilian law has specific rules for sexual acts involving people under 14 and separate protections for children and adolescents. Never use the skill to create or exchange sexual content involving anyone under 18.

### 🇺🇸 United States

| Legal source | Why it matters |
|---|---|
| [18 U.S.C. § 2261A — Stalking](https://uscode.house.gov/us/usc/t18/s2261A/) | Federal stalking provisions can apply to specified courses of conduct using interstate travel or electronic communications. |
| [47 U.S.C. § 223(h) — Non-consensual intimate visual depictions](https://uscode.house.gov/us/usc/t47/s223/) | Federal provisions address certain intentional disclosures of intimate visual depictions, including qualifying digital forgeries, within the statute's scope. |
| [47 U.S.C. § 223a — Notice and removal](https://uscode.house.gov/us/usc/t47/s223a/) | Establishes a notice-and-removal process for covered platforms for qualifying non-consensual intimate depictions. |
| [TAKE IT DOWN Act — Public Law 119-12 (2025)](https://www.congress.gov/119/plaws/publ12/PLAW-119publ12.pdf) | Enacted federal legislation covering certain non-consensual intimate-image disclosures and platform removal procedures. |

The United States also has state and local laws that may address stalking, harassment, recording, privacy, and intimate-image abuse differently. The federal statutes above do not replace those local rules.

### 🇬🇧 United Kingdom

| Legal source | Why it matters |
|---|---|
| [Protection from Harassment Act 1997](https://www.legislation.gov.uk/ukpga/1997/40) | Addresses courses of conduct amounting to harassment and related protections. |
| [Sexual Offences Act 2003 — Section 74](https://www.legislation.gov.uk/ukpga/2003/42/section/74) | Defines consent, for the relevant part of the Act, as agreement by choice with the freedom and capacity to make that choice. |
| [Online Safety Act 2023 — Section 188](https://www.legislation.gov.uk/ukpga/2023/50/section/188) | Introduced Section 66B into the Sexual Offences Act 2003, addressing certain sharing or threats to share intimate photographs or films without consent. |

The exact legal scope can differ across the UK's jurisdictions. Check the legislation and guidance applicable to the location involved.

### 🇪🇺 European Union

| Legal source | Why it matters |
|---|---|
| [General Data Protection Regulation — Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/) | Establishes EU rules for processing personal data. |
| [Directive (EU) 2024/1385](https://eur-lex.europa.eu/eli/dir/2024/1385/oj/eng/) | Requires Member States to criminalise specified conduct involving non-consensual sharing of intimate or manipulated material, cyberstalking, and cyberharassment, subject to the Directive's definitions and conditions. |
| [Directive 2024/1385 — Article 49](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32024L1385) | Sets 14 June 2027 as the deadline for Member States to transpose the Directive into national law. |

An EU directive requires national implementation. Its provisions should not be described as identical, already-transposed national criminal laws in every Member State.

### Legal note

These examples cover Brazil, the United States, the United Kingdom, and the European Union; they do **not** represent every country or every state/province. A law's existence does not automatically make every instance of flirting unlawful, and a message being legal does not automatically make it respectful. When a real dispute, threat, workplace issue, or privacy incident arises, consult a qualified lawyer or the relevant local authority.

This README is general educational information, not legal advice. Laws can change; verify the official text and local rules before relying on it.

**Legal references last reviewed: 29 November 2026.**

## 🧰 Project files

| File | Purpose |
|---|---|
| **namorar.skill** | Packaged Skill download for compatible Skill-enabled applications. |
| **namorar.md** | The source instructions, written in Portuguese, for compatible prompt or Skill environments. |
| **README.md** | Project overview, usage guidance, and safety/legal references. |
| **LICENSE** | MIT License. |

The Skill instructions are intentionally separate from this documentation. This README explains the current behavior; it does not replace or silently modify the prompt itself.

## 📜 License

This project is distributed under the [MIT License](LICENSE).

You may use, modify, and distribute the project under the license terms. Retain the copyright and license notice in copies or substantial portions of the software.

## ❓ FAQ

**Does the skill analyze attached photos or screenshots?**

Yes, when the host application and selected model support vision and pass the image to the model. It can interpret visible context and legible text, although accuracy depends on the image and model. Note that the current `namorar.md` and `namorar.skill` still include a legacy instruction to request a text description instead of processing an attachment. That prompt instruction can conflict with image analysis, so behavior may vary by host and model.

**Does it work in English or other languages?**

The source instructions are in Portuguese. Multilingual models may follow them and answer in the conversation's language, but the quality depends on the chosen model and host.

**Does it guarantee attraction or a reply?**

No. It offers message ideas; the other person remains free to respond, ignore the message, or decline. No wording guarantees interest.

**Can it be used for an existing relationship?**

Yes. The Relationship mode focuses on affection, playfulness, and connection in an established relationship.

**Is it a psychology or legal authority?**

No. Behavioral concepts are writing references, not a diagnosis or a way to read someone's mind. The legal links are starting points, not legal advice.

**Where can I get the latest version?**

Use the [latest release](https://github.com/erikraft/flirting-skill/releases/latest) or download the [namorar.skill package](https://github.com/erikraft/flirting-skill/releases/latest/download/namorar.skill) and [namorar.md source](https://github.com/erikraft/flirting-skill/releases/latest/download/namorar.md).

## 🤝 Contributing

Improvements to documentation, examples, translations, and usability are welcome. Please open an issue for discussion or submit a focused pull request.

Before sharing screenshots or conversation examples, remove identifying information and make sure you have the right to share the material. Changes to the Skill prompt should be proposed separately from documentation-only changes.

- [Open an issue](https://github.com/erikraft/flirting-skill/issues)
- [View existing pull requests](https://github.com/erikraft/flirting-skill/pulls)
- [Read contribution guidelines](CONTRIBUTING.md)

## 🙏 Credits

- **[Bruno Kraus](https://brunokraus.com.br/)** — credited as an inspiration for the relationship-communication approach.
- **[ErikrafT](https://github.com/erikraft/)** — creator and maintainer of this project.

---

Use good judgment. The best conversation is one both people want to continue.
