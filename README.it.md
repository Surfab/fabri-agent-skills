# Lead Qualifier

[English](README.md) · **Italiano**

**Due skill per agenti AI che decidono se vale la pena contattare un lead, prima di investirci tempo.**

- `lead-qualifier`: creator, founder, personal brand e aziende consumer. Controlla il social principale, YouTube e Trustpilot.
- `lead-qualifier-studi`: professionisti iscritti a un Ordine e studi professionali italiani. Controlla LinkedIn, l'Albo e le pubblicazioni.

Il risultato è un verdetto **APPROVE / RISERVA / REJECT** ottenuto da una tabella di regole esplicita, con la fonte di ogni dato e un next step concreto. Niente punteggi opachi: ogni verdetto rimanda alla regola che lo ha prodotto.

**Cosa non fa:** non misura se un lead può pagare e non sostituisce il tuo giudizio. Usa solo fonti pubbliche, e la responsabilità GDPR resta tua (vedi [`docs/gdpr.md`](docs/gdpr.md)).

Licenza MIT · Autore: Fabrizio Quaglio Cotti

---

## Installazione

### Con skills.sh

Serve Node.js 22.20 o successivo.

```bash
npx skills add Surfab/fabri-agent-skills
```

Il comando chiede quali skill e quali agenti installare. Per installare una sola skill in Claude Code, valida in tutti i progetti:

```bash
npx skills add Surfab/fabri-agent-skills --skill lead-qualifier -g -a claude-code
```

### Copia manuale (Claude Code)

Copia la cartella della skill in `~/.claude/skills/`:

```bash
mkdir -p ~/.claude/skills
cp -r skills/lead-qualifier skills/lead-qualifier-studi ~/.claude/skills/
```

Ogni skill deve stare in `~/.claude/skills/<nome>/SKILL.md`.

---

## Come si usa

Chiedi all'agente di valutare un lead, per esempio "valuta questo lead: [nome, link]" oppure "controlla questo commercialista prima che lo contatti". Le skill rispondono anche a richieste in inglese.

La skill:
1. cerca il lead sui tre canali obbligatori, sempre tutti e tre;
2. classifica ogni canale come ✅, ⚠️ o ❌;
3. applica la tabella di decisione (nella skill base la soglia di default è 2 canali ❌);
4. se non c'è già un REJECT, fa una ricerca reputazionale e completa il profilo commerciale;
5. chiude con verdetto, regola scattata e next step.

---

## Esempio di output

Lead fittizio, dati inventati (dall'esempio della skill `lead-qualifier`).

Lead: Acme Academy, società che vende formazione AI a team aziendali.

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

La skill `lead-qualifier-studi` produce lo stesso blocco verdetto, preceduto da una riga di sintesi e dalla tabella LinkedIn / Albo / Pubblicazioni ed eventi. Il suo esempio completo, un commercialista con dati inventati, è in fondo a [`skills/lead-qualifier-studi/SKILL.md`](skills/lead-qualifier-studi/SKILL.md).

---

## Uso responsabile

- Usa solo informazioni pubbliche e pertinenti a una decisione commerciale.
- Il verdetto dice se investire tempo in un contatto. Non è un giudizio sulla persona.
- Nel primo contatto devi dire al lead da dove hai preso i suoi dati (GDPR, art. 14).

Dettagli in [`docs/gdpr.md`](docs/gdpr.md).

---

## Struttura

```
skills/
├── lead-qualifier/SKILL.md
└── lead-qualifier-studi/SKILL.md
docs/gdpr.md
```

## Licenza

[MIT](LICENSE) © 2026 Fabrizio Quaglio Cotti

## Configurazione su misura

Posso configurare le skill per uno studio o un team commerciale: la soglia di REJECT, i canali da controllare e il tono del next step. Prima della consegna proviamo insieme la configurazione su alcuni tuoi lead reali.

Contatto: [LinkedIn](https://www.linkedin.com/in/fquagliocotti/)
