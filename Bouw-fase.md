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
	function countClicks() {
		count++;
		output.innerHTML = count;
	}
```