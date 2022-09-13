Il ruolo 🟩**Oratore** permette di partecipare alle discussioni su **#politica-interna** e votare le proposte nel canale **#proposte**.<br>L'assegnamento di tale ruolo è affidato al bot del server ed è attualmente impostato come segue:
- I canali considerati sono i canali di discussione;
- Si tiene conto di quanti messaggi sono stati mandati, giorno per giorno.
- Il bot, una volta al giorno, controlla il conteggio dei messaggi mandati da ogni AFL: se tale conteggio è maggiore o uguale a 100, il bot:
  - resetta il conteggio dei messaggi dell'AFL;
  - gli assegna il ruolo 🟩**Oratore**;
  - imposta la data di scadenza del ruolo alla settimana successiva.
- Se il conteggio è inferiore a 100, vengono resettati i messaggi dello stesso giorno della settimana precedente (se oggi è lunedì, i messaggi annullati saranno quelli del lunedì precedente, e così via).

Il ruolo viene prolungato se vengono scritti altri 100 (o più) messaggi entro una settimana dal ricevimento del ruolo.