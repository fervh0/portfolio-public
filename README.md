# Portfolio van Ferre Van Hees

Voor het vak Webtechnologie aan AP Hogeschool bouwde ik een website over mijn opleiding systeem- en netwerkbeheer. Een van de projecten die ik er toelicht, is WebWiz. Voor dat fictieve IT-bedrijf tekende ik in Cisco Packet Tracer het netwerk van een nieuw kantoor uit.

<img src="assets/images/project-portfolio.jpg" alt="Illustratie van mijn portfolio op een monitor met oranje netwerkkabels" width="520">

In deze repository staat de versie die ik voor het vak indiende. Voor de publicatie heb ik alleen enkele persoonlijke gegevens aangepast en de locatie op de kaart minder precies gemaakt. Je vindt de huidige versie op [ferrevanhees.be](https://ferrevanhees.be/).

## Hoe ik de website bouwde

Ik gebruikte HTML en Tailwind CSS voor de pagina’s. Voor het projectoverzicht maakte ik één HTML-sjabloon. Het script [portfolio.js](js/portfolio.js) haalt de gegevens op uit [projecten.json](json/projecten.json) en vult voor elk project een kopie van dat sjabloon in. Zo kan ik een projectkaart toevoegen door het JSON-bestand aan te vullen.

Bij je eerste bezoek volgt de website het lichte of donkere thema van je toestel. Kies je zelf een ander thema, dan onthoudt je browser die keuze via `localStorage`.

## De schoolversie lokaal bekijken

1. Open de projectmap in VS Code en installeer de extensie **Live Server**.
2. Klik met de rechtermuisknop op `index.html` en kies **Open with Live Server**.

Als je `index.html` rechtstreeks opent, kan je browser het laden van de projectgegevens via `fetch()` blokkeren. Het contactformulier verstuurt lokaal geen berichten.
