## Svelte project installeren

Ik ben weer begonnen met het opzetten van een svelte project, dit ging redelijk soepel. Om het project te installeren heb ik de documentatie van svelte gebruikt.

<img width="300" alt="Schermafbeelding 2023-11-15 om 16 46 36" src="https://github.com/RayanSp/dont-repeat-yourself-component-building-block/assets/112861069/308c42a0-3935-423f-8fee-27cad977e5a2">


## Component Personen

Hier heb ik mijn component aangemaakt, met de naam personen. 

<img width="234" alt="Schermafbeelding 2023-11-17 om 09 46 56" src="https://github.com/RayanSp/dont-repeat-yourself-component-building-block/assets/112861069/d51124e2-6381-4257-a045-13ee2bf9c367">

Vervolgens heb ik mijn component geïmporteerd.

```html
<script>
    	import Persoon from '$lib/components/Personen/persoon.svelte';
</script>

<Persoon />
```

## Custom properties

Verder heb ik gebruik gemaakt van een aantal custom properties, die stonden nog in ons oude project. 

```css
:root {
    /* Animaties */
    --animation-default: 0.2s;

    /* Eenheden */
    --unit-deca: 10rem;
    --unit-large: 2rem;
    --unit-default: 1rem;
    --unit-small: 0.5rem;
    --unit-micro: 0.25rem;
    --unit-nano: 0.125rem;
    --unit-pico: .5px;

    /* Kleuren */
    --color-primary: #121212;
    --color-primary-50: #495057;
    --color-secundary: #f7f7f7;
    --color-secundary-pure: #fff;
    --color-accent-100: #aaa;
    --color-accent-75: #f0eded;
    --color-accent-50: #f0f0eb;
    --color-blue: #0594c6;

    /* Schaduwen  */
    --shadow-default: 0px 2px 8px rgba(135, 135, 135, 0.1), 0px 4px 4px -2px rgba(135, 135, 135, 0.12), 0px 8px 16px -4px rgba(0, 0, 0, 0.2);

}
```

## Progressive enhacement 

Voor de beschrijving van de personen pagina heb ik een animatie gemaakt. Zodra je hovered over de titel, komt de beschrijving tevoorschijn. Zodra javascript uit staat zal deze animatie niet meer werken, maar wordt de titel en de beschrijving normaal weergeven. 

Code die hiervoor is gebruikt:

```html
	<article class="persoon_beschrijving">
		<h2 class="beschrijving_titel">Mijn werk en hobbies ▼</h2>
		<p class="beschrijving">
			Kom in je kracht en krijg inzichten in jezelf. Vind je balans en je eigen wijsheid door middel
			van coaching, counselling, werken met dromen, dagdroom therapie, hypnose, etc. Kom langs voor
			een gratis intake en kennismaking.
		</p>
	</article>
```

```css
	.beschrijving_titel {
		font-size: 22px;
		text-align: left;
                cursor: pointer;
	}

	.beschrijving {
		font-size: 16px;
		text-align: left;
	}

         .beschrijving_titel:hover + .beschrijving {
                display: block;
        }
```

Ik ben erachter gekomen dat je met 'onMount' client-side javascript kan gebruiken binnen svelte. Gebruik je dit niet werkt je geschreven js code ook niet. 

```js
<script>
        import { onMount } from 'svelte';
            onMount(() => {
                const enhancedDescription = document.querySelector("#enhancedDescription");

                enhancedDescription.classList.add("hide");
        });

    
</script>
```

### OnMount function
Ik heb ook iemand anders geholpen met javascript binnen svelte. Mokhtar ervaarde namelijk hetzelfde probleem, het lukte hem niet op Javascript te gebruiken om een animatie toe te voegen. Ik heb hem mijn oplossing toegestuurd en toen bleek alles makkelijker te zijn dan eerst. 

<img width="500" alt="Schermafbeelding 2023-11-24 om 11 28 36" src="https://github.com/RayanSp/dont-repeat-yourself-component-building-block/assets/112861069/200c3430-0143-4880-a38e-e2d39c2c614d">
