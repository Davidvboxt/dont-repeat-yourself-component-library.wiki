Om een active class een speciale class te geven moest ik een nieuwe functie maken. Dit deed ik doormiddel van id's .

```html
	<article class="rollen">
		<p id="text">Jou rol is opgeslagen!</p>
		<div class="btn" id="mydiv">
			<button 
                on:click={countClicks} 
                id="wens" 
                class="button" 
                class:active={activeId == 'wens'}
				>Ik deel deze wens</button
			>
			<button 
                on:click={countClicks2} 
                id="helpen" class="button" 
                class:active={activeId == 'helpen'}
				>Ik wil helpen</button
			>
			<button
				on:click={countClicks3}
				id="trekken"
				class="button"
				class:active={activeId == 'trekken'}
                >Ik wil trekker zijn</button
			>
		</div>
	</article>
```
```html
		// Voegt class toe
		buttonList.forEach((button) => {
			button.addEventListener('click', () => {
				console.log('buttonId', button.id);
				activeId = button.id;
				console.log(activeId);
			});
		});
```
Ik wou ervoor zorgen dat als je een rol selecteert je in de overzicht een deelnemer erbij ziet komen. Dit deed ik doormiddel van een functie in javascript. Deze code zorgt er namelijk voor dat de waarde van count steeds een plus 1 krijgt door op de rol te klikken. 

```html
	function countClicks() {
		count++;
		output.innerHTML = count;
	}
```