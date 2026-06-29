# HandyGo

Base front-end mobile-first del marketplace HandyGo, costruita con Next.js App Router, TypeScript e Tailwind CSS. La milestone usa esclusivamente dati demo tipizzati: non contiene database, autenticazione reale, API route o Server Actions.

## Avvio locale

```bash
npm install
npm run dev
```

Apri `http://localhost:3000`.

## Verifiche

```bash
npm run lint
npm run typecheck
npm run build
```

La build usa `output: "export"` e genera il sito statico in `out/`, predisposto per hosting statico/GitHub Pages. Per un repository di progetto potrebbe servire configurare in futuro `basePath` e `assetPrefix` con il nome del repository.

## Architettura

- `app/`: route App Router e pagine
- `components/ui/`: design system riutilizzabile
- `components/layout/`: shell, sidebar e navigazione mobile
- `components/cards/`: componenti del marketplace
- `lib/types.ts`: contratti di dominio
- `lib/mock-data.ts`: sorgente dati demo, sostituibile con repository Supabase
- `public/`: manifest, icona e service worker PWA

## Prossime milestone

I tipi e i componenti sono separati dalla sorgente dati per permettere l'introduzione di Supabase (auth, database, storage e realtime) senza cambiare la UI pubblica. I form sono intenzionalmente dimostrativi.
