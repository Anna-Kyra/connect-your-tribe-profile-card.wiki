## Feedback van endterm:

**Tops**
* Je bent super creatief, en inspireert anderen ook vaak!
* Perfectionisme is iets om te koesteren.
* Lerend vermogen is top, je daagt jezelf echt uit met nieuwe dingen.
* Je schrijft mooie code!
* Je draagt goed verantwoording voor je eigen ontwikkeling.

**Tips**
* Eerder feedback vragen kan heel nuttig zijn.
* Een concept kiezen en uitwerken waarvan je niet weet of het gaat werken of gaat lukken kan heel leerzaam zijn. Dat je dingen tot in detail kunt uitwerken, weet je wel.
* Kijk eens naar CodePen voor kleine experimenten.

### Aanpak

Ik ga eerder feedback vragen en vooral als ik ergens niet uit kom. 
Er werd ook veel gezegd dat ik eerst de html goed werken moet hebben en staan ipv al de style in css helemaal te gaan maken. Hier ben ik nu mee bezig. Met de squad page en profile card was het nog niet helemaal gelukt, maar bij de leertaak van sprint 9 ben ik dat nu aan het doen.
Ik ga voor kleinere experimenten codepen gebruiken om snel kleine ideeën een realiteit te maken.

## 2.4.3 Profile card - repository (sprint 07)
### Feedback portflow
goed hoe je reflecteert op je werk hier, en op je wiki je proces laat zien. Wees je er wel bewust van dat je na je tests misschien wel opnieuw de DLC doorloopt. Het lijkt nu alsof het dan stopt, en alsof je bij het tweede deel van de leertaak maar één keer door de lifecycle bent gegaan.

**Qua code:**

* Je gebruikt goed dynamische (custom) data, en combineert dat met custom properties (en heel veel andere toffe dingen) tot een geheel!
* Je gebruikt al conditionals om 'gaten' in je data op te vangen, nice!
* Public map en partials heb je goed onder de knie.
* Vergeet niet je focus op goede HTML te houden; ik zie veel random alt attributen, die nog wel wat liefde mogen hebben.
* Zet nooit een `overflow: hidden` op je body, en probeer zoveel mogelijk Responsive te doen. Lastig bij dit ontwerp, maar wel noodzakelijk op het Web.

### Aanpak
Basically eerst de HTML en node code goed en werkent hebben en daarna pas met CSS klooien.
Hier ben ik nu mee bezig in sprint 9, werkt ook beter met de progressive enhancement.

## Code & design review (medestudenten + 2e jaars)
### Issues gestuurd naar medestudenten
Lisa:
* [issue #1](https://github.com/lisavanmansom/connect-your-tribe-profile-card/issues/5)
* [issue #2](https://github.com/lisavanmansom/connect-your-tribe-profile-card/issues/3)

Christopher:
* [issue #1](https://github.com/christoph3r3w/connect-your-tribe-profile-card/issues/9)

Misha:
* [issue #1](https://github.com/MisahSaid/connect-your-tribe-profile-card/issues/3)
* [issue #2](https://github.com/MisahSaid/connect-your-tribe-profile-card/issues/5)
* [issue #3](https://github.com/MisahSaid/connect-your-tribe-profile-card/issues/7)

### Bevindingen

Christopher maakt veel gebruik van popovers en deze zijn ook draggable!!
De popover schermen heeft hij in partials gezet, dit is handig om overzicht te houden in je html.
```HTML
      <div draggable="true" popover="manual" id="personal" class="window_card" >
        <%- include('./partials/window_personal', {window_personal: '',window_type:'personal'}) %> 
      </div>
```

Christopher heeft gebruik gemaakt van een `cqi` unit in css, die ik nog niet echt vaak eerder heb gezien.
```CSS
  width: 50cqi;
```
> cqi: 1% of a query container's inline size [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)

Christopher heeft op deze manier zijn wiki ingericht met dit project. Nice dat ie een after tought/conclusie aan het einde geeft.
<img width="296" alt="Scherm­afbeelding 2024-03-27 om 23 35 41" src="https://github.com/Anna-Kyra/connect-your-tribe-profile-card/assets/144000242/5834f713-c7f4-449c-9da5-b2d5a2271189">

Lisa heeft clamp gebruikt met de width en daar was ik nog niet bekent mee
```CSS
  width: clamp(1rem, 65.789vw + 4.444rem, 1011.563rem);
```
> "The `clamp()` CSS function clamps a middle value within a range of values between a defined minimum bound and a maximum bound. The function takes three parameters: a minimum value, a preferred value, and a maximum allowed value."-[MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp)

