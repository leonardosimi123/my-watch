# My Watch

Prototipo PWA locale per iPhone.

## Contenuto
- Home, libreria, statistiche e impostazioni
- Archivio di film, serie, anime
- Episodi per stagione in colonne
- Registrazione delle visioni e richiesta di valutazione episodio
- Voti da 1.0 a 10.0 con una cifra decimale
- Colori: rosso <4.0, giallo da 4.0 a <6.0, verde da 6.0 a 8.5, celeste >8.5
- Backup JSON esportabile e importabile
- Interfaccia responsive e manifest/service worker PWA

## Installazione su iPhone
Una PWA richiede un indirizzo HTTPS. Carica i file di questa cartella su un hosting statico HTTPS (ad esempio GitHub Pages o un hosting statico equivalente), apri l'indirizzo in Safari e scegli Condividi > Aggiungi alla schermata Home.

## Limiti reali delle integrazioni
Questa versione non traccia automaticamente la riproduzione dentro Netflix, Prime Video o Sky Go. iOS non consente a un normale sito di leggere l'attività interna di altre app. Per un'integrazione servono API ufficiali, esportazioni dei dati o flussi di importazione supportati. Non chiedere né memorizzare password delle piattaforme.

## Dati
I dati sono salvati nel localStorage del browser sul dispositivo. Esporta periodicamente un backup da Impostazioni: i dati locali del browser possono essere cancellati dal sistema o dall'utente.
