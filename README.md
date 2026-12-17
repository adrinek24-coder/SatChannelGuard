# SatChannel Guard

Wtyczka dla dekoderów **Enigma2 (OpenPLi 9.x / 10.x)**, która pilnuje aktualności Twojej listy kanałów satelitarnych (Hot Bird 13°E i inne wykryte satelity) na podstawie **KingOfSat** — i naprawia niedziałające kanały w miejscu, bez naruszania układu bukietów.

## Główne funkcje
- **Wykrywanie przeniesionych i martwych kanałów (`SID/TSID/ONID`):** Sprawdza każdy kanał z Twoich bukietów `userbouquet.*.tv` względem aktualnego katalogu KingOfSat — wykrywa przeniesienia nawet wtedy, gdy stary transponder nadal nadaje inne stacje.
- **Podmiana w miejscu (układ listy bez zmian):** Modyfikuje wyłącznie pojedynczą linijkę `#SERVICE` na pierwotnej pozycji. Kolejność kanałów, numeracja, markery i własne opisy `#DESCRIPTION` pozostają nietknięte.
- **Brak wymogu ręcznego skanowania satelity:** Jeśli nowy transponder lub usługa nie istnieją jeszcze w lokalnej bazie `lamedb` (obsługuje `lamedb` v4 oraz `lamedb5`), wtyczka sama dopisze brakujące wpisy przed podmianą.
- **Naprawa oglądanego kanału (podwójne SID + ECM):** Wykrywa alternatywne `SID` dla aktualnie oglądanego kanału (np. podwójny TVN Turbo HD na 11508 V), sprawdza na żywo `/tmp/ecm.info` i pozwala podmienić wpis jednym kliknięciem.
- **Harmonogram 24 h i kopie bezpieczeństwa:** Opcjonalne automatyczne sprawdzanie i podmiana raz na dobę. Przed każdą modyfikacją powstaje pełna kopia zapasowa `lamedb` i bukietów z możliwością szybkiego cofnięcia zmiany.
- **Auto-aktualizacja z GitHuba:** Ciche sprawdzanie nowych wydań co 24 h (z powiadomieniem na TV) oraz pobieranie i instalacja paczek `.ipk` przez `opkg` z możliwością **Restartu GUI** prosto z pilota.

## Instalacja (pierwszy raz)
1. Pobierz najnowszy plik `.ipk` z zakładki **Releases** i skopiuj go do `/tmp` na dekoderze.
2. Zainstaluj przez SSH/Telnet:
   ```bash
   opkg install --force-overwrite /tmp/enigma2-plugin-extensions-satchannelguard_*.ipk
