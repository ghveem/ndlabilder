# CLAUDE.md for ndlabilder

Bildesøk for NDLA: React 18, Vite, Tailwind CSS 4 og Axios mot det opne image-api-et til NDLA. Grensesnittet er på nynorsk. Sjå README.md for funksjonar og API-detaljar.

## Formål og avgrensingar

- Mål: la NDLA-tilsette finne bilete i image-api-et og sjå lisens, opphav og modellklarering før dei brukar biletet
- Appen les berre frå det opne API-et (GET). Ho lastar ikkje opp eller endrar bilete, og har ingen innlogging eller backend
- K.I.-filteret kan berre vise K.I.-genererte bilete, ikkje skjule dei (sjå Fallgruver)

## Køyring

- `npm install`, deretter `npm run dev` (http://localhost:5173)
- `npm run build` byggjer til `dist/`, `npm run preview` viser bygget lokalt. Mappa er i .gitignore, Vercel byggjer sjølv ved push til `main` (ndlabilder.vercel.app)
- Vite 8 krev Node 20.19+ eller 22.12+. Det finst ingen testar eller lint-steg

## Struktur

- `src/ImageSearchApp.jsx`: heile appen (søk, filter, sortering, kort, dialog, nedlasting)
- `src/index.css`: Tailwind-tema med NDLA-fargar. Fonten `NDLA-Satoshi` er sett i temaet, men ingen fontfil er lasta (`@font-face` manglar), så i praksis blir Arial brukt
- `src/main.jsx` og `index.html`: oppstart
- API: `https://api.ndla.no/image-api/v3/images`

## Fallgruver

- Query-parametrane brukar bindestrek (`page-size`, `model-released`, `ai-generated`, `query-fields`), og `page` byrjar på 1
- Filtrering skjer i API-et, ikkje i nettlesaren
- «Berre opne lisensar» sender ingen `license`-parameter. API-et utelèt då `COPYRIGHTED` av seg sjølv. Inaktive bilete er skjulte med `inactive=false` til brukaren vel å vise dei
- Søket sender alltid `fallback=false` (ingen reservespråk) og `language`, som er `*` for alle språk
- Sortering blir sendt som `sort=-felt` (fallande) eller `sort=felt` (stigande)
- Søkjeord, filter, språk og søkjefelt blir lagra i `search` og gjeld først når ein trykkjer Søk. Sortering, rekkjefølgje og treff per side gjeld med ein gong og set `page` til 1. Nye filter må difor inn i `startNewSearch`
- `ai-generated` manglar på dei fleste bileta. Me kan difor berre filtrere *til* K.I.-genererte, ikkje *bort* frå dei
- Miniatyrbilete brukar varianten med `size === "small"` frå API-et, med `imageUrl` som reserve

## Reglar

- Bruk git med små, tydelege commits, og aldri push direkte til `main`. Bruk eiga grein og PR
- Trygg .gitignore, ingen hemmelegheiter eller tokens i repoet (`.env*` er alt ignorert)
- Sikkerheit: sjå gjennom `git diff --cached` etter nøklar, tokens og passord før kvar commit. Ikkje lim hemmelegheiter inn i commit-meldingar, PR-ar eller issues
- Appen treng ingen nøklar (opent API, ingen backend), så det skal heller ikkje finnast `.env`-filer eller tokens i repoet. `.gitignore` dekkjer `.env*`, `*.pem`, `*.key` og `.vercel`
- Data frå API-et blir berre vist via React (JSX). Ikkje bruk `dangerouslySetInnerHTML`, `innerHTML`, `eval` eller `document.write` med ekstern data
- Eksterne lenker frå API-et (lisens-URL) skal ha `target="_blank"` saman med `rel="noopener noreferrer"`. URL-ar frå API-et (`license.url`, `imageUrl`) blir sette rett inn i `href` og `src` utan kontroll av skjema, så ikkje bruk dei i nye stader utan å sjekke at dei startar med `https://`
- Køyr `npm audit --omit=dev` etter endringar i avhengigheiter (0 funn 2026-12-28). Dependabot security updates er på i GitHub, og det finst ingen GitHub Actions (ingen `.github/`). Legg me til ein workflow: minimale `permissions`, ikkje `pull_request_target`, helst actions pinna til commit-SHA
- Repoet er offentleg. Secret scanning og push protection er av i GitHub (sjekka 2026-12-28). Eigaren bør skru dei på (Settings, Code security). Ikkje endre GitHub-innstillingar frå Claude
- Oppdater README.md når noko endrar seg
- Bruk /ndla-brand for UI
- Skriv nynorsk, utan tankestrek, bruk «me» og «K.I.»
- Gjer berre det som er bede om, kvar endra linje skal følgje av oppgåva
