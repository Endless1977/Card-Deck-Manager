# Kaartkluis — Card Deck Manager

Sorteer, indexeer en waardeer je verzamelkaarten (Pokémon, Magic: The Gathering, Yu-Gi-Oh! en meer) in één futuristische interface.

**Spelen/gebruiken:** https://endless1977.github.io/Card-Deck-Manager/

## Functies
- **Startscherm**: kies welke decks je verzamelt, zodat de app overzichtelijk blijft. Later kun je via *Instellingen* decks toevoegen of weghalen.
- **Automatische kaartdata en prijzen** (geen API-sleutel nodig):
  - Pokémon: [TCGdex](https://tcgdex.dev) (Cardmarket-prijzen + 30/7/1-daagse trend), met [pokemontcg.io](https://pokemontcg.io) als fallback
  - Magic: [Scryfall](https://scryfall.com) (Cardmarket EUR, foil, TCGplayer $)
  - Yu-Gi-Oh!: [YGOPRODeck](https://ygoprodeck.com) (Cardmarket, TCGplayer, eBay)
  - Lorcana, One Piece, Flesh and Blood, sportkaarten, overig: handmatig met eigen foto en waarde
- **Filteren** op categorie, type/kleur/attribuut, zeldzaamheid en set; sorteren op waarde, naam, set enz.
- **Scan & Verify**: camera of foto-upload → OCR leest de kaartnaam (Tesseract.js) → kies de juiste druk → **echtheidsmeter** in procenten.
- **Telefoon/tablet als scanner**: klik op 📱 in *Scan & Verify*, scan de QR-code met je telefoon of tablet. Die wordt een draadloze scanner: foto maken, juiste kaart aantikken, toevoegen. Verbinding via WebRTC (PeerJS), dus geen eigen server nodig.
- **Waarde Check**: alle prijzen verversen, prijsvariant per kaart kiezen (normaal/holo/foil), stijgers en dalers.
- **Statistieken**: verdeling, waarde per type en set, top 10, collectiewaarde in de tijd.
- Gegevens worden lokaal in je browser bewaard (localStorage); export/import als JSON-back-up.

## Echtheidsmeter
De score combineert: kleurprofiel en layout van je scan vergeleken met de officiële afbeelding, drukscherpte, of de naam overeenkomt, plus je eigen handmatige checks (lichttest, textuur, lettertype, achterkant, dikte). Het is een **indicatie**, geen garantie.

Eén bestand: `index.html`. Geen build nodig.
