---
author: Lektion 5
date: MMMM dd, YYYY
paging: "%d / %d"
---

# Lektion 5

Hej och välkommen!

## Dagens agenda

1. Frågor och repetition
2. Introduktion till grids
3. Genomgång av övningar
4. Quiz frågor
5. Övning med handledning

---

# Fråga

Rekommenderas det att vi använder mobile-first-metoden när vi kodar den individuella uppgiften och framtida uppgifter?

# Svar

Jag rekommenderar att köra på det ni tror är enklast nu i början. Senare rekommenderar jag mobile-first.

---

# Fråga

Hur gör jag för att ta bort border på `<input>` (i fokus, när man skriver)? 
Undrar även hur man gör så att texten försvinner när man börjar skriva (det står exempelvis "sök här.." sen när man klickar och ska skriva in ett sökord vill jag att inputen blir tom)

# Svar

För att ta bort border, testa `border: none` och `outline: none` med `input::focus`.

Texten som visas innan man börjar skriva kallas `placeholder`. Testa `<input placeholder="Sök här..." />`.

---

# Fråga

När man ska ha en input i en nav-bar, går det bra att ha den i ett `<li>` element för sig självt:
`<li><input id="nav-input" type="text" value="Search.."></li>`
eller behöver det vara i ett `<span>` element?

Vad är bäst om man skulle replikera Udemys nav-bar exempelvis då inputen är "mitt i" en lista av länkar?

# Svar

Man kan ha inputten direkt i `<li>`, men det kan vara enklare att gruppera den i en `div` eller `span` för då har man flera styling/layout möjligheter.

Testa att dela upp det i tre delar: för länken/dropdown för "Explore", sedan en div med sökfältet, och sist en lista med resterande länkar. 

---

# Quiz frågor

1. Vad är en skillnad mellan flexbox och grid?
2. Vad gör `flex-wrap`?
3. Vad gör `justify-content: flex-end`?
4. Vilka två egenskaper kan kombineras för att centrera ett element helt?
5. Vad gör `grid-template-rows`?
6. Vad gör `grid-column-start: 4`?
7. Nämn en fördel med `grid-template-areas` i jämförelse med `grid-template-rows/columns`
8. Vad heter egenskapen som tillhör `grid-template-areas`?

---

# Svar quiz frågor

1. Flexbox hanterar element på ett dynamiskt sätt för en axel medans grid är två-dimensional och har förbestämda celler
2. Element som hamnar utanför förälder-elementet flyttas till nästa rad så att inte överflöda
3. Placerar element längst bort i en flex container på huvudaxeln (antingen vertikalt eller horisontellt beroende på `flex-direction`)
4. `justify-content` och `align-items`
5. Definierar antal och storlekar på grid rader
6. Bestämmer vid vilken kolumn ett element skall börja placeras
7. Man kan ge beskrivande namn på celler, och att det är enklare att placera ut element i celler
8. `grid-area` som bestämmer vilket element som hamnar vart
