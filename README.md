# Läsresan

Tolv korta texter med läsförståelsefrågor i tre nivåer: på raderna, mellan raderna och ordkunskap. För åk 4–6.

![Läsresan](public/kort.png)

**Spela:** https://lasresan.skolappar.org · **På Skolappar:** [skolappar.org/app/lasresan](https://www.skolappar.org/app/lasresan) · öppen källkod (MIT)

## Om appen

Läsresan är läsförståelse för åk 4–6: tolv egenförfattade texter om vardag, natur, historia, teknik och empati. Varje text är 90–115 ord och följs av tre frågor – en på raderna, en mellan raderna och en om ord och begrepp.

Du kan få texten uppläst mening för mening, läsa i lugn takt och välja nivå. Svarar du fel visas det rätta svaret med en kort förklaring i stället för ett rött kryss, så att du lär dig av misstaget.

Framstegen sparas lokalt: hur många texter du klarat och hur många frågor du svarat rätt på.

Gratis, ingen inloggning, inga kakor, ingen spårning. Fungerar på iPad, dator och mobil.

## Läroplanen

Läsresan följer Lgr22 och tränar det här centrala innehållet:

- **Svenska, åk 4–6 – Läsa och skriva:** Gemensam och enskild läsning. Strategier för att förstå och tolka ord, begrepp och texter från olika medier. Att urskilja texters budskap, både det direkt uttalade och sådant som är indirekt uttryckt. (SV.4-6.1.1)

## Om Skolappar

Läsresan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Läsresan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Så fungerar det

1. Eleven väljer en text på nivå 4, 5 eller 6.
2. Texten läses i lugn takt (19 px, radavstånd 1,7, högst 60 tecken per rad). Uppläsning med
   webbläsarens egen röst (Web Speech API, sv-SE) går att slå på och av – den är helt valfri.
3. Tre frågor, en i taget, med tre svarsalternativ:
   - **På raderna** – svaret står direkt i texten.
   - **Mellan raderna** – svaret kräver slutledning.
   - **Ordförståelse** – vad betyder ordet i det här sammanhanget?
4. Efter varje svar visas rätt/fel och en förklaring. Sedan resultat (x av 3) och möjlighet att läsa
   en text till.
5. Startsidan visar nivå, ämne, om texten är klar och antal rätt, samt "X av 12 texter klara".

## Kom igång

```bash
npm install
npm run dev      # utvecklingsserver
npm run build    # produktionsbygge till dist/
npm run preview  # förhandsgranska bygget
npm run check    # innehållskontroll av texter och frågor
npm run typecheck
```

Dockerfilen bygger med Node 22.

## Innehåll

Alla texter är skrivna för Läsresan och får återanvändas fritt (CC BY 4.0). De ligger i
`src/lib/texts.ts` och är lätta att byta ut eller bygga vidare på. `npm run check` verifierar att
varje text har 80–150 ord, exakt tre frågor (en av varje typ), tre unika alternativ och ett
rätt svar som finns bland alternativen.

| Nivå | Texter | Ämnen                                  |
| ---- | ------ | -------------------------------------- |
| 4    | 4      | vardag, natur, historia                |
| 5    | 4      | empati, natur, historia, teknik        |
| 6    | 4      | empati, natur, historia, teknik        |

## Integritet

- Ingen inloggning, inga konton, inga kakor, ingen spårning.
- Inga anrop till externa servrar. Typsnittet Fredoka ligger i appen (`public/fonts/`).
  Inga typsnitt hämtas utifrån.
- Enda lagringen: `localStorage` med nyckeln `lasresan-v1` (klara texter och antal rätt).
  Raderas den försvinner framstegen – inget skickas någonstans.

## Docker

`Dockerfile` bygger appen och serverar `dist/` med nginx på port 8080 (`deploy/nginx.conf`).

```bash
docker build -t lasresan .
docker run --rm -p 8080:8080 lasresan
```

## Struktur

```
src/App.tsx              vyer: startsida och läsning
src/components/Home.tsx  textval per nivå med framsteg
src/components/Reader.tsx text, uppläsning, frågor och resultat
src/lib/texts.ts         de tolv texterna med frågor
src/lib/speech.ts        uppläsning med Web Speech API
src/lib/progress.ts      framsteg i localStorage (lasresan-v1)
scripts/verify-texts.mjs innehållskontroll
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
