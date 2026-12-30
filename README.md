# Informatica per i concorsi pubblici — Skill AI per la prova di informatica

Skill aperta e gratuita di **[FaiCarriera](https://faicarriera.com/?utm_source=github&utm_medium=referral&utm_campaign=skill-informatica-concorsi)** per preparare la **prova di informatica dei concorsi pubblici** con un assistente AI (Claude, ChatGPT, Gemini…). Contiene un tutor configurato, un piano di studio in 8 settimane, la mappa dei concetti di informatica di base e delle norme sulla PA digitale (Codice dell'amministrazione digitale, accessibilità, GDPR, il Regolamento generale sulla protezione dei dati) con la tabella dei numeri da sapere a memoria, una checklist e quiz a risposta multipla con soluzioni commentate.

> Licenza CC BY 4.0 · Aggiornata a dicembre 2026 · Parte normativa basata sul testo vigente su Normattiva e su EUR-Lex (Regolamento eIDAS nel testo modificato dal Reg. UE 2024/1183)

## Per chi è
- **Concorsisti PA**: concorsi per ministeri, enti locali, Regioni, agenzie, INPS, aziende sanitarie, scuola e forze di polizia. La conoscenza dell'informatica è richiesta in quasi tutti i bandi, spesso con una prova a quiz o una domanda all'orale.
- **Chi parte da zero**: chi usa il computer ogni giorno ma non conosce i termini tecnici, il foglio di calcolo o le regole della PA digitale.

## Cosa c'è dentro

| File | Contenuto |
|------|-----------|
| [`SKILL.md`](SKILL.md) | Istruzioni per l'assistente AI: ruolo, stile, regole, formato dei quiz, errori tipici |
| [`concetti-chiave.md`](concetti-chiave.md) | Hardware e software, unità di misura, sistemi operativi, reti, office automation, sicurezza; articoli più chiesti di Codice dell'amministrazione digitale (CAD), legge 4/2004 e GDPR; tabella dei numeri (unità, bit, porte, termini, soglie, sanzioni) |
| [`piano-8-settimane.md`](piano-8-settimane.md) | Piano di studio settimana per settimana, con varianti per chi ha poco tempo e per i profili tecnici |
| [`checklist-argomenti.md`](checklist-argomenti.md) | Argomenti da spuntare, con concetti e articoli di riferimento |
| [`prompt-tutor.md`](prompt-tutor.md) | Prompt pronti: spiegazione, quiz, numeri a raffica, esercizi sul foglio di calcolo, conversioni, chi fa cosa, caso pratico, flashcard |
| [`quiz/`](quiz/) | 40 quiz a risposta multipla con soluzione commentata: [informatica di base](quiz/informatica-di-base.md), [reti e sicurezza](quiz/reti-e-sicurezza.md), [office automation](quiz/office-automation.md), [PA digitale e privacy](quiz/pa-digitale-e-privacy.md) |

## Come usarla

### Con Claude Code (installazione come skill)
```bash
git clone https://github.com/faicarriera-com/skill-informatica-concorsi ~/.claude/skills/informatica-concorsi
```
Poi scrivi semplicemente: *"Fammi esercitare con CERCA.VERT"*. La skill si attiva da sola.

### Con Claude.ai
Scarica il repo come ZIP (pulsante **Code → Download ZIP**) e caricalo in *Impostazioni → Capabilities → Skills*.

### Con ChatGPT, Gemini o un altro assistente
1. Apri [`SKILL.md`](SKILL.md) e copia il contenuto nelle istruzioni personalizzate (o all'inizio della chat).
2. Usa uno dei prompt in [`prompt-tutor.md`](prompt-tutor.md).
3. Segui il [piano](piano-8-settimane.md) e spunta la [checklist](checklist-argomenti.md).

## Esempio di sessione
> Studio per un concorso in un comune. Oggi faccio domicilio digitale, SPID (Sistema pubblico di identità digitale) e firme elettroniche. Spiegameli in 10 minuti con gli articoli del CAD da ricordare, poi fammi 5 quiz a risposta multipla, uno alla volta, con correzione.

## Le altre skill di FaiCarriera
- [Diritto costituzionale](https://github.com/faicarriera-com/skill-diritto-costituzionale)
- [Diritto privato](https://github.com/faicarriera-com/skill-diritto-privato)
- [Diritto amministrativo](https://github.com/faicarriera-com/skill-diritto-amministrativo)
- [Enti locali (TUEL)](https://github.com/faicarriera-com/skill-enti-locali)
- [Pubblico impiego](https://github.com/faicarriera-com/skill-pubblico-impiego)
- [Anticorruzione e trasparenza](https://github.com/faicarriera-com/skill-anticorruzione-trasparenza)
- [Inglese](https://github.com/faicarriera-com/skill-inglese-concorsi)
- [Ragionamento logico](https://github.com/faicarriera-com/skill-ragionamento-logico)

Scadenze dei concorsi nel tuo calendario: [calendario-concorsi](https://github.com/faicarriera-com/calendario-concorsi).

Trovi tutto su [github.com/faicarriera-com](https://github.com/faicarriera-com). Su [faicarriera.com](https://faicarriera.com/?utm_source=github&utm_medium=referral&utm_campaign=skill-informatica-concorsi) trovi i bandi di concorso aggiornati, i [quiz di informatica](https://faicarriera.com/quiz/informatica?utm_source=github&utm_medium=referral&utm_campaign=skill-informatica-concorsi) e il tutor AI completo.

## Contribuire
Hai trovato un errore o una norma da aggiornare? Apri una [issue](https://github.com/faicarriera-com/skill-informatica-concorsi/issues) o una pull request. Le correzioni sono benvenute.

## Licenza
[CC BY 4.0](LICENSE): puoi copiare, adattare e ripubblicare questo materiale anche per uso commerciale, a condizione di citare **FaiCarriera** con un link a [faicarriera.com](https://faicarriera.com).

## Disclaimer
Materiale di supporto allo studio. Non è consulenza legale o tecnica e non sostituisce manuali, normativa vigente o corsi ufficiali. Verifica sempre il testo delle norme su [Normattiva](https://www.normattiva.it) e su [EUR-Lex](https://eur-lex.europa.eu), e le indicazioni dell'[Agenzia per l'Italia digitale](https://www.agid.gov.it) e del [Garante per la protezione dei dati personali](https://www.garanteprivacy.it).
