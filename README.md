# Uwaga, Pieczka!

Gra przeglądarkowa **Uwaga, Pieczka! v43** (ZST Wodzisław) + strona wokół niej.

## 🎮 Zagraj

| Co | Link |
| --- | --- |
| **Strona główna** | https://htmlpreview.github.io/?https://github.com/lubie67strony/pieczka-atakuje/blob/main/index.html |
| **Gra (pełny ekran)** | https://htmlpreview.github.io/?https://github.com/lubie67strony/pieczka-atakuje/blob/main/gra.html |
| **Własny hosting (GitHub Pages)** | https://lubie67strony.github.io/pieczka-atakuje/ |

> GitHub Pages trzeba raz włączyć: **Settings → Pages → Source: GitHub Actions**
> (https://github.com/lubie67strony/pieczka-atakuje/settings/pages).
> Workflow `pages.yml` publikuje stronę automatycznie przy każdym pushu do `main`.
> Dopóki Pages nie jest włączony, używaj linków `htmlpreview.github.io` z tabeli.

Sterowanie: `WASD` ruch · `Shift` bieg · mysz rozglądanie · `G` akcja w sali ·
`E` vape · `F` telefon · `M` plan szkoły · `Spacja` buch · drzwi otwierają się
automatycznie z bliska. Gdy gra złapie kursor, kliknij planszę; `Esc` wychodzi.

## Co jest w repo

- `index.html` — strona wokół gry (landing, podgląd, instrukcja)
- `gra.html` — cała gra w jednym pliku (Three.js w środku, działa offline)
- `INSTRUKCJA.txt` — oryginalna instrukcja z ZIP-a
- `styles.css` — styl strony
- `.github/workflows/pages.yml` — publikacja na GitHub Pages

## Uruchomienie lokalne

Gra jest statyczna, ale warto podać ją przez HTTP (blokada kursora / moduły):

```bash
python3 -m http.server 8000
# http://localhost:8000
```
