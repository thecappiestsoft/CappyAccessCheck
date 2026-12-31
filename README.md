# CappyAccessCheck – czy każdy to odczyta?

🌐 **Opis, zrzuty ekranu i wskazówki dla nauczycieli:** [CappyAccessCheck na CappySoft.pl](https://cappysoft.pl/2026/12/25/cappyaccesscheck/)

**Aplikacja: https://app.cappysoft.pl/CappyAccessCheck/**

Narzędzie dla nauczyciela. Sprawdza slajd, kartę pracy, zdjęcie albo stronę HTML: czy odczytają je osoby z zaburzeniem widzenia barw, uczniowie z ostatniej ławki i osoby z dysleksją.

Otwórz `index.html` w przeglądarce. Nie trzeba niczego instalować ani zakładać konta. Aplikacja działa po polsku i po angielsku.

## Co jest w środku

- **Obraz:** plik PNG, JPG, WEBP, skan w PDF albo zrzut ekranu wklejony przez Ctrl+V. Symulacja deuteranopii, protanopii, tritanopii i odcieni szarości z suwakiem siły, widok z kurtyną lub obok siebie, lista kolorów, które się zlewają, zapis do PNG.
- **Ostatnia ławka:** szerokość obrazu, odległość i ostrość wzroku; program podaje też najmniejszą czcionkę na slajdzie.
- **Kolory:** kontrast według WCAG, najbliższy dobry kolor w tym samym odcieniu, pipeta, sprawdzanie własnej palety, bezpieczne palety do skopiowania.
- **HTML:** lista miejsc ze zbyt małym kontrastem, drobnym lub wyjustowanym tekstem, zbyt długimi wierszami, obrazami bez opisu.
- **Tekst:** dwanaście pytań o kartkę dla ucznia z dysleksją, z przykładami.
- **Raport:** wyniki ze wszystkich zakładek na wydruku.

## Dobrze wiedzieć

- Symulacja jest przybliżeniem (Machado, Oliveira, Fernandes, 2009). Każdy widzi trochę inaczej, więc najlepiej zapytać ucznia.
- Dokumentu PDF z tekstem program nie otworzy. Wystarczy zrzut ekranu strony.
- Sprawdzana strona HTML jest otwierana w zamkniętej ramce: skrypty się nie uruchamiają, a pliki z sieci nie są pobierane.
- Obrazy i strony nie są zapisywane. Pliki nie opuszczają komputera.

## Testy

```
node tools/test.js
node tools/przegladarka.js
```

Drugi test potrzebuje przeglądarki Chrome.

Licencja MIT. [cappysoft.pl](https://cappysoft.pl)

## Program na Windows, macOS i Linux

Gotowe wersje, które działają bez internetu i przeglądarki, są w [wydaniach](https://github.com/thecappiestsoft/CappyAccessCheck/releases/latest). Nie mają płatnego podpisu, więc przy pierwszym uruchomieniu system pokaże ostrzeżenie.

Buduje je GitHub Actions z folderu [`desktop/`](desktop): podnieś wersję w `desktop/package.json`, scal zmianę i dodaj tag z tym samym numerem, np. `v1.0.1`. Paczki trafią do szkicu wydania.
