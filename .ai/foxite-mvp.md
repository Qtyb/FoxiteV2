# Aplikacja - Foxite (MVP)

## Główny problem
Gracze ASG w Polsce nie mają dedykowanego narzędzia do zarządzania swoim ekwipunkiem i modyfikacjami replik. Żonglują między excelowymi tabelkami, notatkami w telefonie, zdjęciami w galerii i pamięcią - a gdy chcą coś zmienić w replice, tracą czas na sprawdzanie co już mają, jakie części pasują, i gdzie to wszystko zapisali. Brak centralnego miejsca do organizacji arsenału i historii wydatków na modyfikacje.

## Najmniejszy zestaw funkcjonalności

### Autentykacja i profil
- ✅ Rejestracja i logowanie (email + hasło)
- ✅ Weryfikacja emaila
- ✅ Podstawowy profil gracza (nick, miasto)
- ✅ Ustawienia prywatności profilu (publiczny/prywatny)

### Arsenal replik
- ✅ Dodawanie replik (producent, model, zdjęcie, cena zakupu, data nabycia, stan)
- ✅ **Śledzenie zużycia repliki (licznik wystrzelonych kulek)**
- ✅ Edycja i usuwanie replik
- ✅ Lista wszystkich replik użytkownika
- ✅ Szczegóły pojedynczej repliki z historią modyfikacji

### Modyfikacje
- ✅ Dodawanie modyfikacji do repliki (kategoria, nazwa części, koszt, data wymiany, notatka)
- ✅ **AI: Auto-kategoryzacja części** (hopup, lufa, silnik, mosfet, optyka, etc.)
- ✅ **AI: OCR skanowanie paragonów/faktur** (automatyczne wyciąganie: nazw produktów, cen, daty zakupu, nazwy sklepu)
- ✅ Edycja i usuwanie modyfikacji
- ✅ Historia zmian w replice (timeline modyfikacji)
- ✅ Suma wydatków na replikę (total cost tracking)

### Publiczne profile
- ✅ Udostępnianie profilu publicznie (pokazanie arsenału)
- ✅ Generowanie linku do profilu publicznego
- ✅ Przeglądanie profili innych użytkowników
- ✅ Podstawowe filtry (miasto)
- ✅ Podstawowe SEO dla profili publicznych

## Co NIE wchodzi w zakres MVP

### Mobile App
- ❌ Aplikacja mobilna (Android/iOS)
- ❌ Natywne funkcje mobile (push notifications, camera API)
- ❌ Progressive Web App (PWA)

### Funkcjonalności społecznościowe
- ❌ System komentarzy i ocen
- ❌ Czat między użytkownikami
- ❌ Obserwowanie innych graczy (follow/followers)
- ❌ Gamifikacja (osiągnięcia, rankingi, poziomy)
- ❌ Porównywanie setupów między użytkownikami
- ❌ Rekomendacje części na podstawie innych setupów

### Funkcje drużynowe
- ❌ Zarządzanie drużyną/teamem
- ❌ Organizacja wspólnych gier
- ❌ Wewnętrzny chat drużynowy
- ❌ Zarządzanie rolem w drużynie

### Eventy i lokalizacje
- ❌ Mapa pól gry
- ❌ Kalendarz eventów ASG
- ❌ Zapisywanie się na eventy
- ❌ Recenzje i oceny pól gry

### Marketplace i serwisy
- ❌ Katalog serwisów ASG z wyszukiwaniem
- ❌ Katalog sklepów ASG
- ❌ Giełda/marketplace do sprzedaży używanego sprzętu
- ❌ **Wystawianie swojego sprzętu na sprzedaż z pełną historią modyfikacji**
- ❌ System rezerwacji terminów w serwisach
- ❌ Oceny i opinie o serwisach
- ❌ System płatności i transakcji
- ❌ Wiadomości prywatne między kupującym a sprzedającym

### Rozbudowana baza arsenału
- ❌ Pełny katalog części z API producentów
- ❌ Specyfikacje techniczne części z bazy danych
- ❌ Kompatybilność części między modelami
- ❌ Automatyczne sugestie upgradeów

### Zaawansowane funkcje AI
- ❌ Rozpoznawanie modelu repliki ze zdjęcia
- ❌ Chatbot do pomocy w wyborze części
- ❌ Rekomendacje personalizowane na podstawie stylu gry

### Zaawansowane śledzenie zużycia
- ❌ Automatyczne liczenie kulek z EOL (End Of Life) części na podstawie zużycia
- ❌ Predykcja kiedy wymienić części bazując na ilości wystrzelonych kulek
- ❌ Historia zmian licznika kulek (wykresy, statystyki)
- ❌ Integracja z chronografem przez Bluetooth
- ❌ Automatyczne logowanie sesji gier z GPS i czasem

### Funkcje techniczne
- ❌ Logowanie przez Google OAuth
- ❌ Notyfikacje push
- ❌ Eksport danych do PDF/Excel
- ❌ Integracje z zewnętrznymi sklepami (import zamówień)
- ❌ Współdzielenie profilu na social media (Facebook, Instagram)
- ❌ Zaawansowane wyszukiwanie i filtry (po producencie, cenie, dacie)
- ❌ Statystyki i wykresy wydatków w czasie
- ❌ System tagów i kategorii niestandardowych

## Kryteria sukcesu

### Metryki techniczne (must-have w 4 tygodnie po launch)
- ✅ **Stabilność:** App crash rate <1% przy podstawowych operacjach
- ✅ **UX:** 80%+ użytkowników kończy onboarding (dodaje minimum 1 replikę)

### Metryki biznesowe (miesiąc po starcie - wszystkie powinny rosnąć)
- 🎯 **Monthly Active Users (MAU):** 100+ aktywnych użytkowników
- 🎯 **Retention Rate (7-day):** 60%+ użytkowników wraca do aplikacji w ciągu 7 dni
- 🎯 **Average Replicas per User:** Średnio 2+ repliki na aktywnego użytkownika
- 🎯 **OCR Adoption Rate:** 40%+ użytkowników używa OCR do dodawania modyfikacji
- 🎯 **Round Counter Usage:** 50%+ użytkowników aktualizuje licznik kulek przynajmniej raz
- 🎯 **Profile Share Rate:** 20%+ użytkowników udostępnia swój publiczny profil

### Cel biznesowy MVP
**Zwalidować hipotezę:** Czy polscy gracze ASG potrzebują dedykowanego narzędzia do zarządzania arsenałem i czy są skłonni regularnie z niego korzystać? Czy funkcja OCR paragonów i tracking zużycia replik są wystarczającymi wyróżnikami, żeby przyciągnąć early adopters i utrzymać ich zaangażowanie?
