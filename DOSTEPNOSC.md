# Dostępność – CappyAccessCheck

Cel: WCAG 2.2, poziom AA. Wzorzec: cappy-a11y v1.
Ostatni przegląd: 2026-12-26 (axe-core w Chrome, obsługa klawiaturą sprawdzona skryptem, szerokość 320 px czyli powiększenie 400%, zwiększone odstępy tekstu, czytanie kodu).
Czytnik ekranu (NVDA) i test ręczny: jeszcze nie wykonane.

Błędy WCAG w axe przed i po poprawkach: 68 → 24 (pozostałe 24 to próbki kolorów opisane w „Znanych ograniczeniach”). Liczone łącznie na wszystkich ekranach, po polsku i angielsku, przy 1280 i 320 px. Test automatyczny wykrywa tylko część problemów.

## Spełnione

- [x] Język strony zmienia się razem z przełącznikiem PL/EN (3.1.1)
- [x] Tytuł z nazwą aplikacji i bieżącego ekranu (2.4.2)
- [x] Jeden nagłówek główny na każdym ekranie, `<main>`, link „Przejdź do treści” (1.3.1, 2.4.1)
- [x] Fokus zostaje na miejscu po przerysowaniu ekranu, a po zmianie ekranu przechodzi na treść (2.4.3)
- [x] Widoczny fokus: niebieska obwódka, co najmniej 3 : 1 na tle strony (2.4.7, 1.4.11)
- [x] Obsługa klawiaturą, z okien wychodzi się Esc (2.1.1, 2.1.2) – wyjątek w „Do zrobienia”
- [x] Brak skrótów jednoklawiszowych; Ctrl+V i Ctrl+Z mają modyfikator (2.1.4)
- [x] Kontrast tekstu interfejsu co najmniej 4,5 : 1 (1.4.3)
- [x] Obrazy na płótnie i próbki kolorów mają opis (1.1.1)
- [x] Wynik kontrastu, wynik sprawdzania HTML i krótkie komunikaty ogłaszane przez aria-live (4.1.3)
- [x] Kurtyna: zamiast przeciągania można użyć suwaka (2.5.7)
- [x] „Mniej ruchu” w oknie „Dane i ustawienia” zatrzymuje animacje (2.2.2)
- [x] Powiększenie 400% (320 px) bez przewijania strony w poziomie (1.4.10)
- [x] Zwiększone odstępy tekstu nie psują układu (1.4.12)
- [x] Cele kliknięcia co najmniej 24 px (2.5.8)

## Do zrobienia

- [ ] Pipeta: wybranie punktu na obrazie działa tylko myszą lub dotykiem (2.1.1). Klawiaturą można wpisać kolor w zakładce Kolory, ale nie pobrać go z obrazu.
- [ ] Raport: tabela kontrastów nie ma nagłówków kolumn (1.3.1).
- [ ] Test z NVDA i test ręczny klawiaturą.

## Znane ograniczenia

- Próbki „tak wygląda ten tekst” celowo pokazują za mały kontrast, bo to on jest wynikiem sprawdzania. Obok zawsze jest liczba i ocena słowna. Axe zgłasza je jako błędy.
- Symulacja widzenia jest obrazem. Czytnik poda jej nazwę, ale nie opisze treści wczytanego slajdu.

## Zgłaszanie problemów

Problemy z dostępnością: zakładka Issues w tym repozytorium albo kontakt przez cappysoft.pl.
