1. Strona webowa:
 - po wyłączeniu okna przeglądarki nie jest usuwany obiekt sesji
 - dopuszczone są mieszkania o takiej samej nazwie (błąd przy edycji)
 - spacja w nazwie użytkownika bądź mieszkania powoduję wyłączenie się serwera NodeJS
 - nie można cofnąć z powrotem rezerwacji produktu

2. Aplikacja mobilna
 - problem z dodawaniem produktów podczas zmiany mieszkania gdy użytkownik zalogowany na inne mieszkanie.

3. Serwer
 - mało bezpieczny, nie hashowany token, z nieskończoną ważnością
 - brak odrzuciania duplikatów w nazwach mieszkań