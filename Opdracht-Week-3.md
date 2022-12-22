Op deze wiki pagina staat het proces horend bij mijn opdracht in week 3 van deze sprint gedocumenteerd.

## 🔎 Analyseren

Ik begon aan deze opdracht door de opdracht zoals altijd goed door te lezen, zodat ik goed wist wat nou precies de bedoeling was. Hierna begon ik het met het zoeken naar inspiratie op het gebied van micro interactions en gewoon opzoek gaan naar te gek geanimeerde websites waar ik ideeën vandaan kon halen. Toen ik eenmaal inspiratie had gevonden begon ik met het schetsen van een aantal ideeën, zodat ik een visueel beeld kreeg bij mijn ideeën.

## ✍🏼 Ontwerpen

<img width="600" alt="Scherm­afbeelding 2022-12-22 om 15 15 57" src="https://user-images.githubusercontent.com/45170095/209153347-30106ca2-5ebd-4644-b8c4-419e3d332f56.png">

<img width="600" alt="Scherm­afbeelding 2022-12-22 om 15 16 28" src="https://user-images.githubusercontent.com/45170095/209153457-d895ea39-2edc-42ac-b108-236ccad8c847.png">

## 🖥️ Bouwen

Ik begon met de bouwfase door een leeg HTML, CSS en JavaScript bestand aan te maken waarin ik kon gaan werken. Vervolgens begon ik met het maken van de homepagina door een grid te maken en het grid zo in te delen dat de tekst links kwam te staan en de foto rechts. Hierna begon ik met het maken van de geanimeerde knop die later het navigatiemenu van onder naar boven zou laten animeren als er op deze knop gedrukt zou worden. Ik voegde aan de button nog een 'pulse' animatie toe, zodat het duidelijker zou zijn dat je als gebruiker op deze knop kon klikken.

Zie hieronder een stukje code dat zorgde voor de 'pulse' animatie:

```css
@keyframes pulse-green {
    0% {
        transform: translateX(-50%) scale(0.95);
        box-shadow: 0 0 0 0 rgba(51, 217, 178, 0.7);
    }

    70% {
        transform: translateX(-50%)scale(1);
        box-shadow: 0 0 0 10px rgba(51, 217, 178, 0);
    }

    100% {
        transform: translateX(-50%) scale(0.95);
        box-shadow: 0 0 0 0 rgba(51, 217, 178, 0);
    }
}
```

Nadat ik de geanimeerde button had afgemaakt begon ik met het bouwen van het navigatie menu dat van onder in de pagina naar de helft van het scherm zou worden geanimeerd. Eigenlijk was dit menu niet meer dan een `nav` element en een aantal afbeeldingen met linkjes, het was meer de animatie die het menu echt tot leven deed wekken. Toen ik eenmaal de HTML en CSS van het navigatie menu had afgerond begon ik met het animeren van het menu d.m.v `data` tags in HTML, deze data tags ging ik vervolgens met JavaScript toevoegen en verwijderen op de `body` van de applicatie. Tot slot schreef ik in CSS een slimme selector die keek of de body de data tag had en als dat zo was stylde deze selector het navigatiemenu.

Zie hieronder een stukje code dat het navigatie menu toont / verbergt a.d.v de data tag:

```js
const toggleNav = () => {
        document.body.dataset.nav =
	document.body.dataset.nav === "true" ? "false" : "true";
};
```

Zie hieronder de slimme CSS selector die het navigatie menu styling geeft:

```css
body[data-nav="true"] > main {
    transform: translateY(-50%);
}

body[data-nav="true"] nav div {
    transform: translateY(0%) scale(1);
}

body[data-nav="true"] > button {
    animation: none;
}
```

## 📤 Integreren

Voor het integreren van dit project heb ik het simpel gehouden, ditmaal gebruikte ik GitHub pages, omdat mijn week 1 opdracht al op vercel stond. Het waren wederom 3 klicks en mijn website stond online en is te bezoeken op: [Live website](https://boudewijnbout.github.io/back-to-static-creative-coding/).

## 🙋🏼‍♂️ Testen

Het testen van dit project ging voor het grootste gedeelte lokaal tijdens het bouwen en integreren, denk hierbij aan code checken en debuggen. Ook heb ik op vrijdag met de eerste jaars studenten getest op bruikbaarheid en interactie. Dit heb ik gedaan door de studenten zelf naar mijn website te laten gaan en mijn interactie te proberen, hierna heb ik de eerstejaars issues op mijn GitHub repository laten inschieten (als zij deze hadden).