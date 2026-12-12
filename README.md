# Corredino

App web condivisa per registrare le cose già comprate o ricevute per una bambina, divise per categorie, sottocategorie, età/taglia e quantità.

## Funzioni

- Categorie predefinite: abbigliamento, nanna, passeggio e viaggio, igiene e cambio, alimentazione, casa e sicurezza, giochi e libri, mamma e ospedale, altro
- Abbigliamento diviso per età: 0-1, 1-3, 3-6, 6-9, 9-12 mesi e oltre
- Quantità già avuta e quantità desiderata
- Stato: da comprare, già comprato, ricevuto in regalo, prenotato
- Ricerca e filtri per categoria, età/taglia e stato
- Lista condivisa in tempo reale con la famiglia
- Invito familiare: vede la lista e prenota regali
- Invito redattore: può aggiungere e modificare oggetti
- Export CSV, backup JSON ed elenco delle cose ancora utili

## Architettura

- Frontend statico pubblicabile su GitHub Pages
- Firebase Authentication anonima: nessun account o password per i familiari
- Cloud Firestore per la sincronizzazione
- `firestore.rules` per limitare lettura e modifiche ai membri invitati
- La configurazione web Firebase in `config.js` identifica il progetto; non è una chiave privata

Finché `config.js` contiene i valori `INSERISCI_...`, l'app funziona in modalità demo locale.

## Configurazione Firebase

1. Creare un progetto Firebase gratuito.
2. Aggiungere un'app Web e copiare la configurazione in `config.js`.
3. In Authentication, abilitare **Anonymous**.
4. Creare Cloud Firestore.
5. Incollare il contenuto di `firestore.rules` nelle regole Firestore e pubblicarle.
6. Pubblicare il frontend su GitHub Pages.
7. Aprire l'app, creare la lista e condividere gli inviti dalla sezione **Famiglia**.

Non inserire mai nel repository chiavi private, service account o password.
