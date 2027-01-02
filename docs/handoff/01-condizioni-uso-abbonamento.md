# 01 - Verifica delle condizioni d'uso dell'abbonamento

**Stato:** Da fare (lettura preliminare dell'agente fatta il 02/01/2027)
**Fase:** 1 (domanda aperta 13 della ROADMAP)

## Scopo

Verificare se l'abbonamento Claude consente l'uso non interattivo di Claude Code sul PC del proprietario. La risposta decide se la prova del file 03 si fa, e come prosegue la fase 1.

## Scadenza

- **17 gennaio 2027** per l'abbonamento. Ripianificata il 02/01/2027 (prima 6 dicembre 2026, `docs/fase-1b-decisioni.md`).
- Invia la domanda all'assistenza (passo 5) subito: la risposta può richiedere giorni.
- Per i piani gratuiti: prima dell'ondata 1.4, cioè dopo G1 (31 maggio 2027). Vedi il [file 09](09-modello-locale-e-piani-gratuiti.md).

## Tempo stimato

Circa 30-40 minuti per l'abbonamento, con la lettura già fatta. La ROADMAP stima circa 2 ore per l'abbonamento e i piani gratuiti insieme.

## Prerequisiti

- Un abbonamento Claude attivo.
- Browser.

## Cosa ti serve

- Questo file, con le citazioni da controllare.
- Un file di note fuori dal repository, per la scheda di risposta.

## Lettura preliminare dell'agente, 2 gennaio 2027

AVVERTENZA: Questa è una lettura dei testi, non un parere legale. Le risposte sono proposte: le confermi tu.

Il punto più importante è nella domanda a: i termini per i consumatori vietano l'uso commerciale, e DBEnigmistica ha un piano commerciale.

| Domanda | Risposta proposta |
|---|---|
| a. `claude -p` sul proprio PC, per uno strumento proprio | **Non chiaro** |
| b. Molte pagine, in più chiamate | **Non chiaro** |
| c. Limiti d'uso | **Sì**, indicati ma senza numeri |
| d. Container o servizio | **Non chiaro** |
| e. Uso dei contenuti per l'addestramento | **Sì**, se l'impostazione è attiva |
| f. Diritti sui contenuti inviati | **A tuo carico**; per le Riviste si attende il parere legale |

Pagine lette:

- [T] Termini per i consumatori, in vigore dall'8 ottobre 2025: https://www.anthropic.com/legal/consumer-terms
- [L] Note legali di Claude Code: https://code.claude.com/docs/en/legal-and-compliance
- [A] Autenticazione di Claude Code: https://code.claude.com/docs/en/authentication
- [S] `claude -p` con il piano, 30 ottobre 2026: https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan
- [P] Claude Code con i piani Pro, Max e Ultra: https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan
- [C] Crediti API mensili: https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans
- [D] Uso e conservazione dei dati: https://code.claude.com/docs/en/data-usage

NOTA: I termini [T] letti valgono per i consumatori residenti nello Spazio economico europeo o in Svizzera. La controparte è Anthropic Ireland, Limited. L'uso con chiave API è regolato dai Commercial Terms, non letti in questa verifica.

### a. Uso da riga di comando per uno strumento proprio: non chiaro

A favore:

- [A]: «For CI pipelines, scripts, or other environments where interactive browser login isn't available, generate a one-year OAuth token with `claude setup-token`». E: «This token authenticates with your Claude subscription».
- [S]: l'uso di `claude -p` con il piano «still draw from your subscription limits».

Contro:

- [T], sezione 11, "Non-commercial use only": «You agree that you will not use our Services for any commercial or business purposes».
- [T], sezione 3, punto 7: vietato l'accesso «through automated or non-human means, whether through a bot, script, or otherwise». L'eccezione è: «Except when you are accessing our Services via an Anthropic API Key or where we otherwise explicitly permit it».
- [L]: chi sviluppa prodotti o servizi che usano Claude «should use API key authentication».

Nessuna pagina letta dice espressamente che uno strumento personale rientra nell'eccezione.

### b. Molte pagine in più chiamate: non chiaro

- [L]: «Advertised usage limits for Pro, Max, and Ultra plans assume ordinary, individual usage of Claude Code and the Agent SDK.»
- Nelle pagine lette non c'è un limite specifico per le chiamate automatiche. Valgono gli stessi dubbi della domanda a.

### c. Limiti: sì, senza numeri

- [P]: «Pro and Max plans have a five-hour session limit and a weekly limit». I limiti sono condivisi tra Claude e Claude Code.
- [C]: i piani Max, Ultra e Team hanno crediti API mensili. Per Max sono 100 $ al mese. Il piano Pro è escluso.
- [C]: i crediti valgono per `claude -p` solo con una chiave API dell'organizzazione Console collegata. Con il login del piano non si usano.

### d. Container o servizio: non chiaro

- [A] documenta il token per CI e script. Un container personale non è citato.
- [L] vieta agli sviluppatori terzi di instradare richieste con le credenziali dei piani «on behalf of their users».

### e. Addestramento: sì, se l'impostazione è attiva

- [D]: i dati dei piani Free, Pro, Max e Ultra servono all'addestramento «when this setting is on (including when you use Claude Code from these accounts)».
- Si cambia in https://claude.ai/settings/data-privacy-controls
- [D]: conservazione di 5 anni se attiva, di 30 giorni se disattivata.
- Eccezioni: i feedback inviati e i contenuti segnalati per la sicurezza. Non usare `/feedback` in sessioni con pagine di Riviste.

Consiglio: impostazione disattivata prima di inviare qualunque pagina.

### f. Diritti sui contenuti inviati: a tuo carico

- [T], sezione 4: «You must ensure that you have all rights, licenses, and permissions that are necessary for us to process such Inputs».
- Riguarda le pagine delle Riviste. Si lega al parere dello studio legale, atteso il 15/01/2027 ([file 04](04-domande-legale.md)).
- La prova del file 03 usa solo una pagina prodotta dal progetto, non una Rivista.

## Procedura

1. Apri https://claude.ai e guarda nelle impostazioni quale piano è attivo. Usa l'account che userai per DBEnigmistica (3 minuti).
   Risultato: Hai annotato il nome del piano. Se è Team o Enterprise, fermati e avvisa l'agente: valgono altri termini.

2. Apri [T]. Controlla la data e le citazioni delle sezioni 3, 4 e 11. Cercale con Ctrl+F (8 minuti).
   Risultato: Ogni citazione è confermata, oppure hai annotato la differenza.

3. Apri [L], [A], [S], [P], [C] e [D]. Controlla le citazioni allo stesso modo (12 minuti).
   Risultato: Hai confermato o corretto le risposte a-f.

4. Apri https://claude.ai/settings/data-privacy-controls. Disattiva l'uso dei dati per migliorare i modelli (2 minuti).
   Risultato: L'impostazione è disattivata. Hai annotato la data.

5. Invia la domanda qui sotto all'assistenza Anthropic, da https://support.claude.com. [L] indica anche il modulo https://www.anthropic.com/contact-sales per le domande sui metodi di autenticazione (5 minuti).
   Risultato: La domanda è inviata. Hai annotato la data.

   ```text
   Hello,

   I am an individual developer in the EU with a personal Claude plan. I run
   Claude Code non-interactively (claude -p) on my own PC, signed in with my
   own plan. A tool I wrote for myself uses it to process documents in
   batches. Nobody else uses my credentials. The tool is part of a product
   that I intend to sell in the future.

   1. Is this use permitted under the Consumer Terms, in particular
      section 3(7) (automated access) and section 11 (non-commercial use)?
   2. If not, do I need an API key under the Commercial Terms, even while
      the product is still in development?

   Please reply in writing and point me to the applicable terms.

   Thank you.
   ```

   ATTENZIONE: Non aggiungere il nome del progetto o altri dati personali.

6. Se vuoi, invia la stessa domanda allo studio legale.
   Risultato: Hai annotato se l'hai inviata.

7. Compila la scheda di risposta e scegli una strada (5 minuti).
   Risultato: La scheda è pronta da inviare.

## Le tre strade

1. **Attendere la conferma scritta.** Se Anthropic conferma l'uso, fai la prova del [file 03](03-prova-claude-code.md) con l'abbonamento. Non serve codice.
2. **Passare a una chiave API, con i Commercial Terms.** I crediti del piano Max possono coprire parte del costo, alle condizioni della domanda c. Oggi non è possibile: in fase 1 il programma toglie `ANTHROPIC_API_KEY` e rifiuta il fornitore `api-anthropic`. Servono:
   - una tua decisione, anche di spesa: l'ADR 004 ammette l'API a consumo solo come scelta non predefinita, se un limite è misurato e accetti la spesa;
   - un nuovo ADR: l'[ADR 010](../adr/010-estrazione-dal-vivo-con-claude-code.md), punto 2, dice «Non si usa mai una chiave API», e il punto 7 prevede un nuovo ADR se le condizioni non permettono l'abbonamento;
   - codice, e la lettura dei Commercial Terms.
3. **Procedere accettando il rischio.** Le regole del progetto lo permettono, con la tua approvazione scritta. È sconsigliato: il divieto di uso commerciale è esplicito.

**Raccomandazione:** invia la domanda subito. Intanto non fare chiamate dal vivo. Se entro il 17 gennaio non c'è una risposta chiara, scegli la strada 2.

## Regola per la prova

- Domande a e b "Sì": la prova del file 03 si può fare.
- Domanda a o b "No": non fare la prova. Un adattatore API comporta una spesa, e la decisione è tua.
- Domanda a o b "Non chiaro": la prova non si fa senza una tua approvazione scritta (criterio di uscita della ondata 1.1). L'agente ti pone la scelta con la skill `grill-with-ui`.

## Verifica finale

- Hai la data della verifica e il nome del piano.
- Hai sei risposte, ciascuna con una citazione controllata.
- L'impostazione di addestramento è disattivata.
- La domanda all'assistenza è inviata.

## Cosa consegnare all'agente principale

```text
Data della verifica: AAAA-MM-GG
Piano attivo: Pro / Max / Ultra / altro
a. Sì / No / Non chiaro - citazione confermata: sì / no
b. Sì / No / Non chiaro - citazione confermata: sì / no
c. Sì / No / Non chiaro - citazione confermata: sì / no
d. Sì / No / Non chiaro - citazione confermata: sì / no
e. Sì / No / Non chiaro - addestramento disattivato il: AAAA-MM-GG
f. Citazione confermata: sì / no - in attesa del parere legale: sì / no
Differenze trovate nei testi: nessuna / [pagina e testo, massimo due righe]
Domanda ad Anthropic inviata il: AAAA-MM-GG - risposta: in attesa / [sintesi]
Domanda allo studio legale: inviata / non inviata
Strada scelta: 1 / 2 / 3
```

Non inviare altri dati personali. Se la risposta di Anthropic arriva dopo, mandane una sintesi senza nomi.

## Cosa sblocca

- File 03: prova reale di Claude Code (con domande a e b a "Sì", o con la tua approvazione scritta).
- File 09: verifica dei piani gratuiti, con lo stesso metodo.
- [File 15](15-fase-2-decisione-container.md): decisione sul container (fase 2), con la domanda d.

---
Fonti: le sette pagine elencate sopra, lette il 02/01/2027; `ROADMAP.md`, sezione 7 (domanda 13) e fase 1 ("Dal proprietario"); `.planning/phases/1/PLAN.md`, criteri di uscita della 1.1 e rischio 4 del piano; `.planning/phases/1/prova-claude-code-1.1.md`, sezione 3; [ADR 004](../adr/004-fornitore-ai.md), punto 2; ADR 010, punti 2, 3 e 7; `docs/fase-1-decisioni.md`, D5; documentazione sull'uso non interattivo: https://code.claude.com/docs/en/headless
