## Doel van deze opdracht

Het doel van deze opdracht is om erachter komen dat je misschien aannames hebt die niet kloppen, en om je in te laten leven in de eindgebruiker.

### Performance test & Internet snelheid | 📅 15 april
> https://www.ah.nl/

### Desktop
> PageSpeed Insights

Na het uitvoeren van de LightSpeed en Lighthouse test zie ik dat door de scripts en javascript de laadtijd erg traag wordt. Als dit verbeterd wordt dan gaat de website al een stuk vooruit. Verder is de content ook heel veel, waardoor het lang duurt om dit in te laden.


<img width="800" alt="image" src="https://github.com/Lmikkers/break-the-web/assets/94455811/aef2e035-c7b2-4cc9-9d43-0f3ea95e0b94">

<img width="800" alt="image" src="https://github.com/Lmikkers/break-the-web/assets/94455811/4cb8e581-981a-469b-8bd5-5f6b2083dbd0">


> Lighthouse
<img width="800" alt="image" src="https://github.com/Lmikkers/break-the-web/assets/94455811/7bbb6ffe-bc78-48b4-9883-f9b9957b507a">


### Mobiel
> PageSpeed Insights

<img width="800" alt="image" src="https://github.com/Lmikkers/break-the-web/assets/94455811/fc48a906-3c87-45ca-938f-7e0017dcd57f">

> Lighthouse 

<img width="800" alt="image" src="https://github.com/Lmikkers/break-the-web/assets/94455811/ba28a1fc-bdd7-4ec2-a71c-3cb58c1f16a1">


***

## Elementen testen

### Content/Ad blockers
> Ad blocker

Om een Ad blocker te kunnen gebruiken, moet je deze eerst als extensie toevoegen, dit kun je doen via Google Extensies. Ik heb getest met de extensie: [uBlock](https://chromewebstore.google.com/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm). Ik ben verder niet op problemen gekomen, wanneer ik de adblocker aan had staan op de website van Albert Heijn. Als de website niet werkt met Adblocker kun je deze uitzetten per pagina bij de extensie zelf, met een grote "power" button.

Onderzoek wat er gebeurt als content en/of ad blockers aan staan. Als eerste als ik op de site van de Albert Heijn kom, krijg ik een scherm van de adblocker met daarin een melding welke ads of server er wordt gebruikt en of je door wilt gaan, zie screenshot hieronder:.

<img width="800" alt="image" src="https://github.com/Lmikkers/break-the-web/assets/94455811/eafb54d2-2db5-4043-90db-1af6f983747f">

Verder heeft de Albert Heijn geen ads/ reclame op hun website, maar als dit aan zou staan zou adblocker het uitzetten. Hierdoor laad de website sneller en is het overzichtelijker, want je ziet alleen wat je wilt zien. Ook zoals je al kunt zien in de foto hier boven, meld adblocker welke trackers de website gebruik en of je door wilt gaan.

<img width="800" alt="image" src="https://github.com/Lmikkers/break-the-web/assets/94455811/0587d207-2565-4717-92ca-1bca0c43a772">

Je kunt ook bepaalde elementen blokkeren, waardoor deze niet meer worden ingeladen, hierdoor zou de pagina bijvoorbeeld sneller geladen kunnen worden, of kun je bepaalde elementen die je niet wilt zien uitzetten.

<img width="800" alt="image" src="https://github.com/Lmikkers/break-the-web/assets/94455811/882f86d0-b476-40c7-8778-a0cc593e1633">


***


### Javascript

#### Onderzoek naar problemen geen javascript
Veel moderne websites gebruiken Javascript, maar wat gebeurd er met de site wanneer dit niet meer werkt of uit staat? Het heeft een grote impact op de prestaties en functionaliteit van de website. Verschillende elementen kunnen het niet doen, afbeeldingen worden niet geladen, menu's doen het niet en vaak doen formulieren het ook niet.

#### Hoe kun je dit testen?
Dit kun je testen, door javascript uit te zetten in je browser. Voor safari kun je dit uitzetten door: Safari openen > Op Safari klikken in de balk > naar instellingen gaan (command ,) > Beveiliging > Webmateriaal: schakel javasript in > uitvinken. Wanneer je dit hebt gedaan kun je de pagina refreshen en staat javascript uit, vaak zie je dit gelijk al aan de pagina, doordat er elementen missen.

#### Hoe kun je het probleem fixen?
Om dit probleem op te lossen kun je verschillende dingen toepassen om je website te verbeteren. 

- **Progressive Enhancement:** Dit is een coding strategy waar je begint met bouwen vanuit dat de basisfunctionaliteit zonder JavaScript werkt
- **Semantische HTML:** Wanneer je semantisch correcte HTML-tags voor structuur en inhoud gebruikt, zorg je ervoor dat de website goed kan functioneren, zelfs zonder JavaScript.
- **Accessibility:** Zorg ervoor dat de website makkelijk te gebruiken is voor iedereen, zelfs als ze geen JavaScript gebruiken, door te voldoen aan toegankelijkheidsregels.
- **Server-side Rendering:** Overweeg om belangrijke functionaliteit aan de serverzijde te implementeren, zodat de website niet volledig afhankelijk is van JavaScript voor het renderen van inhoud en functionaliteit.

#### Test Albert Heijn

Ik heb gemerkt als ik Javascript uitzet dat best veel elementen niet meer werken, hieronder staat een lijst met de elementen die niet meer werken.

Verder viel het me op dat je geen cookies scherm in het begin krijgt, dit werkt denk ik ook met Javascript, vandaar dat dit dus ook niet werkt.

<img width="800" alt="Scherm­afbeelding 2024-04-15 om 12 15 36" src="https://github.com/Lmikkers/break-the-web/assets/94455811/6016055b-c0a3-4735-a5b4-a9ddbd34b89e">

**Werkt niet:**
* Dropdown menu items
* Zoekfunctie
* Persoonlijk account
* Gepersonaliseerde lijsten
* Iconen verdwijnen
* Buttons werken niet
* Afbeeldingen laden niet
* Geen cookies

#### Zoekfunctie werkt niet

<img width="800" alt="Scherm­afbeelding 2024-04-15 om 12 16 05" src="https://github.com/Lmikkers/break-the-web/assets/94455811/6594ec32-df50-4371-8773-9219393b2aaf">
<img width="800" alt="Scherm­afbeelding 2024-04-15 om 12 15 52" src="https://github.com/Lmikkers/break-the-web/assets/94455811/7df98e7e-2b75-4c17-99e6-a2dab86966c7">


***

#### Criteria
- [x] Elke student heeft een performance test uitgevoerd en daarnaast nog minimaal 2 _features_ onderzocht
- [x] Er is uitgezocht en gedocumenteerd welke problemen de _features_ kunnen veroorzaken (verzamel cijfers, meningen, ervaringen)
- [x] Er is uitgezocht en gedocumenteerd hoe je dit kunt testen (hoe kun je een _feature_ ‘uitzetten’ in je browser)
- [x] Er is uitgezocht en gedocumenteerd hoe je de problemen zou kunnen fixen
