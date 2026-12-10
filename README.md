# NovaRynek 1.3.3 — Fabric 1.21.4 / Java 21

Lokalna symulacja, niezależna od EasyCzek i /ah. Zawiera 2800 przykładowych ofert (100 stron po 28). Migracja zastępuje stary katalog przykładowy, tworzy kopię fakerynek-before-v4.json i zachowuje dotychczasowe saldo i własne wpisy (netherytowe są ukrywane). Nowy katalog to inspirowane serwerem lokalne modele, nie autentyczne przedmioty. Zakup nie wysyła komunikatu na czat. Liczba stron może być inna po migracji, filtrach lub błędnych ofertach.

- /fr i /rynek: rynek DEMO z przyciemnionym tłem i nowym układem lore.
- Czerwony/jasnozielony barwnik: poprzednia/następna strona; Shift+LPM: pierwsza/ostatnia.
- H: portfel, dodawanie środków, wydatki; /novaportfel działa awaryjnie.
- H → FAKE SCOREBOARD: ON/OFF. ON podmienia wyłącznie renderowaną kwotę przy „Stan konta:” na saldo lokalne; OFF przywraca oryginalny widok. Domyślnie OFF, ustawienie zapisuje się w config/novarynek-wallet.json. Brak pasującego wiersza = brak zmian. Nie zmienia danych serwera.
- /ah i EasyCzek: bez zmian.

Rozpakuj ZIP, prześlij cały folder src, pliki Gradle i .github/workflows/main.yml na GitHub. Actions → Build NovaRynek → najnowszy run → Artifacts → NovaRynek. Rozpakuj artefakt i wgraj wewnętrzny NovaRynek-1.3.3.jar do mods (usuń poprzedni JAR, zachowaj config). Wymaga Fabric API 1.21.4. Nie wykonano pełnej kompilacji ani testu w grze.
