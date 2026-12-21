# IEM Guide
## This is a personal project that aims to help the consumers pick an IEM based on their personal preference

iem-guide/
├─ data/
│  └─ iems.json                 the catalog
├─ docs/
│  ├─ rubric.md                 rating rules, labels, price tiers
│  └─ decisions/                short decision records
├─ public/                      static assets
├─ scripts/
│  └─ validate-data.ts          fails if iems.json is invalid
├─ src/
│  ├─ app/
│  │  ├─ page.tsx               Home / Finder
│  │  ├─ results/page.tsx       Results
│  │  ├─ iems/[slug]/page.tsx   IEM detail
│  │  └─ glossary/page.tsx      Glossary
│  ├─ components/               IEM card, preference picker, price filter
│  └─ lib/
│     ├─ schema.ts              Zod schema, Iem type
│     ├─ signature.ts           ratings to label
│     ├─ match.ts               preference to ranked IEMs
│     └─ data.ts                loads and validates the catalog
├─ tests/                       Vitest tests (or next to the files they test)
├─ .github/workflows/ci.yml
├─ .editorconfig  
├─ .gitignore  
├─ .nvmrc  
├─ README.md