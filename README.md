# Git — skrót instrukcji

## 1) Start (nowy folder + pierwszy push na GitHuba)
```bash
git init
git add .
git commit -m "Pierwszy commit"
git remote add origin [URL_REPOZYTORIUM]
git branch -M main
git push -u origin main
```

## 2) Praca na co dzień (zmiany / nowe pliki)
```bash
git status
git add .
git commit -m "Opis zmian"
git push
```

## ⚠️ Najczęstsze błędy
- Źle: `git commit - m "..."` → dobrze: `git commit -m "..."` (bez spacji)
- Dysk D w Git Bash: `cd /d`
- Dodawaj z rozszerzeniem: `git add przelewy.html` (nie `przelewy`)
- Pliki muszą być w folderze, gdzie zrobiłeś `git init`