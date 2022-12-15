Op deze wiki pagina staat het proces horend bij mijn opdracht in week 1 van deze sprint gedocumenteerd.

## 🔎 Analyseren

Ik begon aan deze opdracht door de opdracht zoals altijd goed door te lezen, zodat ik goed wist wat nou precies de bedoeling was. Hierna begon ik het met het zoeken naar inspiratie op het gebied van micro interactions en gewoon opzoek gaan naar te gek geanimeerde websites waar ik ideeën vandaan kon halen. Toen ik eenmaal inspiratie had gevonden begon ik met het schetsen van een aantal ideeën, zodat ik een visueel beeld kreeg bij mijn ideeën.

Zie hieronder een aantal screenshots van websites die mij inspireerde bij het maken van mijn opdracht:

<img width="600" alt="Scherm­afbeelding 2022-12-15 om 16 45 22" src="https://user-images.githubusercontent.com/45170095/207904930-4516f359-b05d-4396-bead-064376790b3b.png">
<img width="600" alt="Scherm­afbeelding 2022-12-15 om 16 45 56" src="https://user-images.githubusercontent.com/45170095/207904949-041731ff-9473-4ae9-80f7-2d2961f3a53a.png">
<img width="600" alt="Scherm­afbeelding 2022-12-15 om 16 46 03" src="https://user-images.githubusercontent.com/45170095/207904956-bbafe259-41a1-4767-a39c-53b76b84d258.png">

## ✍🏼 Ontwerpen

<img width="600" alt="Scherm­afbeelding 2022-12-15 om 16 52 22" src="https://user-images.githubusercontent.com/45170095/207906519-e78e469f-edc1-41b1-99f8-a3a4165260cc.png">

<img width="600" alt="Scherm­afbeelding 2022-12-15 om 16 53 56" src="https://user-images.githubusercontent.com/45170095/207906791-2551b684-5594-4064-84e0-26d6aea66eb1.png">

<img width="600" alt="Scherm­afbeelding 2022-12-15 om 16 54 55" src="https://user-images.githubusercontent.com/45170095/207907012-98401550-fe09-44dd-95c7-a65f9c4283c9.png">

<img width="600" alt="Scherm­afbeelding 2022-12-15 om 16 55 22" src="https://user-images.githubusercontent.com/45170095/207907119-e9997048-2324-4fd3-82c0-889ef4b74f7e.png">

## 🖥️ Bouwen

Ik begon met de bouwfase binnen deze applicatie door een vite gebaseerde react app op te zetten. Vervolgens maakte ik in react twee verschillende pagina's: de eerste was een homepagina met een kleine foto in het midden en de tweede was een detailpagina waarop de foto volledige breedte had en er meer content op de pagina zou staan. Toen ik eenmaal een statische opzet had gemaakt met react werd het tijd om framer motion te installeren en te gaan beginnen met het animeren van mijn applicatie. Ik gebruikte framer motion om eigenlijk een soort page transition te bouwen die het deed lijken alsof je op dezelfde pagina bleef, maar eigenlijk kwam je op een compleet andere pagina terecht zonder dat je dat als bezoeker doorhad. Dit effect maakte ik door de afbeelding op de homepagina rustig te animeren naar de styling die de afbeelding op de andere pagina ook zou gaan hebben. Door dit een vloeiend te maken met een animatie zorgde dit voor het gewenste effect.

Zie hieronder een stukje code die het gewenste effect realiseert:

```html 

<section>
	<motion.div
		animate={{ transition: transition }}
		className="image-wrapper">

		<motion.img
			initial={{ y: "50%" }}
			animate={{ width: "100%", transition: transition, y: 0 }}
			src={CMDImage}
			alt=""
		/>
	</motion.div>
</section>
```

Deze bovenstaande code zorgt ervoor dat als de detailpagina word ingeladen de afbeelding automatisch word geanimeerd naar de props die ik heb meegegeven. Dit omdat ik van de omliggende div en de afbeelding een `motion` element heb gemaakt, dit is een element vanuit framer motion waarop allerlei verschillende props kunnen worden toegevoegd om elementen te animeren zoals in bovenstaand voorbeeld.

## 📤 Integreren

Voor het integreren van dit project heb ik het simpel gehouden, zoals in voorgaande sprints door Vercel te gebruiken. Het waren wederom 3 klicks en mijn website stond online en is te bezoeken op: [Live website](https://back-to-static-creative-coding-delta.vercel.app/). 

## 🙋🏼‍♂️ Testen

Het testen van dit project ging voor het grootste gedeelte lokaal tijdens het bouwen en integreren, denk hierbij aan code checken en debuggen. Ook heb ik op vrijdag met de eerste jaars studenten getest op bruikbaarheid en interactie. Dit heb ik gedaan door de studenten zelf naar mijn website te laten gaan en mijn interactie te proberen, hierna heb ik de eerstejaars issues op mijn GitHub repository laten inschieten (als zij deze hadden).
