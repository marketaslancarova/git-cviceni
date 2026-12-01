# Cvičení: merge conflict a cherry-pick

Cvičný projekt s připravenou historií. Nic nemůžete pokazit: když se ztratíte, složku smažte a ZIP rozbalte znovu.

## Větve

- `main` je hlavní verze webu.
- `nadpis` má jiný nadpis stránky než `main`.
- `experiment` má dva commity: nedokončený tmavý režim a hotovou opravu fokusu.

## Úkol 1: merge conflict

1. `git switch main`
2. `git merge nadpis` (Git ohlásí konflikt, to je správně)
3. Otevřete `index.html` a najděte značky `<<<<<<<`, `=======` a `>>>>>>>`.
4. Nechte jeden nadpis: `Objednejte si konzultaci s designérem`. Značky smažte.
5. `git add index.html`
6. `git commit -m "Sloučí větev nadpis a sjednotí nadpis"`

Zpět na začátek během konfliktu: `git merge --abort`

## Úkol 2: cherry-pick

1. `git log experiment --oneline`
2. Najděte commit „Opraví viditelný fokus tlačítka“ a zkopírujte jeho kód.
3. `git cherry-pick KOD_COMMITU`
4. Otevřete `index.html` v prohlížeči a stiskněte Tab. Kolem tlačítka má být rámeček.

## Kontrola

- `git status` hlásí čistý stav.
- V `index.html` nejsou žádné značky konfliktu.
- Tlačítko má viditelný fokus.
- Soubor `tmavy-rezim.css` ve větvi `main` není.
- `git log --oneline --graph --all` ukazuje sloučení i přenesenou opravu.
