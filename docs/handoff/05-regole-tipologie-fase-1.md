# 05 - Come scrivere e approvare le regole delle quattro Tipologie della fase 1

**Stato:** Da fare, entro il 10 gennaio 2027 (ripianificata il 02/01/2027).
**Fase:** 1

## Scopo

Arrivare a un testo delle regole che approvi per quattro Tipologie: `cruciverba-classico`, `anagramma`, `sciarada` e `cambio-di-lettera`. Le bozze esistono già e sono riportate qui sotto. Il lavoro consigliato è correggere la bozza, non partire da zero.

## Scadenza

**10 gennaio 2027** per tutte e quattro. I passi dal vivo della 1b.2 aspettano almeno `cruciverba-classico` e `anagramma`: se il tempo manca, comincia da queste due.

## Tempo stimato

Circa 1 ora: circa 15 minuti per Tipologia, lettura della guida compresa.

## Prerequisiti

- Conosci le regole dei giochi. Non serve competenza tecnica.

## Cosa ti serve

- Questo file.
- Un file di note fuori dal repository, dove copiare la scheda di risposta.

## 1. A cosa serve il testo

Il testo entra parola per parola nella richiesta che il Motore di creazione invia all'AI, sotto il titolo "Regole approvate". Lì c'è scritto che le regole sono vincolanti: se il brief le contraddice, valgono le regole. Finché una Tipologia è in bozza, la generazione dal vivo con l'AI non parte.

| Informazione | Dove va |
|---|---|
| Che cos'è il gioco, che cosa è obbligatorio, che cosa è vietato, sempre | Regole (questo file) |
| Tema, difficoltà, vincoli di un singolo Gioco, dimensione del cruciverba | Brief ([file 06](06-regole-e-brief-fase-1b.md)) |
| Campi da compilare e controlli automatici | Descrittore della Tipologia: lo cura l'agente |

NOTA: Lo stesso testo entra anche nella richiesta del Motore di estrazione, per riconoscere i Giochi delle Riviste. Una Rivista può usare regole più larghe delle tue. Per questo i divieti nuovi vanno dopo la frase «Per i Giochi originali valgono anche questi obblighi.».

## 2. Come si scrive una regola

1. Una frase, un obbligo. Chi rivede deve poter rispondere "sì" o "no".
2. Usa "deve", "non", "ha". Evita "di solito", "preferibilmente", "se possibile".
3. Definisci un termine la prima volta, poi usa sempre quello.
4. Metti un numero al posto di un aggettivo.
5. Aggiungi un esempio inventato giusto. Se serve, aggiungine uno sbagliato con il motivo.

| Vago | Verificabile |
|---|---|
| L'esposto è preferibilmente breve. | L'esposto ha al massimo 8 versi oppure 60 parole. |
| Le parti della sciarada non sono troppo corte. | Ogni parte ha almeno 2 lettere. |
| Evitare anagrammi banali. | Le due parole non sono forme dello stesso verbo o nome. CANTARE e CANTERÀ non valgono: sono lo stesso verbo. |

Limite: 8000 caratteri per Tipologia. Le bozze sono molto più corte.

AVVERTENZA: Scrivi solo regole di formato, con parole tue. Non copiare e non adattare testi, definizioni, esposti o esempi da Riviste o da altre pubblicazioni. L'uso dei Giochi estratti come esempi attende il parere legale ([file 04](04-domande-legale.md)). Nel dubbio, togli l'esempio.

## 3. Scheletro da riempire

Serve solo se vuoi riscrivere una regola da zero. Togli le righe che non servono.

```text
[Il gioco] ha [parti del Gioco: esposto, diagramma, soluzione].
[Parte 1] è [definizione].
La soluzione si ottiene da [partenza] con [operazione sulle lettere].
Spazi, apostrofi e accenti [contano / non contano].
Il diagramma indica [che cosa], per esempio [numeri].
(Cruciverba: la numerazione segue [ordine].)
Le parole sono [lessico ammesso].
Non sono ammessi: [divieto 1]; [divieto 2].
Esempio inventato: [parole], diagramma ([numeri]).
Esempio sbagliato: [parole], perché [motivo].
```

## 4. Le quattro bozze

Per ogni Tipologia trovi la bozza, i controlli del programma e i punti da decidere. Ogni punto ha un codice e una frase pronta. Le frasi scelte si aggiungono in fondo alla bozza, dopo «Per i Giochi originali valgono anche questi obblighi.».

Un controllo segnala un errore a chi rivede, ma non corregge il Gioco. Tutto ciò che il programma non controlla resta affidato alla regola e alla tua revisione.

### 4.1 Cruciverba classico (`cruciverba-classico`)

**Bozza attuale**

> Il cruciverba classico è una griglia rettangolare di caselle bianche e nere. Ogni parola si scrive nelle caselle bianche consecutive di una riga (orizzontale) o di una colonna (verticale), una lettera per casella. Una casella nera interrompe la parola e non contiene lettere. Una parola ha almeno 2 lettere e va da una casella nera, o dal bordo della griglia, fino alla casella nera o al bordo successivo. Ogni casella bianca appartiene ad almeno una parola; le caselle bianche che si incrociano condividono la stessa lettera. Numerazione: si numerano da 1, in ordine di lettura (da sinistra a destra, dall'alto in basso), le caselle bianche in cui inizia una parola orizzontale o verticale; se in una casella iniziano due parole, hanno lo stesso numero. Ogni parola ha una definizione, identificata dal numero e dalla direzione. La definizione è una frase breve che porta alla parola senza contenerla. Il numero di lettere della soluzione è uguale alla lunghezza della parola nella griglia; se la definizione indica un diagramma, per esempio (5), il numero corrisponde alle lettere. Le soluzioni sono parole italiane di uso comune, nomi propri molto noti o sigle diffuse. Nessuna soluzione compare nella propria definizione. Esempio inventato: la definizione "Il contrario di vuoto", per una parola di 5 caselle, ha come soluzione PIENO.

**Che cosa il programma controlla già**

- La griglia ha le righe e le colonne dichiarate. Le caselle contengono solo lettere da A a Z, senza accenti.
- I numeri sono al posto giusto e ogni parola ha una sola definizione.
- La soluzione ha tante lettere quante le caselle. Un diagramma in fondo alla definizione dà lo stesso numero.
- Agli incroci le lettere coincidono.

Non controlla: parole ripetute, parole inesistenti, qualità delle definizioni, soluzione contenuta nella definizione.

ATTENZIONE: Lo schema delle caselle nere lo genera il programma, e l'AI non può cambiarlo. Nelle regole non fissare dimensioni, simmetria o numero di caselle nere. Non vietare le parole di 2 lettere: lo schema può contenerle, e l'AI non potrebbe rispettare la regola. Per vietarle serve codice.

**Punti da decidere**

| Codice | Punto | Consiglio | Frase pronta |
|---|---|---|---|
| C1 | Manca il divieto presente nelle altre tre bozze | Aggiungere | Niente volgarità, temi offensivi o persone private, né nelle soluzioni né nelle definizioni. |
| C2 | Parole ripetute | Vietare | Nessuna soluzione compare due volte nella griglia, neppure al singolare e al plurale. |
| C3 | Parole di 2 lettere e sigle | Ammettere, con un segnale nella definizione | Le parole di 2 lettere sono ammesse. Se la soluzione è una sigla, la definizione deve farlo capire, per esempio con «in sigla». |
| C4 | Forme flesse | Ammettere, con concordanza | Plurali, femminili e forme dei verbi sono ammessi. La definizione deve avere lo stesso genere, numero e tempo della soluzione. |
| C5 | Accenti e apostrofi | Precisare: nelle caselle non ci sono | Nelle caselle e nelle soluzioni si scrivono solo lettere da A a Z, senza accenti e apostrofi: CITTÀ si scrive CITTA. |
| C6 | Parola della stessa radice nella definizione | Vietare | La definizione non contiene parole della stessa famiglia della soluzione. Per MARINAIO non vale «Lavora in marina». |

Scelta che richiederebbe codice: caselle con lettere accentate (contro C5).

### 4.2 Anagramma (`anagramma`)

**Bozza attuale**

> L'anagramma ha un esposto, un diagramma e una soluzione. L'esposto è un breve testo, in versi o in prosa, con due letture: la prima descrive una parola o una frase (la prima parola), la seconda descrive un'altra parola o frase (la soluzione). La soluzione è formata esattamente dalle stesse lettere della prima parola, con le stesse ripetizioni, in un ordine diverso. Il diagramma dà il numero di lettere di ogni parola: prima quelle della prima parola, poi il segno =, poi quelle della soluzione, per esempio 4 = 4 oppure 2 3 = 5. Spazi, apostrofi e accenti non contano come lettere. Le due parole sono diverse tra loro e italiane di uso comune, oppure nomi propri molto noti. Nessuna delle due compare nell'esposto. Esempio inventato: dalla parola CANE, spostando le lettere, si ottiene CENA; il diagramma è (4 = 4). Niente volgarità, temi offensivi o persone private.

**Che cosa il programma controlla già**

- Le due parole o frasi hanno le stesse lettere. Accenti, spazi e apostrofi non contano.
- L'ordine delle lettere è diverso. Cambiare solo spazi o accenti non basta.
- I numeri dopo il segno = corrispondono alla soluzione.

Non controlla: i numeri prima del segno =, il legame tra le due parole, le parole nell'esposto. Il confronto delle lettere si fa solo se la prima parola è compilata.

**Punti da decidere**

| Codice | Punto | Consiglio | Frase pronta |
|---|---|---|---|
| A1 | Parole imparentate o cambio di desinenza | Vietare | Le due parole non hanno la stessa radice e non sono forme dello stesso verbo o nome. MELA e LAME vale. CANTARE e CANTERÀ non vale: sono lo stesso verbo. |
| A2 | Frasi | Ammettere, con un limite | La prima parola e la soluzione possono essere frasi di senso compiuto, di al massimo 4 parole ciascuna. |
| A3 | Accenti | Precisare | Una lettera accentata vale come la stessa lettera senza accento. Le parole si scrivono comunque con gli accenti corretti. |
| A4 | Lunghezza dell'esposto | Dare un numero | L'esposto ha al massimo 8 versi oppure 60 parole. |

Se vuoi solo parole singole, in A2 scrivi: «La prima parola e la soluzione sono parole singole, non frasi.» Nessuna delle due scelte richiede codice. Richiederebbe codice, invece, far contare gli accenti come lettere diverse.

### 4.3 Sciarada (`sciarada`)

**Bozza attuale**

> La sciarada ha un esposto, un diagramma e una soluzione. L'esposto descrive due o più parole, dette parti, e la parola intera che si ottiene unendole in ordine, una dopo l'altra, senza cambiare né togliere lettere. La soluzione è la parola intera. Il diagramma dà il numero di lettere di ogni parte, il segno = e il numero di lettere della parola intera, per esempio 3 3 = 6. La somma delle lettere delle parti è uguale alle lettere della parola intera. Le parti e la parola intera sono italiane di uso comune, oppure nomi propri molto noti. Nessuna parte e nessuna soluzione compare nell'esposto. Esempio inventato: AGO e STO, unite, danno AGOSTO; il diagramma è (3 3 = 6). Niente volgarità, temi offensivi o persone private.

**Che cosa il programma controlla già**

- Ci sono almeno due parti. Unite in ordine, danno la parola intera. Gli accenti non contano.
- I numeri prima del segno = corrispondono alle parti. I numeri dopo corrispondono alla soluzione. Le somme coincidono.

Non controlla: la lunghezza minima di una parte (ne accetta anche di una lettera), il legame tra parti e intero, le parole nell'esposto. Spazi, apostrofi e trattini separano le parti: «L'AGO» vale come due parti.

**Punti da decidere**

| Codice | Punto | Consiglio | Frase pronta |
|---|---|---|---|
| S1 | Lunghezza minima delle parti | Almeno 2 lettere | Ogni parte è una parola sola, senza apostrofi, di almeno 2 lettere. |
| S2 | Parti imparentate con l'intero | Vietare | Nessuna parte ha un legame di significato o di origine con la parola intera. SOL e DATO, per SOLDATO, vale. CAPO e STAZIONE, per CAPOSTAZIONE, non vale: è un composto evidente. |
| S3 | Numero di parti | Due o tre | Le parti sono due o tre. |
| S4 | Accenti | Precisare | Una lettera accentata vale come la stessa lettera senza accento. |
| S5 | Lunghezza dell'esposto | Come A4 | L'esposto ha al massimo 8 versi oppure 60 parole. |

Scelte che richiederebbero codice: una sola parte, parti formate da più parole, parti con lettere tolte o cambiate.

### 4.4 Cambio di lettera (`cambio-di-lettera`)

**Bozza attuale**

> Il cambio di lettera ha un esposto, un diagramma e una soluzione. L'esposto è un breve testo, in versi o in prosa, con due letture: la prima descrive una parola (la prima parola), la seconda descrive un'altra parola (la soluzione). La soluzione si ottiene dalla prima parola sostituendo una sola lettera con un'altra, nella stessa posizione: le due parole hanno la stessa lunghezza e sono uguali in tutte le altre lettere. Il diagramma dà il numero di lettere della prima parola, il segno = e il numero di lettere della soluzione, per esempio 4 = 4. Le due parole sono diverse, italiane e di uso comune, oppure nomi propri molto noti. Nessuna delle due compare nell'esposto. Esempio inventato: da SALE, cambiando la A con la O, si ottiene SOLE; il diagramma è (4 = 4). Niente volgarità, temi offensivi o persone private.

**Che cosa il programma controlla già**

- Le due parole hanno lo stesso numero di lettere e differiscono per una sola lettera, nella stessa posizione.
- Gli accenti non contano: due parole diverse solo per l'accento risultano uguali e sono segnalate.
- I numeri dopo il segno = corrispondono alla soluzione.

Non controlla: i numeri prima del segno =, il legame grammaticale, le parole nell'esposto. Il confronto delle lettere si fa solo se la prima parola è compilata.

**Punti da decidere**

| Codice | Punto | Consiglio | Frase pronta |
|---|---|---|---|
| L1 | Accenti | Precisare | Una lettera accentata vale come la stessa lettera senza accento. PERO e PERÒ non vale: cambia solo l'accento. |
| L2 | Parole singole o frasi | Solo parole singole | La prima parola e la soluzione sono parole singole, non frasi. |
| L3 | Legame grammaticale banale | Vietare | Le due parole non sono forme della stessa parola. SALE e SOLE vale. GATTO e GATTI non vale: sono singolare e plurale. |
| L4 | Lunghezza minima | Almeno 4 lettere | Le due parole hanno almeno 4 lettere. |
| L5 | Lunghezza dell'esposto | Come A4 | L'esposto ha al massimo 8 versi oppure 60 parole. |

Scelta che richiederebbe codice: accettare il cambio del solo accento (contro L1).

## Procedura

1. Leggi le sezioni 1 e 2. Copia la scheda di risposta nel file di note.
   Risultato: Hai la scheda pronta.

2. Leggi la bozza del cruciverba. Controlla che descriva il gioco come lo conosci. Annota ogni errore (5 minuti).
   Risultato: Hai una lista di correzioni, anche vuota.

3. Leggi i punti C1-C6. Per ogni punto scegli: frase pronta, frase tua o niente (7 minuti).
   Risultato: Hai i codici scelti e le eventuali frasi tue.

4. Rileggi le frasi tue con la lista di controllo qui sotto. Compila la riga della scheda (3 minuti).
   Risultato: La prima Tipologia è finita, in circa 15 minuti.

5. Ripeti i passi 2-4 per `anagramma`, `sciarada` e `cambio-di-lettera`.
   Risultato: Hai quattro righe compilate.

6. Scrivi il valore di `approvate_da`. È consigliato `proprietario`: così nessun nome di persona entra nel repository.
   Risultato: Il valore è nella scheda.

7. Scrivi la data di approvazione nel formato `AAAA-MM-GG`. Invia la scheda all'agente principale.
   Risultato: L'agente ha tutto per aggiornare i file.

## Lista di controllo

- [ ] Ogni frase contiene un solo obbligo.
- [ ] Non ci sono "di solito", "preferibilmente", "se possibile".
- [ ] I limiti sono numeri.
- [ ] Nessuna frase nuova contraddice la bozza o un controllo del programma.
- [ ] Tema e difficoltà non compaiono: vanno nel brief.
- [ ] Ogni esempio è inventato, e le lettere sono contate una per una.
- [ ] Nessun testo viene da Riviste o da altre pubblicazioni.

## Cosa consegnare all'agente principale

Copia la scheda e lascia una sola forma per riga:

```text
cruciverba-classico: approvata
  oppure: approvata con queste frasi: C1, C2, ...
  oppure: modifica: [testo completo]
anagramma: approvata / approvata con queste frasi: ... / modifica: ...
sciarada: approvata / approvata con queste frasi: ... / modifica: ...
cambio-di-lettera: approvata / approvata con queste frasi: ... / modifica: ...

approvate_da: proprietario
data: AAAA-MM-GG
Chiedo il commit dedicato: sì / no
```

## Che cosa succede dopo

- L'agente riporta il testo nel file della Tipologia. Scrive `stato`, `approvate_il` e `approvate_da` in un commit dedicato, solo se lo chiedi.
- La versione delle regole è un numero scritto nel file, separato dalla versione della Tipologia. Oggi vale 1 in tutte e quattro. Il programma non la aumenta da solo: la scrive l'agente.
- La regola del progetto dice che la versione sale quando cambia il testo o la sua approvazione. Non c'è un'eccezione per le bozze mai approvate. Con questa regola, al commit di approvazione la versione passa a 2.
- Il file resta `v1.json` e le tabelle del database non cambiano.
- Ogni cambio di testo o di approvazione rende non valide le risposte registrate del modello. L'agente ricalcola quelle del Set sintetico e adegua i test. Tu non esegui nulla.
- Puoi cambiare una regola anche dopo l'approvazione: la versione sale di nuovo.

## Verifica finale

- Hai una riga per tutte e quattro le Tipologie.
- L'agente conferma che, in ogni file, `stato` è `approvata`.
- L'agente ti mostra il testo finale, e coincide con quello che hai approvato.
- L'agente conferma che `approvate_il` è nel formato `AAAA-MM-GG`.

## Cosa sblocca

- Passi dal vivo della 1b.2 (`1b.2-dal-vivo`), con le regole approvate di `cruciverba-classico` e `anagramma`. Serve anche la prova del [file 03](03-prova-claude-code.md).
- [File 06](06-regole-e-brief-fase-1b.md): regole e brief del prototipo.
- Ondata 1.2: nessuna dipendenza. Lo stato delle regole non blocca le tabelle delle Tipologie (decisione D2).

---
Fonti: `ROADMAP.md`, fase 1, "Dal proprietario" (approvare le regole, circa 1 ora) e sezione 2.2 (regole approvate); `tipologie/_meta/prompt-creazione-v1.md`; `tipologie/_meta/descrittore.schema.json` (campo `regole`, limite di 8000 caratteri); `tipologie/<id>/v1.json` delle quattro Tipologie; controlli in `src/DBEnigmistica.Tipologie/Validatori`; `.planning/phases/1/PLAN.md`, ondata 1.2; `.planning/phases/1/preparazione-1.2.md` (D2); `.planning/phases/1/progetto-1.1.md`, sezioni 2, 2.5 (versione delle regole), 5.2 (regole nella richiesta di estrazione) e 5.3 (versione del prompt); `.planning/phases/1b/progetto-1b.1.md`, sezione 6.4.
