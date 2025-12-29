# 🚀 INSTRUKCJA WGRANIA NA GITHUB

## Krok 1: Stwórz repozytorium na GitHub

1. Zaloguj się na **github.com**
2. Kliknij **"+"** w prawym górnym rogu → **"New repository"**
3. Wypełnij:
   ```
   Repository name: kraljic-case-study
   Description: Kraljic Matrix Case Study - Strategic Procurement Analysis
   ☑ Public
   ☑ Add a README file (odznacz - mamy własny!)
   ```
4. Kliknij **"Create repository"**

---

## Krok 2: Wgraj pliki

### Metoda A: Przez przeglądarkę (najłatwiejsza)

1. W swoim nowym repo kliknij **"uploading an existing file"**
2. Przeciągnij wszystkie pliki z folderu:
   - `index.html`
   - `README.md`
   - `.gitignore`
3. W polu "Commit changes" wpisz: `Initial commit - Kraljic case study`
4. Kliknij **"Commit changes"**

### Metoda B: Przez Git (dla zaawansowanych)

```bash
# W folderze gdzie masz pliki
git init
git add .
git commit -m "Initial commit - Kraljic case study"
git branch -M main
git remote add origin https://github.com/TWOJ-USERNAME/kraljic-case-study.git
git push -u origin main
```

---

## Krok 3: Włącz GitHub Pages

1. W swoim repo idź do **Settings** (zakładka na górze)
2. W menu po lewej kliknij **"Pages"**
3. W sekcji **"Source"**:
   ```
   Branch: main
   Folder: / (root)
   ```
4. Kliknij **"Save"**
5. Poczekaj 2-3 minuty

---

## Krok 4: Sprawdź stronę!

Twoja strona będzie dostępna na:
```
https://TWOJ-USERNAME.github.io/kraljic-case-study/
```

GitHub pokaże Ci dokładny URL na górze strony Settings → Pages.

---

## ✅ GOTOWE!

Teraz możesz:
- 🔗 Udostępnić link znajomym/rekruterom
- 📱 Dodać link do CV / LinkedIn
- 🎓 Używać w prezentacjach / portfolio

---

## 🔄 Aktualizacja strony w przyszłości

Jeśli chcesz coś zmienić:

1. Edytuj `index.html` lokalnie
2. W repo na GitHub:
   - Kliknij na plik `index.html`
   - Kliknij ikonę ✏️ (Edit)
   - Wklej nową treść
   - Commit changes
3. Strona zaktualizuje się automatycznie w 1-2 minuty!

---

## 🆘 Pomoc

Jeśli coś nie działa:
- Sprawdź czy Settings → Pages pokazuje zielony checkmark ✅
- Sprawdź czy Branch ustawiony na "main"
- Poczekaj 5 minut i odśwież stronę
- Spróbuj w trybie incognito (Ctrl+Shift+N)

---

**Powodzenia!** 🎉
