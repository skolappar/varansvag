# Varans väg

Varans väg is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://varansvag.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/varansvag

> Följ en t-shirt och en mobil genom världen – från gruvan och bomullsfältet, genom fabriken och över haven till butiken. Varför görs saker där de görs, och vad kostar det människor och natur?

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Följ en t-shirt och en mobil genom världen – från gruvan och bomullsfältet, genom fabriken och över haven till butiken. Varför görs saker där de görs, och vad kostar det människor och natur?

![Varans väg](https://www.skolappar.org/images/af5e958b51a1c619946f49b2248dd546.png)

**Spela:** https://varansvag.skolappar.org · **På Skolappar:** [skolappar.org/app/varansvag](https://www.skolappar.org/app/varansvag) · öppen källkod (MIT)

## Om appen

Geografi för åk 7–9 om handel, transporter och produktion. Eleven placerar fabriker på en karta och ser hur råvaror, arbetskraft, transporter och kunder väger. På en världskarta stänger eleven Suezkanalen, prövar Panamakanalen, Nordostpassagen och Nya sidenvägen och räknar ut vad omvägen kostar i kilometer, dygn och bränsle. Eleven följer en t-shirts och en mobils väg genom världen, sorterar konsekvenser som ekologiska, ekonomiska och sociala och resonerar om vad företag, länder och man själv kan göra – ”Vad tycker du och varför?”. Uppgifterna klättrar från åk 7 till en kluring, med ledtrådar i steg och repetition. Lgr22 GE.7-9.1.3, 1.5 och 2.4. Inga konton.

## Läroplanen

Varans väg följer Lgr22 och tränar det här centrala innehållet:

- **Geografi, åk 7–9 – Geografiska förhållanden, mönster och processer:** Globala produktions- och konsumtionsmönster samt flöden av varor och tjänster. (GE.7-9.1.3)
- **Geografi, åk 7–9 – Geografiska förhållanden, mönster och processer:** Namn och läge på platser och regioner som är relevanta för studierna av geografiska förhållanden, mönster, processer och hållbarhetsfrågor. (GE.7-9.1.5)
- **Geografi, åk 7–9 – Hållbar utveckling:** Lokalt, regionalt och globalt arbete för att främja hållbar utveckling. (GE.7-9.2.4)

## Om Skolappar

Varans väg är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Varans väg körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
python3 -m http.server 8080
```

## Upplägg

Varje station börjar med en **modell att utforska** och en fråga där eleven gissar först. Sedan kommer sex
uppgifter som klättrar från **Nivå 1 (åk 7)** via Nivå 2 (åk 8) och Nivå 3 (åk 9) till **Kluring** (fördjupning).
Rätt på första försöket ger en nivå upp, två missar en nivå ned. Ledtrådar finns i tre steg, missade uppgifter
kommer tillbaka som repetition, och efter varje svar visas *varför* – fel svar får en förklaring av just det
misstaget. Uppgifterna dras slumpmässigt, så stationerna kan spelas många gånger. Konsekvenser och Lösningar
slutar med en fråga att prata om: "Vad tycker du – och varför?" (skäl för och emot, inget rätt svar).
Avstånd är avrundade och skrivs "ungefär"; tider räknas ut i appen av avstånd och fart.

## Stationer

1. **Var ska fabriken ligga?** – ett påhittat land med gruvbygd, hamnstad, huvudstad, småstad och älvbygd. Dra
   ett stålverk, bageri, klädfabrik, kundtjänst, sågverk eller datacenter dit och se hur råvaror, arbetskraft,
   transporter och kunder väger. Bästa plats, viktigaste faktorn och vad som händer när något ändras
   (lönerna stiger, en kraftledning byggs, skogen tar slut).
2. **Handelsvägarna** – en världskarta med Suezkanalen, Panamakanalen, Nordostpassagen och Nya sidenvägen. Stäng
   kanalen (eller låt det bli vinter) och se omvägen, ändra farten och se dygnen räknas om. Hur många km och
   dygn en väg sparar, hur mycket mer bränsle omvägen kräver.
3. **En t-shirts väg** – från bomullsfältet via garn, tyg och sömnad i Asien, frakten till Europa och
   butiken till det som händer efteråt (second hand, textilinsamling). Ordningen, var varje steg sker och varför just där.
4. **En mobils väg** – från gruvorna (kobolt, litium, sällsynta jordartsmetaller) via chip och delar (Taiwan, Sydkorea,
   Japan) och monteringen till kunderna och återvinningen. Ordningen, var och varför.
5. **Konsekvenser** – sortera följder av produktion och handel som ekologiska, ekonomiska eller sociala, positiva
   eller negativa (dra eller tryck).
6. **Lösningar** – vad kan ett företag, ett land och du själv göra? En modell som visar hur mycket mindre som
   behöver tillverkas om en tröja eller mobil används längre, och målkonflikterna.
7. **Blandad utmaning** – åtta uppgifter från alla stationer.

## Integritet

Inget konto, ingen reklam. Stjärnor, nivåer och ljudval sparas bara i `localStorage`. Den enda externa filen är
Skolappars `kotten.js` (anonyma räkningar av omgångar). Ingen talsyntes; ljuden görs i webbläsaren.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
