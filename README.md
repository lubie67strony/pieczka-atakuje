# Uwaga, Pieczka!

Strona + gra przeglądarkowa **Uwaga, Pieczka! v43** (ZST Wodzisław).

- `index.html` — strona wokół gry (landing, podgląd, instrukcja)
- `gra.html` — cała gra w jednym pliku (Three.js w środku, działa offline)
- `INSTRUKCJA.txt` — oryginalna instrukcja z ZIP-a
- `styles.css` — styl strony

## Uruchomienie lokalne

Gra jest statyczna, ale warto podać ją przez HTTP (blokada kursora / moduły):

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Publikacja

Strona hostowana jest przez GitHub Pages z gałęzi `gh-pages`.
Po zmianach w `main` uruchom workflow „Deploy strony na GitHub Pages”.

## Sterowanie

`WASD` ruch · `Shift` bieg · mysz rozglądanie · `G` akcja w sali · `E` vape ·
`F` telefon · `M` plan szkoły · `Spacja` buch · drzwi otwierają się automatycznie z bliska.
