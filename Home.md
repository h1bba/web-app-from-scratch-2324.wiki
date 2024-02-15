Procesverslag

# Dag 1 (maandag)
## Introductie
Maandag was de introductie dag van de minor. Tijdens de eerste 10 minuten kwam er een uitdaging van de docenten naar voren. Iedereen moest in een rij staan en er werden 3 personen, waarvan ik 1 was, gevraagd of we de namen van iedereen op alfabetische volgorde konden sorteren.
Een beetje dit idee dus:

![Sorting](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/ff659857-f428-4c8b-a430-7334b93683b2)


## Team vorming
Na deze opdracht moesten we teams vormen, ik heb er voor gekozen om met **Ali**, **Sena Nur**, **Fayaaz **en **Niels** een groep te vormen.

![Ufuk](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/08df3321-3bd3-4a1c-b3bd-b2255c47c591)
![Ali](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/f3381127-f4a7-4ca6-b205-3e4174b69556)
![Niels](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/6d5213e6-b994-4228-a93b-fab5b0aa15f7)
![Fayaaz](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/d015b011-bed7-47ac-af54-aa8417ae0474)
![Sena](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/7291c62e-7ed8-4d9a-915a-94fd4a9e2afc)


## Opdracht uitleg
De opdracht werd uitgelegd met de benodigdheden en deadline data.
We moeten een **Individuele **site maken en een **Team **site, de Team site moet data gefetched krijgen vanuit de individuele site data.
Ook moet er voor de individuele website gebruik gemaakt worden van API, moet de site responsive en moet het gedocumenteerd worden, ook wordt er gelet op semantisch coderen.

![requirements](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/28ff1e30-3829-4808-97f3-86140d2297a1)

# Dag 2 (dinsdag)
## Schets & concept

### Individueel
Na een gesprek met Bas voeren kwam ik er achter dat dit een goede moment was om een portfolio site te bouwen voor mijzelf.
Nu had ik al een gedeelte voordat de minor begon gemaakt, maar heb ik het ontwerp responsive moeten maken en wat content moeten veranderen zodat het aan de eisen voldoet.

![Figma](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/7a6ca68e-fc4e-40e6-834f-df4a0ee61a46)
Mijn Figma project: https://www.figma.com/file/jXD7koEUqo92O5C1Ivl2W9/Hibba?type=design&node-id=0%3A1&mode=design&t=Gf98nHslRtCEP3FF-1

### Team
Na een beetje brainstormen met mijn team kwamen we op het idee om het thema kaarten te kiezen, het idee was dat ieder zn eigen kaart kreeg en als je er over hovert of klikt, dat de kaart omdraait en je nieuwe data ziet.

![Team schets 1](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/7eb32e04-74ae-4024-bfc1-67ea1a61e003)
![Team schets 2](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/484ca9d9-16ea-4f49-ad8b-9c1386166ba8)

Dit was het idee eerst, later hebben we dit weer veranderd.

# Dag 3 (woensdag)
## start HTML
Woensdag heb ik de structuur gemaakt en een begin aan de HTML

![afbeelding](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/bf32de18-78b0-4882-be62-da26dfe5ab93)

Ik heb op woensdag ook een les gevolgd van Bas,
In deze les legde hij uit hoe je een NodeJS server kan opzetten, OAuth kan connecten, de spotify API gebruiken en hoe je het kan uploaden op render.com.

Ik kreeg ook een schets mee van Marten nadat ik vroeg hoe de logica er uithoort te zien.
Voorheen hadden wij alles in een NodeJS project gedumpt en was alle front & back end in dezelfde repo, dit keer verwachtten de docenten om de NodeJS server echt alleen als back end voor de data te gebruiken.

![NodeJS](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/db359bb6-f27b-4535-bcea-ea867bb8a1ca)

Er werd vertelt dat een NodeJS server niet verplicht is, we hadden samen met de team het idee om onze spotify playlist op de team site te weergeven. Toen was mijn Individuele UX design nog dit:

![spotify sketch](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/fa9f70e2-57ad-4076-94d1-76c18237fe92)


# Dag 4 (donderdag)
## Research API
Ik begon mijn research over API's die ik kon gebruiken, maar al snel merkte ik dat het werktempo hoog ligt en dat ik in tijdsnood zou raken als ik een Node server zou opzetten.

### Quote api

Ik begon met iets simpelers:

![quote api](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/9e983f95-5f2b-4907-85ca-e23e450ab945)

Met deze api kon ik een random quote krijgen die ik in de Quote container wilde doen, maar al snel vond ik het een te simpel idee en had ik het weer verwijderd.

### Private keys

Ik ging verder met het researchen van SpotifyAPI en merkte dat bij bijna alle API's die ik zie je een private key nodig hebt, deze kunnen we niet verstoppen in vanilla JavaScript, ik begon gefrustreerd te raken en ging kijken naar de Rijksmuseum API, die ook een private key nodig had.

Na een kort gesprekje met Sanne zei hij doe lekker gek, wat bij mij bleef hangen.

## Data fetching lokale JSON

Om eerst data te fetchen ging ik te werk met lokale JSON bestanden.

![Lokale data](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/9e018c1b-59f3-42d1-aa09-1d96f9887d0a)

### Duizendpoot section
Ik gebruikte deze data om de Meet me/duizendpoot sectie te vullen met mijn naam, leeftijd en stad.

![SS 1 old code](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/a5d28f93-e218-452e-8cb1-07bb0aac3cf2)

### Code verbetering
Ik keek opnieuw naar de code en merkte dat de text de H2 als parent element gebruikten inplaats van de H2 zelf te vullen.

![SS 1 old Web](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/dfc987f9-82fa-4832-b4de-c7c21c75fc75)

![SS 1 New code](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/0f3b758b-1341-43df-a205-3d7ae920292f)

Ik heb het kunnen fixen door de document.createElement weg te halen en de code in te korten.

![SS 1 New Web](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/521e6bf7-0480-4ebe-b840-02935770af71)

### Tools Section

Na een beetje op internet kijken kwam ik er achter dat er niemand een api of presets met de software naam en logo van beroemde design/codeer programmas/talen, dus ik heb mijn eigen "toolset" gemaakt die ik in de site laad. Dit is dus een lokale skills.json bestand, de images upload ik op ImgBB(https://nl.imgbb.com/), een gratis public image hosting platform.

![skills.json](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/26e61345-f15f-41bb-8416-e9c725e04f28)

![code skills.json](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/f1521c1b-b59a-4e51-80ff-9da1fb3ae127)

Ik heb notities toegevoegd die elke regel inprincipe uitlegt.

# Dag 5 (vrijdag)
## Scroll view animation
### Gesprek met Sanne
Ik had een gesprek met Sanne waar hij mij informeerde dat je nu scroll-driven animaties kan toevoegen in css. Ik was eigenlijk meteen geïnteresseerd omdat ik hiervoor een website met Framer-Motion had gemaakt en het eindelijk een stuk simpeler kon.

Ik ging naar youtube toe waar ik een tutorial vond die uitstekend alles uitlegde:
https://www.youtube.com/watch?v=UmzFk68Bwdk&t=1441s

Voorheen gebruikten wij:
`animation-timeline: scroll();`
Wat dit betekent is dat de hele pagina wordt bekeken, en dan kan je animaties toevoegen op bepaalde posities in de scrollpositie.

Wat er nu verander is is dat we
`animation-timeline: view();`
kunnen gebruiken, wat dit inhoud is dat niet de hele pagina maar de viewport wordt bekeken. Dat houdt in dat we scroll-driven animaties kunnen maken. Hiervoor was het slechts play en stop, maar niet "staggered" op bepaalde posities.

Ook is er een range attribute
`animation-range`
of
`animation-range-start`
`animation-range-end`

Hiermee kunnen we bepalen dat als een element bijvoorbeeld 100px van de bodem af is, dat de animatie wordt aangeroepen. Ook kunnen we met de range-end dus animaties ook manipuleren om eerder klaar te zijn, bijvoorbeeld op 50% van het schermhoogte.

Ik heb dit gebruikt voor de section reveal animatie.
![CSS keyframe animation](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/a420a160-4d9b-4955-a2ed-1eba061d1046)




## PokeAPI

# Dag 6 (maandag)
## Connect Form
## Styling changes

# Dag 7 (dinsdag)
## Responsivity (hamburger)
## Team Data structuur veranderen
## PokeAPI verbetering

# Dag 8 (woensdag)
## Responsivity
## Documentatie
# Dag 9 (donderdag)
## Documentatie

# Bronnen