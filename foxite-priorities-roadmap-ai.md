# Foxite — Priorytety realizacji

## Zasada priorytetyzacji

**P0** — Bez tego aplikacja nie ma sensu  
**P1** — Znacząco zwiększa wartość, rób zaraz po P0  
**P2** — Ważne dla wzrostu, ale można żyć bez  
**P3** — Nice to have, gdy będzie czas  

---

## Faza 1: Fundament (Tydzień 1-2)

> Cel: Użytkownik może założyć konto i dodać pierwszą replikę

| ID | Funkcja | Priorytet | Effort |
|----|---------|-----------|--------|
| F1.1 | Rejestracja email + hasło | P0 | 2h |
| F1.2 | Logowanie | P0 | 1h |
| F1.3 | Profil: nick, avatar, województwo | P0 | 2h |
| F1.4 | Dodawanie repliki (nazwa, producent, model, kategoria) | P0 | 3h |
| F1.5 | Upload zdjęć repliki (1-5) | P0 | 3h |
| F1.6 | Lista replik w arsenale | P0 | 2h |
| F1.7 | Widok pojedynczej repliki | P0 | 2h |

**Deliverable:** Użytkownik widzi swój arsenał ze zdjęciami.

---

## Faza 2: Killer Feature (Tydzień 2-3)

> Cel: Pełna dokumentacja modyfikacji — to Cię wyróżnia

| ID | Funkcja | Priorytet | Effort |
|----|---------|-----------|--------|
| F2.1 | Dodawanie modyfikacji do repliki | P0 | 3h |
| F2.2 | Kategorie modyfikacji (lufa, hop-up, gearbox, etc.) | P0 | 1h |
| F2.3 | Dane modyfikacji: część, producent, cena, data | P0 | 2h |
| F2.4 | Kto instalował (sam / serwis) | P1 | 1h |
| F2.5 | Lista modyfikacji jako timeline | P0 | 2h |
| F2.6 | Suma wydatków na modyfikacje | P0 | 1h |
| F2.7 | Suma całkowita (replika + mody) | P0 | 0.5h |
| F2.8 | Edycja/usuwanie modyfikacji | P0 | 1.5h |
| F2.9 | Oznaczenie "wymienione/usunięte" | P2 | 1h |

**Deliverable:** Pełna historia tuningów z kosztami.

---

## Faza 3: Viralowość (Tydzień 3-4)

> Cel: Użytkownik może się pochwalić i przyciągnąć innych

| ID | Funkcja | Priorytet | Effort |
|----|---------|-----------|--------|
| F3.1 | Publiczny profil (foxite.pl/u/nick) | P0 | 2h |
| F3.2 | Publiczny widok repliki | P0 | 1h |
| F3.3 | Przycisk "Udostępnij" (kopiuj link) | P0 | 0.5h |
| F3.4 | Widok publiczny bez logowania | P0 | 1h |
| F3.5 | SEO: meta tagi, Open Graph (podgląd na FB) | P1 | 2h |
| F3.6 | Ustawienia prywatności (ukryj ceny) | P1 | 1.5h |
| F3.7 | Logowanie przez Google | P1 | 2h |
| F3.8 | Logowanie przez Facebook | P2 | 2h |

**Deliverable:** Link do arsenału wygląda dobrze na FB/Discord.

---

## Faza 4: Rozbudowa arsenału (Tydzień 4-5)

> Cel: Więcej danych, lepsza użyteczność

| ID | Funkcja | Priorytet | Effort |
|----|---------|-----------|--------|
| F4.1 | Parametry repliki: FPS, napęd, waga, długość lufy | P1 | 2h |
| F4.2 | Data zakupu, cena zakupu | P1 | 1h |
| F4.3 | Status repliki: aktywna/na sprzedaż/sprzedana/w serwisie | P1 | 1.5h |
| F4.4 | Logowanie pomiarów FPS (data + wartość) | P1 | 2h |
| F4.5 | Historia pomiarów FPS | P2 | 1h |
| F4.6 | Notatki prywatne do repliki | P2 | 1h |
| F4.7 | Dashboard: liczba replik, łączna wartość | P1 | 2h |
| F4.8 | Widok galerii vs lista | P2 | 2h |

**Deliverable:** Arsenał z pełnymi danymi i statystykami.

---

## Faza 5: Mapa i discovery (Tydzień 5-6)

> Cel: Powód żeby wracać + SEO

| ID | Funkcja | Priorytet | Effort |
|----|---------|-----------|--------|
| F5.1 | Lista pól gry (manual seed 50-100 pól) | P1 | 4h (dane) + 3h (kod) |
| F5.2 | Mapa Polski z pinami | P1 | 3h |
| F5.3 | Profil pola: nazwa, lokalizacja, typ, zdjęcia | P1 | 2h |
| F5.4 | Filtrowanie: województwo, typ terenu | P1 | 2h |
| F5.5 | Recenzje pól (1-5 + tekst) | P2 | 3h |
| F5.6 | "Byłem tu" — oznaczanie | P2 | 1.5h |
| F5.7 | Zgłaszanie nowych pól | P2 | 2h |

**Deliverable:** Mapa pól ASG w Polsce.

---

## Faza 6: Eventy (Tydzień 6-8)

> Cel: Kalendarz wydarzeń, zapisy

| ID | Funkcja | Priorytet | Effort |
|----|---------|-----------|--------|
| F6.1 | Lista eventów (seed lub agregacja) | P1 | 4h |
| F6.2 | Filtrowanie: data, lokalizacja, typ | P1 | 2h |
| F6.3 | Szczegóły eventu (bez logowania) | P1 | 2h |
| F6.4 | "Zapisz do kalendarza" (osobisty) | P1 | 2h |
| F6.5 | Tworzenie eventu przez organizatora | P2 | 4h |
| F6.6 | System zapisów z limitem | P2 | 4h |
| F6.7 | Lista rezerwowa | P2 | 2h |
| F6.8 | Powiadomienia email o evencie | P2 | 3h |
| F6.9 | Panel organizatora (lista zapisanych) | P2 | 3h |
| F6.10 | Podsumowanie po evencie + galeria | P3 | 4h |

**Deliverable:** Działający kalendarz z zapisami.

---

## Faza 7: Drużyny (Tydzień 8-10)

> Cel: Efekty sieciowe, retencja

| ID | Funkcja | Priorytet | Effort |
|----|---------|-----------|--------|
| F7.1 | Tworzenie drużyny (nazwa, logo, opis) | P2 | 3h |
| F7.2 | Zapraszanie przez link | P2 | 2h |
| F7.3 | Role: właściciel, oficer, członek | P2 | 2h |
| F7.4 | Profil publiczny drużyny | P2 | 2h |
| F7.5 | Lista członków | P2 | 1h |
| F7.6 | Badge drużyny na profilu gracza | P2 | 1h |
| F7.7 | Prywatna tablica ogłoszeń | P3 | 4h |
| F7.8 | Wspólny kalendarz drużyny | P3 | 3h |
| F7.9 | Email do członków | P3 | 2h |

**Deliverable:** Drużyny z podstawowymi funkcjami.

---

## Faza 8: Katalog serwisów (Tydzień 10-12)

> Cel: Wartość dla szukających napraw

| ID | Funkcja | Priorytet | Effort |
|----|---------|-----------|--------|
| F8.1 | Lista serwisów (manual seed) | P2 | 3h (dane) + 2h (kod) |
| F8.2 | Profil serwisu: dane, kontakt, specjalizacje | P2 | 3h |
| F8.3 | Filtrowanie: lokalizacja, specjalizacja | P2 | 2h |
| F8.4 | Recenzje serwisów | P2 | 3h |
| F8.5 | Rejestracja serwisu przez właściciela | P2 | 3h |
| F8.6 | Weryfikacja serwisu (manual) | P3 | 2h |
| F8.7 | Panel serwisu: statystyki | P3 | 3h |
| F8.8 | Galeria realizacji | P3 | 3h |
| F8.9 | Odpowiadanie na recenzje | P3 | 2h |
| F8.10 | System zleceń przez Foxite | P3 | 8h |
| F8.11 | Promowanie płatne | P3 | 5h |

**Deliverable:** Katalog serwisów z recenzjami.

---

## Faza 9: Giełda (Tydzień 12-14)

> Cel: Marketplace dla społeczności

| ID | Funkcja | Priorytet | Effort |
|----|---------|-----------|--------|
| F9.1 | Status "na sprzedaż" w replice → ogłoszenie | P2 | 2h |
| F9.2 | Dane ogłoszenia: cena, stan, wysyłka | P2 | 2h |
| F9.3 | Lista ogłoszeń (giełda) | P2 | 2h |
| F9.4 | Filtrowanie: kategoria, cena, lokalizacja | P2 | 2h |
| F9.5 | Wewnętrzne wiadomości | P2 | 5h |
| F9.6 | Oznaczenie "sprzedane" | P2 | 1h |
| F9.7 | Ogłoszenia "szukam" | P3 | 3h |
| F9.8 | Ogłoszenia wyposażenia (nie tylko replik) | P3 | 2h |
| F9.9 | Historia transakcji w profilu | P3 | 2h |

**Deliverable:** Podstawowy marketplace.

---

## Faza 10: Social i gamifikacja (Tydzień 14+)

> Cel: Engagement, retencja długoterminowa

| ID | Funkcja | Priorytet | Effort |
|----|---------|-----------|--------|
| F10.1 | Obserwowanie graczy | P3 | 2h |
| F10.2 | Feed aktywności | P3 | 4h |
| F10.3 | Polubienia arsenałów | P3 | 2h |
| F10.4 | Komentarze pod replikami | P3 | 3h |
| F10.5 | Statystyki: gry w roku, pola, wydatki | P3 | 3h |
| F10.6 | Podsumowanie roczne | P3 | 4h |
| F10.7 | Odznaki / achievementy | P3 | 5h |
| F10.8 | Eksport do PDF | P3 | 3h |

---

## Podsumowanie: co robić kiedy

| Tydzień | Faza | Główny cel |
|---------|------|------------|
| 1-2 | Faza 1 | Auth + arsenał podstawowy |
| 2-3 | Faza 2 | Modyfikacje i tuning |
| 3-4 | Faza 3 | Publiczne profile, sharing |
| 4-5 | Faza 4 | Rozbudowa arsenału |
| 5-6 | Faza 5 | Mapa pól gry |
| 6-8 | Faza 6 | Eventy i kalendarz |
| 8-10 | Faza 7 | Drużyny |
| 10-12 | Faza 8 | Katalog serwisów |
| 12-14 | Faza 9 | Giełda |
| 14+ | Faza 10 | Social, gamifikacja |

---

## MVP na dofinansowanie (4 tygodnie)

Fazy 1-3 = działająca aplikacja z unikalną wartością:

✅ Rejestracja i logowanie  
✅ Profil gracza  
✅ Arsenał z replikami i zdjęciami  
✅ Modyfikacje z historią i kosztami  
✅ Publiczny profil do udostępniania  
✅ Podstawowe SEO  

**Szacowany czas: 35-40h**
