Op deze wiki pagina staat het proces horend bij mijn opdracht in week 1 van deze sprint gedocumenteerd.

## 🔎 Analyseren

Ik begon aan deze opdracht door de opdracht zoals altijd goed door te lezen, zodat ik goed wist wat nou precies de bedoeling was. Hierna begon ik het met het zoeken naar inspiratie op het gebied van micro interactions en gewoon opzoek gaan naar te gek geanimeerde websites waar ik ideeën vandaan kon halen. Toen ik eenmaal inspiratie had gevonden begon ik met het schetsen van een aantal ideeën, zodat ik een visueel beeld kreeg bij mijn ideeën.

Zie hieronder een aantal screenshots van websites die mij inspireerde bij het maken van mijn opdracht:

<img width="600" alt="Scherm­afbeelding 2022-12-22 om 14 05 17" src="https://user-images.githubusercontent.com/45170095/209140584-1a07b8ae-a9ac-47ed-b1d3-ca7ab20c1008.png">

<img width="600" alt="Scherm­afbeelding 2022-12-22 om 14 06 07" src="https://user-images.githubusercontent.com/45170095/209140692-beb32978-e4de-48e4-9847-5bb2edc4bed7.png">

## ✍🏼 Ontwerpen

<img width="600" alt="Scherm­afbeelding 2022-12-22 om 14 10 22" src="https://user-images.githubusercontent.com/45170095/209141381-f91728f2-8f2e-406c-9765-4a5e288a0519.png">

<img width="600" alt="Scherm­afbeelding 2022-12-22 om 14 11 11" src="https://user-images.githubusercontent.com/45170095/209141482-3bdcb8da-e547-42e8-bf99-fa5487b23f57.png">

<img width="600" alt="Scherm­afbeelding 2022-12-22 om 14 11 52" src="https://user-images.githubusercontent.com/45170095/209141604-269a5c75-de3b-49f5-818d-b8e05f58f364.png">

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