# Knäppa brickor

Ohajiki, det japanska knäppspelet, för barn 4–7 år. Tre glasbrickor ligger på ett träbord och en
repring är målet. Barnet drar en bricka mot ringen och släpper; brickan glider över träet, bromsas av
friktion och stannar där farten tar slut. Alla tre i ringen ger en stjärna, fyra ringar ger fest.

## Mekaniken

- **Drag = kraft och riktning.** Fingret sätts på brickan, dras mot ringen och släpps. Farten är
  `300 + f·940` px/s där `f` är draglängden (14–204 px), och fysiken är `v *= exp(-1.9·dt)`.
  Stoppsträckan blir därför `v / 1.9`, alltså ungefär 160–650 px — lagom för bordet i båda
  orienteringarna. Pricklinjen under draget är samma simulering som sedan körs, så förhandsvisningen
  ljuger inte.
- **Brickor som stannar i ringen läggs som pärlor.** Tre brickor på samma punkt såg ut som en enda;
  därför får varje bricka en plats i ringen (`ringSlot`) och krymper till en liten pärla. Då syns
  kvittot "tre i ringen" utan siffror.
- **Ingen förlust.** Bom → brickan glider tillbaka till sin plats, inga poäng dras. Efter två bommar
  i samma runda tänds en streckad hjälplinje från brickan till ringen, och ringen pulserar.
- **Fyra rundor** med ringen allt längre bort (0,78 → 0,28 av spelplanens höjd), sedan fest med stor
  ring och fri knäppning. "En gång till" startar om från runda 1.

## Filer

`index.html`, `app.js`, `kotten.js` (maskoten), `sma-ljud.js` (tyst pet när ett tryck annars är
tyst), `sw.js` (cache-first), `manifest.webmanifest`, ikoner, `ljud/` (12 röstfiler från Shipholms
`speak`, röst `omni`, fart 0.9) och `larare.html`.

## Röst

`ljud/roster.txt` innehåller meningarna; `python3 verktyg/rost.py knappabrickor` skapar mp3:orna och
`ljud/lines.js`. Alla meningar i `ROST`-tabellen i `app.js` finns som fil — annars blir de tysta
(det finns ingen talsyntes som reserv).

## Testat

Spelat igenom med riktiga `PointerEvent` (drag → släpp) i 1024×768, 768×1024 och 1200×630: alla fyra
rundor till fest, bom + hjälplinje, rotation mitt i en runda (brickorna hittar hem, pärlorna följer
med ringen), "En gång till". Noll JS-fel i `window.__errs`. Testkrok: `window.__kb`.

## AI

Texten, röstens meningar och spelets uppbyggnad skrevs med AI när spelet byggdes och ligger färdiga i
appen. Inget skickas till AI när barnet spelar, inget barns data lämnar enheten och barnet kan inte få
ett oväntat svar.

## Publicerad

https://spel.shipholm.dev/knappabrickor/ (undermapp till hubb-appen — kontot har 50 av 50 appar).
Eget repo: `enzotown/knappabrickor`.
