# Privacybeleid

Dit beleid legt uit hoe **It Is Done** (de "App"), beheerd door **Ring** (een eenmanszaak, vertegenwoordigd door Yuseung Jang, "wij"), met je gegevens omgaat.

Ingangsdatum: **2026-12-23** (vorige versie: 2026-12-19)

## 1. Samenvatting

- De App heeft **geen registratie en geen inlog.** We verzamelen je e-mailadres, telefoonnummer, locatie, contacten of foto's niet. De naam die je in de App opgeeft, verlaat je apparaat nooit. Enige uitzondering: als je in een antwoord zelf een plek voor je naam typt, zoals ‘(mijn naam)’, zet de App je naam daar neer, en die scènetekst wordt verstuurd zoals beschreven in punt 1 hieronder.
- Je affirmatie, je naam, je scène, de audio van je scène en je dagelijkse gegevens worden **op je iPhone opgeslagen.** We bewaren geen kopie op een server. (Staat iCloud-reservekopie aan, dan zitten deze gegevens in je Apple-reservekopie.)
- Gegevens verlaten je apparaat in maar twee gevallen, en alleen als jij daarvoor kiest:
  1. **Je scène schrijven en met een stem horen.** Alleen als je op **Ja, lees hem voor** tikt: je antwoorden tijdens de onboarding (nooit je naam) gaan via onze relayserver naar de Claude API van Anthropic, die de vervolgvragen schrijft, je scène en de affirmatie van één zin die je elke dag zegt. Als je in je antwoorden andere mensen bij naam noemt, gaan die namen ook mee; een woord als ‘mama’ of ‘een vriendin’ werkt net zo goed. Daarna gaat de scènetekst naar Typecast, een spraakdienst van Neosapience, om de stem te maken. Hieronder betekent "scènetekst" de scène en de affirmatie. Tik je op **Niets versturen, ik schrijf zelf**, dan verlaat er niets je apparaat: je schrijft zelf een zin en kunt die met je eigen stem opnemen. Opnamen van je eigen stem die je in de App maakt (op dat moment of later) blijven op je iPhone en worden nooit geüpload. De App vraagt pas om toegang tot de microfoon als je voor het eerst een opname start, en je kunt de opname verwijderen in Instellingen. De ingesproken begeleiding die in de App zit, wordt alleen op je apparaat afgespeeld.
  2. **Reservekopieën die je exporteert.** Onder **Instellingen > Reservekopie exporteren / importeren** maakt een export één bestand met je scène, gegevens en audio, en het deelmenu stuurt het naar de plek die jij kiest (Bestanden, AirDrop, Mail enzovoort). Wij ontvangen dat bestand nooit.
- We gebruiken geen advertentie-SDK's en geen App Tracking Transparency, en we volgen je niet in apps of op websites van andere bedrijven.
- **Anonieme gebruiksgegevens en foutrapporten** worden **alleen verstuurd als je in de App op Sta toe tikt.** Weiger je, dan werken alle functies en aankopen precies hetzelfde.
- Anonieme gebruiksgegevens bevatten nooit wat je typt of de inhoud van je antwoorden tijdens de onboarding. Een paar gebeurtenissen bevatten alleen een ja/nee-waarde (bijvoorbeeld of een grijs voorbeeldwoord in je antwoord terecht is gekomen) of een lengtebereik (bijvoorbeeld hoe lang een herschreven scène is).

## 2. Welke gegevens we verwerken en waarom

| Categorie | Gegevens | Doel | Wanneer |
|---|---|---|---|
| Anonieme gebruiksgegevens | Een willekeurige anonieme ID; een vaste set gebeurtenissen (zoals de voortgang in de onboarding en het bekijken van het aankoopscherm) en hun waarden (zoals stapnummer, ja/nee-waarden, lengtebereiken, gekocht product, prijs en valuta); app-versie; apparaattype en besturingssysteemversie; taal; geschat land/stad op basis van het IP-adres | Zien waar mensen vastlopen en de App verbeteren | **Alleen met je toestemming** |
| Foutrapporten | Naam en melding van de fout (alleen de naam als de melding lang is of je invoer zou kunnen bevatten), plek in de code, app- en besturingssysteemversie | Crashes en fouten vinden en oplossen | **Alleen met je toestemming** |
| Aankoopstatus | Anonieme koper-ID; aankoop- en abonnementsgeschiedenis (product, periode, proefperiode, status van verlenging/opzegging); land van de store | Ontgrendelen wat je hebt gekocht en aankopen herstellen | Als je koopt of herstelt (los van de toestemmingsschakelaar) |
| Support-e-mail | Je e-mailadres en bericht, plus de app-versie en build, iOS-versie, apparaatmodel en taal die onderaan de e-mail worden toegevoegd | Je bericht beantwoorden | Als je ons mailt via Instellingen > Neem contact op |
| Scène schrijven | Je antwoorden tijdens de onboarding (waar je naar verlangt, wat je als eerste wilt doen als het zover is, de gevoelswoorden die je kiest, je eerste woorden als het gebeurt, je antwoorden op vervolgvragen en de persoon die het blijst zou zijn (zoals je diegene noemt, bijv. “Mama”) met de woorden die je hoort; nooit je naam), taal, een willekeurige apparaat-ID voor een daglimiet, je IP-adres | De vervolgvragen, je scène en je dagelijkse affirmatie van één zin schrijven | **Alleen als je het in de App toestaat**, terwijl je tijdens de onboarding antwoordt en wanneer je scène wordt gemaakt |
| Scènestem | Scènetekst, de taal ervan, een willekeurige apparaat-ID voor een daglimiet, je IP-adres | Je scène omzetten in een audiobestand dat op je apparaat wordt opgeslagen | **Alleen als je het in de App toestaat**, wanneer je scène voor het eerst wordt gemaakt of verandert |

- Betaalgegevens (zoals kaartnummers) worden door Apple verwerkt. Wij ontvangen ze nooit.
- Een reservekopie wordt op je apparaat gemaakt en gaat alleen naar waar jij hem heen stuurt, dus wij verwerken hem niet. Hij bevat je eigen woorden en audio; bewaar hem zoals je een persoonlijk document zou bewaren.
- We proberen je met deze gegevens niet persoonlijk te identificeren.

## 3. Dienstverleners en doorgifte naar het buitenland

We werken met de volgende dienstverleners. Elk van hen beschermt je gegevens volgens het eigen privacybeleid en contractuele afspraken (zoals een verwerkersovereenkomst).

| Ontvanger | Doel | Gegevens | Plaats · moment · manier | Bewaartermijn |
|---|---|---|---|---|
| PostHog, Inc. | Anonieme gebruiksgegevens en fouten opslaan en analyseren | Gebruiksgegevens en foutrapporten (sectie 2) | Verenigde Staten · terwijl je de App gebruikt · versleuteld via internet | Sectie 4 |
| RevenueCat, Inc. | Aankoopstatus controleren en herstellen | Aankoopstatus (sectie 2) | Verenigde Staten · als je koopt of herstelt · versleuteld via internet | Sectie 4 |
| Apple Inc. | Betalingen, verspreiding van de app, beoordelingsverzoek | Betaal- en abonnementsgegevens (gekoppeld aan je Apple Account) | Verenigde Staten en andere landen · als je betaalt · betaalsysteem van Apple | Volgens het beleid van Apple |
| Google LLC (Gmail) | Support-e-mail ontvangen | Support-e-mail (sectie 2) | Verenigde Staten en andere landen · als je ons mailt · e-mail | Sectie 4 |
| Anthropic, PBC (Claude API) | De vervolgvragen, scènetekst en affirmatie schrijven | Antwoorden tijdens de onboarding (sectie 2, nooit je naam), taal | Verenigde Staten en andere landen · als vragen of een scène worden gemaakt · versleuteld via internet | Binnen 30 dagen verwijderd (sectie 4) |
| Neosapience, Inc. (Typecast) | Spraak maken van je scènetekst | Scènetekst, taal | Republiek Korea en andere landen · als een scènestem wordt gemaakt · versleuteld via internet | Volgens het beleid van Typecast |
| Cloudflare, Inc. | Relayserver tussen de App en Anthropic en Typecast (door ons beheerd), daglimiet | Antwoorden tijdens de onboarding en scènetekst (doorgegeven, niet opgeslagen); eenrichtingshashes van de willekeurige apparaat-ID en het IP-adres met de telling van die dag | Verenigde Staten en andere landen · als vragen, een scène of een scènestem worden gemaakt · versleuteld via internet | Tellingen: 2 dagen |

- Hun beleid: PostHog <https://posthog.com/privacy>, RevenueCat <https://www.revenuecat.com/privacy>, Apple <https://www.apple.com/legal/privacy/>, Google <https://policies.google.com/privacy>, Anthropic <https://privacy.claude.com/en/articles/7996866>, Typecast <https://typecast.ai>, Cloudflare <https://www.cloudflare.com/privacypolicy/>
- Onze relayserver logt of bewaart je antwoorden en scènetekst niet; hij geeft ze alleen door aan Anthropic en Typecast. De scène en audio die terugkomen, worden alleen op je iPhone opgeslagen.
- Wil je dat deze gegevens je apparaat niet verlaten, zet dan in Instellingen de schakelaar voor gebruiksgegevens en de schakelaar voor de stem uit. De aankoopstatus is nodig voor de betaalde functies.

## 4. Bewaartermijn en verwijdering

- Anonieme gebruiksgegevens en foutrapporten: worden **1 jaar** bewaard en daarna automatisch verwijderd in PostHog.
- Aankoopstatus: wordt bewaard zolang je aankoop of abonnement actief is en zo lang de wet dat vereist (bijv. 5 jaar voor betaalgegevens volgens de Koreaanse wet op consumentenbescherming).
- Support-e-mails: worden **1 jaar** na ons antwoord bewaard en daarna verwijderd.
- Antwoorden tijdens de onboarding en scènetekst: worden niet door ons of door de relayserver bewaard. Standaard verwijdert Anthropic invoer en uitvoer van de API automatisch **binnen 30 dagen** en gebruikt die niet om zijn modellen te trainen (inhoud die zijn automatische systemen markeren als schending van het gebruiksbeleid kan tot 2 jaar worden bewaard, en gegevens kunnen langer worden bewaard als de wet dat vereist). Voor Typecast geldt het eigen beleid. De dagtellingen (gehashte waarden) worden na **2 dagen** automatisch verwijderd.
- Gegevens op je apparaat (affirmatie, scène, gegevens, audiobestanden, opnamen van je eigen stem, je toestemmingskeuzes) worden verwijderd als je de App verwijdert. Een reservekopie die je hebt geëxporteerd, blijft staan waar je die hebt opgeslagen tot je hem verwijdert.
- Manier van verwijderen: elektronische bestanden worden zo verwijderd dat ze niet te herstellen zijn. We houden geen papieren administratie bij.

## 5. Toestemming intrekken en je rechten

- **Gebruiksgegevens:** ga in de App naar **Instellingen > Stuur anonieme gebruiksgegevens** en zet het uit. Het versturen stopt meteen. Zet je het weer aan, dan wordt er weer verstuurd. Alles, ook aankopen, werkt in beide gevallen hetzelfde.
- **Scène schrijven en stem:** ga in de App naar **Instellingen > Stem > Maak een gesproken versie** en zet het uit. Vanaf dan worden je antwoorden en scènetekst niet meer verstuurd; een nieuwe scène wordt op je apparaat gemaakt en verschijnt als tekst, zonder stem. Alles, ook aankopen, werkt hetzelfde.
- Je kunt ons per e-mail (sectie 7) vragen om je gegevens in te zien, te corrigeren, te verwijderen of de verwerking te beperken. We antwoorden zonder vertraging (binnen 10 dagen). Omdat gegevens alleen onder een willekeurige anonieme ID worden opgeslagen, kunnen we gegevens die we niet aan jou kunnen koppelen mogelijk niet vinden. Als je de App verwijdert, verdwijnt de anonieme ID van je apparaat, zodat latere gegevens niet aan eerdere worden gekoppeld.
- Abonnementen zeg je op en terugbetalingen vraag je aan via Apple (iPhone-instellingen > Apple Account > Abonnementen, of in de App via Instellingen > Beheer abonnement; terugbetalingen via <https://reportaproblem.apple.com>).

## 6. Cookies, kinderen, beveiliging

- De App gebruikt geen cookies. Gebruiksgegevens worden gegroepeerd via een willekeurige ID die op je apparaat wordt gemaakt, en worden niet verstuurd als je weigert.
- De App is niet bedoeld voor kinderen onder de 14 jaar (of de minimumleeftijd in je land), en we verzamelen niet bewust hun gegevens.
- Beveiliging: versleutelde overdracht (HTTPS), toegang met zo min mogelijk rechten en tweestapsverificatie op de accounts bij dienstverleners, en we verzamelen alleen wat we nodig hebben.

## 7. Contact

- Verantwoordelijke voor privacy: Yuseung Jang, eigenaar
- E-mail: <tomokijang30@gmail.com>
- Beheerder: Ring (eenmanszaak) · Vertegenwoordigd door: Yuseung Jang

## 8. Wijzigingen

Als we dit beleid wijzigen, plaatsen we de nieuwe versie met de ingangsdatum op deze pagina. Bij belangrijke wijzigingen, zoals het verzamelen van nieuwe soorten gegevens, laten we je dat minstens 7 dagen van tevoren weten.
