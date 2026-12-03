# Lead Qualifier

**English** · [Italiano](README.it.md)

**Two AI agent skills that tell you whether a lead is worth contacting, before you spend time on it.**

- `lead-qualifier`: creators, founders, personal brands and consumer businesses. Checks the main social profile, YouTube and Trustpilot.
- `lead-qualifier-studi`: Italian licensed professionals (members of an *Ordine*) and professional firms. Checks LinkedIn, the professional register (*Albo*) and publications.

Each run ends with an **APPROVE / RISERVA / REJECT** verdict (RISERVA means "with reservations"). The verdict comes from an explicit rule table, every data point cites its source, and there is always a concrete next step. No black-box scores: each verdict points back to the rule that produced it.

**What it doesn't do:** it doesn't tell you whether a lead can pay, and it doesn't replace your judgment. It only uses public sources, and GDPR compliance is still your responsibility (see [`docs/gdpr.md`](docs/gdpr.md), in Italian).

The skills are written in Italian and also respond to requests in English.

MIT License · Author: Fabrizio Quaglio Cotti

---

## Installation

### With skills.sh

Requires Node.js 22.20 or later.

```bash
npx skills add Surfab/fabri-agent-skills
```

The CLI asks which skills and which agents to install. To install a single skill for Claude Code, across all your projects:

```bash
npx skills add Surfab/fabri-agent-skills --skill lead-qualifier -g -a claude-code
```

### Manual copy (Claude Code)

Copy the skill folder into `~/.claude/skills/`:

```bash
mkdir -p ~/.claude/skills
cp -r skills/lead-qualifier skills/lead-qualifier-studi ~/.claude/skills/
```

Each skill must end up at `~/.claude/skills/<name>/SKILL.md`.

---

## How it works

Ask your agent to vet a lead, for example "qualify this lead: [name, link]" or "check this accountant before I contact them".

The skill:
1. searches all three required channels, every time;
2. rates each channel ✅, ⚠️ or ❌;
3. applies the decision table (in the base skill, the default threshold is 2 ❌ channels);
4. if there's no REJECT yet, runs a reputation check and builds a commercial profile;
5. ends with the verdict, the rule that fired and the next step.

---

## Sample output

Fictional lead, made-up data (from the example in the `lead-qualifier` skill). The output is in Italian.

Lead: Acme Academy, a company selling AI training to corporate teams.

| Canale | Stato | Dettaglio |
|---|---|---|
| Social principale (X) | ✅ | 48k follower su @acme_esempio, 1-2 post al giorno (fonte: x.com). Attiva anche su LinkedIn |
| YouTube | ✅ | 120k iscritti, 2 video a settimana negli ultimi 6 mesi (fonte: youtube.com) |
| Trustpilot | ⚠️ | Pagina assente. Acme vende a team aziendali (B2B) e non genera recensioni consumer |

```text
VERDETTO: RISERVA

Motivazione: Nessun canale ❌, un canale ⚠️ (Trustpilot non applicabile al modello B2B).
Nessun segnale negativo. Lead attivo, da approcciare con una proposta mirata.

Canali ❌: 0 su 3 · Canali ⚠️: 1 su 3
Soglia applicata: 2
Regola scattata: 0 ❌ e 1 o più ⚠️ → RISERVA
```

**Next step:** Contatto via X (@acme_esempio) dopo aver scelto un angolo preciso, per esempio l'automazione dei materiali dei corsi per i team clienti. Non un pitch generico.

In short: no failing channel, one channel not applicable (Trustpilot doesn't fit a B2B model), no negative signals, so RISERVA. Reach out on X with a specific angle, not a generic pitch.

`lead-qualifier-studi` produces the same verdict block, preceded by a one-line summary and a LinkedIn / Albo / publications table. Its full example, an accountant with made-up data, is at the end of [`skills/lead-qualifier-studi/SKILL.md`](skills/lead-qualifier-studi/SKILL.md).

---

## Responsible use

- Only use public information that is relevant to a business decision.
- The verdict tells you whether a contact is worth your time. It is not a judgment of the person.
- On first contact, you must tell the lead where you got their data (GDPR, Art. 14).

More in [`docs/gdpr.md`](docs/gdpr.md).

---

## Layout

```
skills/
├── lead-qualifier/SKILL.md
└── lead-qualifier-studi/SKILL.md
docs/gdpr.md
```

## License

[MIT](LICENSE) © 2026 Fabrizio Quaglio Cotti

## Custom setup

I can configure the skills for a firm or a sales team: the REJECT threshold, which channels to check and the tone of the next step. Before handing them over, we test the setup together on a few of your real leads.

Contact: [LinkedIn](https://www.linkedin.com/in/fquagliocotti/)
