# Workshop webmention

Vandaag bouw je een eigen webpagina die met andere websites praat via **webmentions**.

Een webmention is een soort **@-tag voor het hele web**. Je tagt geen persoon, maar een pagina op een andere website. Zet jij op je pagina een link naar iemand anders, dan stuur je die site een melding. De andere site komt dan zelf kijken of dat klopt, en toont je reactie onder zijn pagina.

## Voorbereiding

Je pagina moet **publiek op het internet** staan. De ontvanger van je webmention komt namelijk zelf je pagina bekijken om te controleren of je link er echt staat. Een pagina op `localhost` bestaat alleen op jouw laptop, daar kan niemand anders bij. Daarom gebruik je een tijdelijke **Cloudflare-tunnel**: die geeft je pagina een publiek adres, zonder account en zonder domeinnaam.

### Stap 1: cloudflared installeren

**Windows** (PowerShell):

```powershell
winget install --id Cloudflare.cloudflared
```

Sluit PowerShell daarna en open het opnieuw.

**macOS:**

```bash
brew install cloudflared
```

**Linux:** download het pakket voor jouw systeem van de releasepagina van `cloudflared` op GitHub.

Controleer of het gelukt is:

```bash
cloudflared --version
```

### Stap 2: je naam invullen

Open `index.html` en vervang `VOORNAAM` door je eigen voornaam.

### Stap 3: je pagina starten

Open een terminal **in de map `workshop`** en start een kleine webserver:

```bash
python -m http.server 8080
```

Open `http://localhost:8080` in je browser. Je ziet je pagina.

**Laat deze terminal voor de rest van de workshop openstaan.**

### Stap 4: je pagina publiek maken

Open een **tweede** terminal en start de tunnel:

```bash
cloudflared tunnel --url http://localhost:8080
```

Na een paar seconden verschijnt er een kader met een adres zoals:

```
https://agencies-blast-clause-informational.trycloudflare.com/
```

Dat is **jouw publiek adres** voor de rest van de workshop, zolang de terminal openstaat.

**Laat ook deze terminal openstaan.**

> **Belangrijk**
> - Sluit de twee terminals niet tot het einde van de workshop. Herstart je de tunnel, dan krijg je een **nieuw adres**, en zijn de reacties op je oude adres niet meer te zien op je pagina.
> - Gebruik altijd het adres **zonder** `index.html` erachter: `https://….trycloudflare.com/`.

## Zo verstuur je een webmention

Een webmention versturen is een simpel formulier met twee velden:

| Veld | Betekenis |
|---|---|
| `source` | **jouw** pagina, de pagina mét de link |
| `target` | de pagina **waarnaar** je linkt |

Je stuurt dat naar de **brievenbus** (het endpoint) van de andere site. Welke brievenbus dat is, zoek je op de pagina van de andere site.

**macOS / Linux:**

```bash
curl -i -X POST BRIEVENBUS \
  -d source=JOUW-SOURCE \
  -d target=JOUW-TARGET
```

**Windows PowerShell** (let op: `curl.exe`, en alles op één regel):

```powershell
curl.exe -i -X POST BRIEVENBUS -d "source=JOUW-SOURCE" -d "target=JOUW-TARGET"
```

### Wat krijg je terug?

`201` betekent: *"ontvangen, ik ga het controleren"*. In het antwoord staat een `Location`. Open die link om te zien hoe het ermee staat:

| Status | Betekenis |
|---|---|
| `queued` | ontvangen, wordt gecontroleerd |
| `zichtbaar` | gecontroleerd en zichtbaar op de pagina |
| `invalid` | afgewezen; bij `error` staat waarom |
| `deleted` | was zichtbaar, maar je pagina of je link is weg |

Krijg je meteen `400` terug? Lees dan goed wat de server zegt.

> **Iets aangepast?** Stuur dan dezelfde webmention opnieuw. De ontvanger haalt je pagina opnieuw op en werkt je reactie bij.

## Opdracht 1: hallo muur

1. Zoek de **brievenbus** van de muur. Open [workshop.mrlodens.dev](https://workshop.mrlodens.dev/), bekijk de paginabron (**Ctrl+U**) en zoek naar `webmention`.
2. Zet in je `index.html` een link naar de muur.
3. Stuur je eerste webmention naar die brievenbus.

**Denk na:** wat is je source? Wat is je target?

Kijk op de muur. Binnen 15 seconden verschijnt daar een **vermelding**.

**Vraag:** welke naam staat er bij je vermelding? Waarom?

## Opdracht 2: wie ben je?

De muur weet nog niet wie je bent: hij toont het rare tunneladres als naam. Dat verander je met **microformats**: afgesproken CSS-klassen die een computer kan lezen.

1. Zet een foto van jezelf (of een avatar) in de map `workshop`.
2. Zorg dat je `index.html` vertelt **wie je bent**: je naam en je foto.
3. Stuur dezelfde webmention als in opdracht 1 opnieuw.

**Hint:** welke klasse beschrijft een **persoon**? Welke een **naam**? Welke een **foto**? Kijk in de [spiekbrief](#spiekbrief-microformats).

**Gelukt als:** de muur je naam en foto toont in plaats van het tunneladres.

## Opdracht 3: alle soorten reacties

Een link kan verschillende dingen betekenen: een vermelding, een antwoord, een like, een repost. Dat geef je aan met microformats.

Elke soort heeft een **eigen bestand**. Waarom zou dat nodig zijn? *(Tip: de server bewaart per combinatie van source en target maar één reactie.)*

| | Bestand | Wat moet er op de muur verschijnen? |
|---|---|---|
| 3a | `post.html` | bij de reacties: *"vermeldde dit"* + je tekst + een datum |
| 3b | `antwoord.html` | bij de reacties: *"antwoordde"* + je tekst |
| 3c | `like.html` | je foto bij de vind-ik-leuks |
| 3d | `repost.html` | je foto bij de reposts |

Per bestand:

1. Schrijf de HTML. In het bestand staat in commentaar wat er moet komen.
2. Stuur een webmention met **dat bestand** als source.
3. Controleer de statuslink en de muur. Klopt het niet? Pas aan en stuur opnieuw.

**Gelukt als:** je vier keer op de muur staat, telkens als een andere soort reactie.

## Opdracht 4: reageren op elkaar

Nu reageer je niet op de muur, maar op de pagina van een medestudent.

> **Waar verschijnt een webmention?** Altijd op de pagina waarnaar ze gestuurd is (de *target*). Stuur jij iets naar de pagina van heilige Bart, dan verschijnt het **onder de pagina van heilige Bart**, niet op de muur en niet op jouw pagina.

### 4a. Zoek een partner

Wissel je tunneladres uit met je buur.

### 4b. Zoek de brievenbus

Voor je iets stuurt: zoek uit **waar** je buur zijn webmentions ontvangt. Welk adres vind je in zijn paginabron?

Zo werkt het ook in het echt: elke website kan een andere brievenbus hebben, en de afzender moet die eerst opzoeken.

### 4c. Stuur je buur een antwoord

Gebruik `antwoord-buur.html`. Het lijkt op je antwoord aan de muur, maar er is iets anders.

**Denk na:** wat is nu je source? Wat is je target? Wat verandert er in je HTML?

Vraag je buur om zijn pagina te herladen. Staat je antwoord eronder?

### 4d. Meer reacties

- Like de pagina van je buur met `like-buur.html`.
- Reageer op de pagina's van nog twee andere studenten. (Je kan makkelijk op elkaar gaan reageren door gewoon op de links van de muur te klikken.)
- Wie heeft op het einde de meeste reacties onder zijn pagina?

## Opdracht 5: aanpassen en verwijderen

De ontvanger vertrouwt niet blind wat je stuurt: hij kijkt telkens zelf naar je pagina. Test dat:

1. **Aanpassen:** verander de tekst van je antwoord en stuur dezelfde webmention opnieuw. Wat gebeurt er op de muur?
2. **Verwijderen:** verwijder `like.html` uit je map en stuur nog eens een webmention voor die pagina. Wat gebeurt er met je like? Wat zegt de statuslink?
3. **Valsspelen:** stuur een webmention met `nep.html` als source en de muur als target. Wat zegt de statuslink? Waarom?

## Opdracht 6: Koekjes

Nu je webmentions helemaal onder de knie hebt, stuur een fysieke request naar Emile in het lokaal en vraag voor een gebakken koekje.
Maak een goede webmention in `koekjes.html` en doe een webmention naar https://workshop.mrlodens.dev/koekjes/.

## Extra uitdagingen

**A. Een gesprek over drie sites.** Met drie studenten: A antwoordt op de muur, B antwoordt op de pagina van A, C antwoordt op de pagina van B. Kun je het gesprek terugvolgen tot aan de muur?

**B. Waarom geen localhost?** Probeer een webmention te sturen met `http://localhost:8080/` als source. Wat zegt de statuslink? Waarom zou de server dat weigeren?

**C. Een bladwijzer.** Er bestaat nog een soort reactie: een bladwijzer. Zoek uit welke klasse daarbij hoort en krijg hem op de muur.

