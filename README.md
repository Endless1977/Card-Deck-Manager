# Kaartkluis — Card Deck Manager

Sorteer, indexeer en waardeer je verzamelkaarten (Pokémon, Magic: The Gathering, Yu-Gi-Oh! en meer) in één futuristische interface.

**Spelen/gebruiken:** https://endless1977.github.io/Card-Deck-Manager/

## Screenshots
> Gemaakt met **voorbeelddata**: verzonnen kaarten met eigen demo-afbeeldingen en fictieve prijzen. In de app zelf zie je de echte kaartafbeeldingen en actuele marktprijzen uit de databases.

![Home](screenshots/02-home.png)

| | |
|---|---|
| ![Start: kies je decks](screenshots/01-start-deckkeuze.png)<br>**Start** — kies welke decks je verzamelt | ![Mijn collectie](screenshots/03-collectie.png)<br>**Mijn collectie** — filteren, sorteren, 3 weergaven |
| ![Scan & Verify](screenshots/04-scan-echtheid.png)<br>**Scan & Verify** — kaart herkennen + echtheidsmeter | ![Waarde check](screenshots/05-waarde-check.png)<br>**Waarde check** — prijzen, varianten, stijgers/dalers |
| ![Statistieken](screenshots/06-statistieken.png)<br>**Statistieken** — verdeling, top 10, waarde in de tijd | ![Kaartdetail](screenshots/07-kaart-detail.png)<br>**Kaartdetail** — aantal, conditie, prijs verversen |
| ![Telefoon koppelen](screenshots/08-telefoon-koppelen.png)<br>**Telefoon koppelen** — QR-code scannen | <img src="screenshots/09-telefoon-scanner.png" width="300" alt="Telefoon als scanner"><br>**Telefoon als scanner** — scannen, kiezen, toevoegen |

## Functies
- **Startscherm**: kies welke decks je verzamelt, zodat de app overzichtelijk blijft. Later kun je via *Instellingen* decks toevoegen of weghalen.
- **Automatische kaartdata en prijzen** (geen API-sleutel nodig):
  - Pokémon: [TCGdex](https://tcgdex.dev) (Cardmarket-prijzen + 30/7/1-daagse trend), met [pokemontcg.io](https://pokemontcg.io) als fallback
  - Magic: [Scryfall](https://scryfall.com) (Cardmarket EUR, foil, TCGplayer $)
  - Yu-Gi-Oh!: [YGOPRODeck](https://ygoprodeck.com) (Cardmarket, TCGplayer, eBay)
  - Lorcana, One Piece, Flesh and Blood, sportkaarten, overig: handmatig met eigen foto en waarde
- **Filteren** op categorie, type/kleur/attribuut, zeldzaamheid en set; sorteren op waarde, naam, set enz.
- **Scan & Verify**: camera of foto-upload → OCR leest de kaartnaam (Tesseract.js) → kies de juiste druk → **echtheidsmeter** in procenten. Bij een geüploade foto zoekt de app zelf de kaart op de foto (automatisch bijsnijden).
- **Telefoon/tablet als scanner**: klik op 📱 in *Scan & Verify*, scan de QR-code met je telefoon of tablet. Die wordt een draadloze scanner: foto maken, juiste kaart aantikken, toevoegen. Verbinding via WebRTC (PeerJS), dus geen eigen server nodig.
- **Waarde Check**: alle prijzen verversen, prijsvariant per kaart kiezen (normaal/holo/foil), stijgers en dalers.
- **Statistieken**: verdeling, waarde per type en set, top 10, collectiewaarde in de tijd.
- Gegevens worden lokaal in je browser bewaard (localStorage); export/import als JSON-back-up.

## Echtheidsmeter
De score combineert: kleurprofiel en layout van je scan vergeleken met de officiële afbeelding, drukscherpte, of de naam overeenkomt, plus je eigen handmatige checks (lichttest, textuur, lettertype, achterkant, dikte). Het is een **indicatie**, geen garantie.

Eén bestand: `index.html`. Geen build nodig.
