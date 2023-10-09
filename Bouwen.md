## 28 Oktober

Begonnen met de HTML opzetten en een beetje css voor foto's, de kleuren en font-size-weight. Ook de e-mail en submit input toegevoegd in de HTML.

## 29 Oktober

Vandaag een word document gekregen van de opdrachtgever met de content en informatie voor de website (kopjes, titels, tekst). Daarna gelijk alles gezet in de HTML en heb ik ook de nav bar gemaakt met hover zodat de kleur verandert als je erover hovert.

## 2 September

Vandaag de kleuren van de titels aangepast naar de kleuren van SPATwater om de huisstijl te matchen. 

## 4 September

Vandaag sommige pagina's een grijze background-color gegeven om SPATwaters huisstijl te matchen. Daarnaast heb ik de nav-bar bruikbaar gemaakt zodat je naar de pagina werd gestuurd als je op de nav-bar klikt en ook de animatie veranderd naar smooth. Ook heb ik een zelfgemaakte foto van een telefoon met de b-RAIN app toegevoegd bij de pagina 'b-RAIN app'. Tot slot heb ik geprobeerd om typografie toe te passen maar niet helemaal gelukt.

## 5 September

Vandaag de nav-bar fixed gemaakt zodat hij altijd bovenaan staat waardoor je makkelijker kan navigeren tussen pagina's.

## 9 September
### Code conventies
https://google.github.io/styleguide/htmlcssguide.html

1 Multimedia Fallback : Provide alternative contents for multimedia. Ik gebruik vaak geen alt als ik een img gebruik.

```html
<img src="spreadsheet.png" alt="Spreadsheet screenshot.">
```

2 General Formatting : Use a new line for every block, list, or table element, and indent every such child element. Zorgt voor een betere en nettere overzicht van code.

```html
<table>
  <thead>
    <tr>
      <th scope="col">Income
      <th scope="col">Taxes
  <tbody>
    <tr>
      <td>$ 5.00
      <td>$ 4.50
</table>
```


3 Class Naming : Use meaningful or generic class names. Soms gebruik ik onhandige namen voor class names zoals "h22".

```css
/* Recommended: specific */
.gallery {}
.login {}
.video {}

/* Recommended: generic */
.aux {}
.alt {}
```

4 Type Selectors : Avoid qualifying class names with type selectors. 

```css
/* Not recommended */
ul.example {}
div.error {}
/* Recommended */
.example {}
.error {}
```

5 Shorthand Properties : Use shorthand properties if possible. Het is makkelijker en kost minder ruimte in je code.

```css
/* Recommended */
border-top: 0;
font: 100%/1.6 palatino, georgia, serif;
padding: 0 1em 2em;
```

6 Rule Separation : Separate rules by new lines. Zorgt voor betere overzicht en is netter.

```css
html {
  background: #fff;
}

body {
  margin: auto;
  width: 50%;
}
```








