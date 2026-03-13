🛒 Weekmenu Planner
Een automatische boodschappen-agent die wekelijks je weekmenu samenstelt en boodschappen regelt — gebaseerd op jouw wensen, budget en beschikbare dagen.
---
📖 Hoe werkt het?
Vul het webformulier in met je wensen voor de week
De data wordt via een webhook naar Make gestuurd
Google Gemini AI genereert een weekmenu + boodschappenlijst
Je ontvangt een overzicht per e-mail
De boodschappen worden automatisch besteld via Picnic
```
[HTML Formulier] → [Make Webhook] → [Gemini AI] → [Gmail] → [Picnic API]
```
---
🗂️ Projectstructuur
```
boodschappen-formulier/
├── index.html        # Het weekformulier (gehost via GitHub Pages)
└── README.md         # Deze pagina
```
---
⚙️ Installatie & gebruik
1. Repository instellen
```bash
# Clone de repository
git clone https://github.com/jouw-gebruikersnaam/boodschappen-formulier.git
cd boodschappen-formulier
```
2. GitHub Pages activeren
Ga naar je repository op GitHub
Klik op Settings → Pages
Onder Branch selecteer je main → map (root)
Klik op Save
Je formulier is nu live op:
`https://jouw-gebruikersnaam.github.io/boodschappen-formulier`
3. Webhook URL instellen
Open `index.html` en vervang de webhook URL op regel ~220:
```javascript
const WEBHOOK_URL = 'https://hook.eu1.make.com/JOUW_WEBHOOK_URL_HIER';
```
Vervang `JOUW_WEBHOOK_URL_HIER` met de webhook URL uit Make.
---
🔧 Vereisten & toolstack
Onderdeel	Tool	Kosten
Formulier	GitHub Pages	Gratis
Automatisering	Make (gratis tier)	Gratis
AI	Google Gemini API	Gratis
E-mail	Gmail via Make	Gratis
Supermarkt	Picnic (inofficiële API)	Gratis
---
📋 Formuliervelden
Het formulier verzamelt de volgende gegevens:
Aantal personen — hoeveel mensen eten er mee
Dieetwensen — vegetarisch, veganistisch, glutenvrij, etc.
Allergieën — extra wensen of uitsluitingen
Beschikbare dagen — welke dagen er gekookt wordt
Bijzonderheden per dag — bijv. "snel recept" of "geen vlees"
Weekbudget — maximaal te besteden bedrag in euro's
Bereidingstijd — maximale kooktijd per recept
Bezorgdag & tijdslot — wanneer de boodschappen bezorgd worden
E-mailadres — voor het ontvangen van het weekoverzicht
---
🔄 Make flow opzet
De automatisering in Make bestaat uit de volgende stappen:
Webhooks → Custom Webhook — vangt formulierdata op
Tools → Set Multiple Variables — verwerkt en mapt de data
Google Gemini → Generate Content — genereert weekmenu + boodschappenlijst als JSON
Tools → Parse JSON — verwerkt de AI response
Gmail → Send an Email — stuurt weekoverzicht naar gebruiker
HTTP → Make a Request — plaatst bestelling via Picnic API
---
📦 Gemini API instellen
Ga naar aistudio.google.com
Klik op Get API key → Create API key
Kopieer de key en voeg hem toe aan Make via Add a connection
Gebruik model: `gemini-2.0-flash`
---
🛵 Picnic API
De Picnic koppeling maakt gebruik van de community-gedreven Python library:
```bash
pip install python-picnic-api
```
Het script wordt gehost op PythonAnywhere (gratis) en aangeroepen via een HTTP request vanuit Make.
> ⚠️ Picnic heeft geen officiële publieke API. Gebruik op eigen risico.
---
📧 E-mail voorbeeld
Het weekoverzicht dat je ontvangt bevat:
Een weekmenu per dag met recept en bereidingstijd
Een gesorteerde boodschappenlijst per categorie
De geschatte totaalkosten
---
🛡️ Privacy
Er worden geen gegevens opgeslagen in deze repository
Alle data wordt verwerkt via Make en Google Gemini
Je e-mailadres wordt uitsluitend gebruikt voor het versturen van het weekoverzicht
---
📄 Licentie
MIT License — vrij te gebruiken en aan te passen.
---
🙋 Vragen of problemen?
Open een GitHub Issue of pas de code zelf aan naar wens.
