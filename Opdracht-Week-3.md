Op deze wiki pagina staat het proces horend bij mijn opdracht in week 3 van deze sprint gedocumenteerd.

## 🔎 Analyseren

Ik begon aan deze opdracht door de opdracht zoals altijd goed door te lezen, zodat ik goed wist wat nou precies de bedoeling was. Hierna begon ik het met het zoeken naar inspiratie op het gebied van micro interactions en gewoon opzoek gaan naar te gek geanimeerde websites waar ik ideeën vandaan kon halen. Toen ik eenmaal inspiratie had gevonden begon ik met het schetsen van een aantal ideeën, zodat ik een visueel beeld kreeg bij mijn ideeën.

## ✍🏼 Ontwerpen

<img width="600" alt="Scherm­afbeelding 2022-12-22 om 15 15 57" src="https://user-images.githubusercontent.com/45170095/209153347-30106ca2-5ebd-4644-b8c4-419e3d332f56.png">

<img width="600" alt="Scherm­afbeelding 2022-12-22 om 15 16 28" src="https://user-images.githubusercontent.com/45170095/209153457-d895ea39-2edc-42ac-b108-236ccad8c847.png">

## 🖥️ Bouwen

Ik begon met de bouwfase door een leeg HTML, CSS en JavaScript bestand aan te maken waarin ik kon gaan werken. Vervolgens begon ik met het bouwen van een simpele pagina waarop alle linkjes horizontaal zouden komen te staan. Toen ik deze pagina klaar had begon ik met het maken van de cursor, dit is eigenlijk gewoon een `div` die met JavaScript word getransformeerd als de gebruiker zijn muis verplaatst over het scherm. Tot slot zorgde ik ervoor dat de cursor groter werd als de link werd `gehovered` en dat de tekst waar de cursor over heen ging van kleur veranderde.

Zie hieronder een stukje code dat de functionaliteit van de cursor omvat:

```js
(function () {
	const link = document.querySelectorAll("nav > a");
	const cursor = document.querySelector(".cursor");

	const animateit = function (e) {
		const span = this.querySelector("span");
		const { offsetX: x, offsetY: y } = e,
			{ offsetWidth: width, offsetHeight: height } = this,
			move = 25,
			xMove = (x / width) * (move * 2) - move,
			yMove = (y / height) * (move * 2) - move;

		span.style.transform = `translate(${xMove}px, ${yMove}px)`;

		if (e.type === "mouseleave") span.style.transform = "";
	};

	const editCursor = (e) => {
		const { clientX: x, clientY: y } = e;
		cursor.style.left = x + "px";
		cursor.style.top = y + "px";
	};

	link.forEach((b) => b.addEventListener("mousemove", animateit));
	link.forEach((b) => b.addEventListener("mouseleave", animateit));
	window.addEventListener("mousemove", editCursor);
})();
```

## 📤 Integreren

Het integreren van mijn week 3 opdracht bleek nogal gecompliceerd en heb ik daarom niet kunnen voltooien. Dit kwam omdat ik vercel al had gebruikt voor mijn week 1 opdracht, github pages al had gebruikt voor mijn week 2 opdracht en dus geen andere opties meer had voor mijn week 3 opdracht, ik wou namelijk niet dat al mijn opdrachten op hele andere plekken zouden staan.

## 🙋🏼‍♂️ Testen

Het testen van dit project ging voor het grootste gedeelte lokaal tijdens het bouwen en integreren, denk hierbij aan code checken en debuggen. Ook heb ik op vrijdag met de eerste jaars studenten getest op bruikbaarheid en interactie. Dit heb ik gedaan door de studenten zelf naar mijn website te laten gaan en mijn interactie te proberen, hierna heb ik de eerstejaars issues op mijn GitHub repository laten inschieten (als zij deze hadden).