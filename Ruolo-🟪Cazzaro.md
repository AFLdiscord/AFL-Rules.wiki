Il ruolo 🟪**Cazzaro** indica una continuata attività nei canali extra.<br>L'assegnamento di tale ruolo è affidato al bot del server ed è attualmente impostato come segue:
- Ogni messaggio incrementa un contatore buffer;
- Si tiene conto della data e ora (timestamp) del primo messaggio inviato in uno dei canali della categoria extra;
- Ad ogni messaggio successivo, il bot effettua la seguente procedura:
  - se dal timestamp al momento del messaggio è passato almeno il tempo indicato nel campo `dank_time_window` del file di configurazione, il buffer ed il timestamp vengono resettati;
  - altrimenti, incrementa il contatore.
- Dopo aver incrementato il contatore, il bot legge il valore del contatore buffer e, se la soglia è stata raggiunta:
  - assegna il ruolo Cazzaro all'afler;
  - azzera il contatore;
  - ripristina il timestamp.

Il ruolo viene prolungato e rimosso allo stesso modo del ruolo 🟩**Oratore**, e le soglie sono indipendenti. La configurazione attuale prevede:
- Messaggi da inviare: 100
- Finestra di tempo: 7 giorni
- Durata del ruolo: 7 giorni

Il ruolo attualmente ha solo scopo estetico e - al contrario del ruolo 🟩**Oratore** - non consente di ottenere alcun privilegio aggiuntivo.

A parte il colore viola.
