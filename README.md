# Export delle carte fedeltà da Klarna

Scarica tutte le tue carte fedeltà dall'app Klarna (ex Stocard) in un file
`klarna_cards.json`, da usare dove vuoi: per esempio in un'app tua che mostra i
codici a barre in cassa.

Klarna non ha un pulsante di export. Questo script legge le carte dalla versione
web di Klarna, dal tuo browser, con il tuo login.

## Cosa serve

- Un account Klarna con cui entrare su <https://app.klarna.com>
- Un browser da computer (Chrome, Edge o Firefox)

Il telefono non serve.

## Come si usa

1. Apri <https://app.klarna.com> ed entra con il tuo account.
2. Premi **F12** e apri la scheda **Console**.
3. Copia tutto il contenuto di [`export_klarna.js`](export_klarna.js), incollalo
   nella console e premi Invio. Se il browser lo chiede, prima scrivi
   `allow pasting` e premi Invio.
4. Il browser scarica `klarna_cards.json` nella cartella Download. In console
   compare quante carte sono state salvate.

Se compare un errore HTTP, ricarica la pagina, controlla di essere ancora
collegato e riprova.

## Cosa contiene il file

Un elenco di carte. Per ognuna:

```json
{"name": "Makro", "number": "12345678901", "barcode_format": "ITF", "barcode_value": "1234567890100000000000"}
```

- `name`: il nome della carta come appare in Klarna.
- `number`: il numero stampato sulla carta.
- `barcode_format`: il tipo di codice a barre, per esempio `EAN_13`, `CODE_128`,
  `ITF` o `QR_CODE`.
- `barcode_value`: cosa contiene il codice a barre. C'è solo quando è diverso dal
  numero.

Numero e codice a barre sono diversi più spesso di quanto si pensi: un prefisso in
più, un codice più lungo del numero, un indirizzo web dentro un QR. Per mostrare
la carta in cassa, disegna il codice da `barcode_value` se c'è, altrimenti da
`number`.

Il saldo punti non c'è.

## Come funziona

La versione web di Klarna chiama
`GET /<mercato>/api/loyalty_cards_bff/v1/loyalty-content` con
`Authorization: Bearer <token>`. Lo script prende il token e il mercato (IT, BE,
…) dal `localStorage` della pagina, fa questa sola richiesta e salva la risposta
semplificata in un file. Non contatta nessun altro sito: il token e le carte non
escono dal tuo browser.

## Limiti e rischi

- È un'API interna di Klarna, non pubblica. Può cambiare o smettere di funzionare
  in qualsiasi momento, e il suo uso potrebbe non essere previsto dai termini di
  Klarna.
- Incolla nella console solo codice che hai letto. Questo script è corto
  apposta, per poterlo controllare.

## Privacy

`klarna_cards.json` contiene i numeri delle tue carte. Il `.gitignore` esclude
tutti i file JSON, così non finiscono su GitHub per sbaglio. Non condividerlo e
conservalo in un posto sicuro.

## Origine

Derivato da [carroarmato0/klarna2google](https://github.com/carroarmato0/klarna2google),
che oltre all'export aggiunge le carte a Google Wallet. Qui è rimasto solo
l'export.
