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

![CSS view animation](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/44515990-b91b-4d78-8a61-776edd5ce263)

Wat ook wel interessant is is dat we de `linear` attribute gebruiken, bij scroll-driven animations kan een `ease` heel erg met de snelheid van de animatie spelen, dit kan rare vertoningen veroorzaken als een gebruiker bijvoorbeeld te snel scrollt en dan heel langzaam.

## PokeAPI
Sanne vertelde mij doe lekker gek, en ik kwam plots een Pokemon API tegen, ik kwam er achter dat de PokeAPI geen private key heeft en publiek gebruikt kan worden, perfect, NodeJS geen back end dus.
Het idee was om een kleine pokedex widget te maken op mijn site die dus externe data kan ophalen van een API.
Na een beetje research te doen en deze tutorial te volgen kwam ik op dit resultaat:
https://www.youtube.com/watch?v=T-VQUKeSU1w&t=1413s

![fetchen](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/fea1a72c-f8d7-4ba2-a82d-bbdcdcae0fe4)

![Zoeken](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/10e15989-6b4d-47fe-8613-94d3015e7a7b)

![display](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/2b7609e7-8e67-466c-aa60-401e9fb98121)


# Dag 6 (maandag)
## Connect Form

In het ontwerp zit een contact/connect form en die moest ik dus gaan nabouwen.
Ik heb deze template van W3 schools gepakt als inspiratiebron: https://www.w3schools.com/howto/howto_css_contact_form.asp

In de forms zit een dropdown menu, om deze een placeholder te geven moest ik een extra optie toevoegen die `disabled` is.
Wat ook nieuw was is dat ik de textarea en option voor het eerst ging stylen.

Zo heb ik dit als resultaat:

![form](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/bce70244-d6b1-438c-b00c-04238a3d87dc)


## Styling changes
Zo zag de site uit zonder de gradient backdrops

![styling missing](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/c20332f5-dd83-4719-a7f4-114102733862)

Om deze gradients toe te voegen heb ik gekozen voor een div, deze div's zet ik in de sectie onderin en ik geef de sectie de attribute `overflow: hidden` zodat de gradients een soort clipping-mask effect hebben.

![gradient CSS](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/967d404a-9eab-4ab8-9a17-747d4fa075e0)
![gradient HTML](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/de951992-c386-4518-b8f2-b65fb880cc4d)

zo ziet de site er dus uit met de background gradients:

![added gradients](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/827da1be-4be8-402e-a18c-4598ff4f9b8c)


# Dag 7 (dinsdag)
## Responsivity (hamburger)
Ik ging vandaag te werk aan een hamburger menu, nu heb ik het kunnen fixen met een class `.active` toe te voegen:

![Hamburger menu](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/2bae92b0-41d8-4824-a775-ab2dd037208f)

![afbeelding](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/c50aa2e8-fa73-4815-9065-a4e5d24bbbf5)

Verder is er ook een media-query gebruikt om het hamburger icoontje op minimaal: 1024px width te verbergen

![afbeelding](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/1b867720-514e-448e-a889-b31b59c6f5c8)

## Team Data structuur veranderen

Ik ging vandaag te werk met de team website, we hebben samen met mijn groepje iedereen dezelfde json data laten invullen:

![data.json](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/54f02e49-28e6-41aa-8e39-bd5bd9a18b47)

## PokeAPI verbetering

![afbeelding](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/8a2b8835-2330-44ec-882a-b7018eab00d2)
![afbeelding](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/609cbab7-b1ff-47ea-a066-bfa516b89ba2)


De Data heeft een iets betere styling, de data kwam ook aan in decimeters.
Ik heb dit simpelweg in de string een 0 toegevoegd en de woorden cm:
Hetzelfde geld voor gewicht maar dan met 2x 0 er achter te voegen en als unit gram te schrijven.

![pokemon verbetering](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/03ab8b9e-b7da-44a8-a9d2-c68b6340346a)


# Dag 8 (woensdag)
## Responsivity
Ik heb aan Sanne advies gevraagd over of ik flex of grid moet gebruiken voor mijn styling realisatie, hij vertelde mij dat mijn mockup simpelweg te doen was met grid. We hebben samen een schetsje gemaakt en de logica uitgetekend.
Hier heb ik voor het eerst echt `grid-column: span X` leren gebruiken en ook verticaal simpel kunnen stylen met `grid-row: span X`. Voorheen deed ik dit altijd met Flex en flex grow, grid was veel simpeler.

![grid sketch](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/31d852bf-b527-4250-9378-3ed1678c8385)

Grid applied:
![grid realisatie](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/2c6aa05c-1334-4e34-b839-5b238523f943)


Ook heeft Sanne mij wijzer gemaakt en een probleem die ik vaak tegenkwam gefixt, namelijk als ik een padding op de navbar plaats, dat hij niet evendik is met procenten als bijvoorbeeld een section. Dit kan dus met `box-sizing: border-box`worden gefixt, dan telt hij de padding mee.

![border-box sketch](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/efb1f120-3e9e-4525-890a-a7f8fbf2da08)

![showing error](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/12d72765-bd3e-4412-a94e-e7392e5e365e)
![showing fix](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/803e8bfc-1a3b-42be-a976-71fb6add6b64)


Verder heb ik de website responsive gemaakt met wat media queries.

# Reflectie
Ik ben zeker wat comfortabeler geworden met het fetchen van API's. Ook vond ik het leuk om het design te maken en te realiseren, het geeft je tijdens de webrealisatie echt een diepere kijk in hoe dingen gemaakt worden. In Figma gebruikte ik bijvoorbeeld Clipping masks voor de gradients drops, voor web heb ik de logica anders moeten benaderen en de section een overflow:hidden moeten geven. Ook had ik weer eventjes NodeJS aangeraakt en ben ik een stuk meer up-to-date door de gastlessen en self-research.

![ufuk approves](https://github.com/h1bba/web-app-from-scratch-2324/assets/60386159/2d4f3739-adaf-4231-9da4-4712419d2cba)
Ufuk Approves 👍 

# Bronnen
* Quotable: https://docs.quotable.io/docs/api/ZG9jOjQ2NDA2-introduction
* PokeAPI V2: https://www.youtube.com/watch?v=T-VQUKeSU1w&t=1413s
* W3schools form: https://www.w3schools.com/html/html_forms.asp
* Scroll-driven animation: https://www.youtube.com/watch?v=UmzFk68Bwdk&t=1442s
* Placeholder in select: https://www.w3docs.com/snippets/css/how-to-create-a-placeholder-for-an-html5-select-box-by-using-only-html-and-css.html#:~:text=Select%20box%20with%20a%20placeholder,-Choose%20a%20drink&text=First%2C%20you%20need%20to%20create,is%20like%20a%20placeholder%20field

