# ROADMAP — genealogy-matriky

Nástroje pro matriky SOA Praha: stahovač, OCR do JSONL, SQLite databáze osob a webový rodokmen na GitHub Pages; fine-tuning OCR (Qwen2.5-VL)

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: spí
- Poslední commit 2026-11-17

## Zbývá

- [ ] Po 1929 nelze z veřejných matrik (ochranná lhůta); jen přes matriční úřad nebo rodinnou paměť.
- [ ] Fine-tuning OCR, fáze B: latina/němčina/starý kurent, negativní vzorky, více knih a érů; `split.go` hinty L/R natvrdo pro „oddaní“, jemnější mřížka Pchery 12 (`matrika-ocr/finetune/README.md`).
- [ ] Schémata `narozeni`/`umrti` jsou drafty „k potvrzení“ (`matrika-ocr/README.md`).
- [ ] Dataset nepublikovat bez souhlasu SOA Praha (`matrika-ocr/finetune/README.md`).

## Poznámky

- Žádný formální plán; badatelské úkoly jsou v `RODOKMEN-VORECHOVSKY.md` §6, část je provedená.

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
