# SendManta Feedback

Canale pubblico per segnalare bug e proporre miglioramenti a SendManta.

Public feedback tracker for SendManta bugs and improvements. You can write in any
language; we will reply in Italian or English.

- Servizio: https://sendmanta.com
- Beta: https://beta.sendmanta.com
- Questo repository non contiene il codice di SendManta e non gestisce il supporto
  account o pagamenti.

## Cosa puoi segnalare

- Un malfunzionamento del sito, dell'invio, del download, dei link condivisi,
  dei portali, della console admin o delle email.
- Un miglioramento, una nuova funzione o un'idea che renderebbe il servizio più
  utile.
- Un problema di esperienza d'uso, accessibilità o chiarezza.
- Una traduzione errata, mancante o poco chiara.

Usa i moduli disponibili in **New issue**. Le issue vuote sono disabilitate per
aiutarci a ricevere subito le informazioni necessarie.

## Cosa non inserire

Non pubblicare mai:

- dati personali di clienti o destinatari;
- contenuti dei file trasferiti;
- link di trasferimento attivi, password o codici di accesso;
- token, chiavi API, segreti o log con credenziali;
- screenshot che mostrano dati personali non oscurati.

Per le vulnerabilità di sicurezza usa il canale privato indicato in
[SECURITY.md](SECURITY.md). Non aprire una issue pubblica per un problema di
sicurezza.

## Come funziona il triage

1. Una segnalazione viene aggiunta alla coda `status: triage`.
2. Una persona, eventualmente assistita da un agente IA, la esamina.
3. Se mancano informazioni riceverà `status: needs-info`.
4. Se è utile e realizzabile riceve `status: accepted` e una priorità `p0`-`p3`.
5. Se è duplicata, già coperta o non realizzabile riceverà lo stato
   corrispondente.
6. Le modifiche accettate possono essere provate su https://beta.sendmanta.com
   prima di un eventuale rilascio su sendmanta.com.

L'agente IA può preparare sintesi, duplicati, riproducibilità, impatto, rischio,
costo e fattibilità. Non decide da solo la chiusura della segnalazione e non
pubblica contenuti sul repository privato senza revisione umana.

## Etichette principali

- `bug`, `improvement`, `ux`, `translation`
- `status: triage`, `status: needs-info`, `status: accepted`,
  `status: duplicate`, `status: declined`, `status: beta`, `status: resolved`
- `priority: p0` (bloccante e grave), `p1` (alta), `p2` (media),
  `p3` (bassa)

## Privacy

Scrivi solo ciò che sei disposto a rendere pubblico. Questo repository è
pubblico. Per segnalazioni che contengono dati personali o informazioni
riservate usa i canali ufficiali indicati sul sito SendManta, non una issue
pubblica.
