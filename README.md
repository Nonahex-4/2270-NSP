# 2270

Top-down shooter napisany w czystym JavaScripcie i zamknięty w **jednym pliku HTML**. Bez frameworków, bez bundlera, bez assetów zewnętrznych: grafika, muzyka i efekty dźwiękowe są generowane w czasie rzeczywistym.

**Demo:** https://nonahex-4.github.io/2270-NSP/

<img width="1472" height="815" alt="image" src="https://github.com/user-attachments/assets/143207af-7deb-4e4b-b47f-85fdb512f43a" />

> [!WARNING]
> **Ostrzeżenie o epilepsji (photosensitivity warning).** Gra zawiera intensywnie migające światła, wysokokontrastowe wzory, aberrację chromatyczną i gwałtowne zmiany kolorów, zwłaszcza powyżej 67% oraz w trybie 200% Psychozy. U części osób mogą one wywołać napad padaczki fotogennej lub dyskomfort. Przy jakichkolwiek niepokojących objawach przerwij grę.

## Najważniejsze cechy

- **Single-file architecture**: cała gra to jeden `index.html`, uruchamiany bezpośrednio w przeglądarce lub z GitHub Pages.
- **Procedural audio (Web Audio API)**: muzyka (darksynth, industrial, breakcore) i efekty są syntezowane w locie. Każdy budynek i boss ma osobny utwór.
- **P2P multiplayer (PeerJS / WebRTC)**: architektura host-authoritative, do 6 graczy w pokoju, kody pokojów, migracja hosta, ponowne dołączanie po odświeżeniu i watchdogi rozłączeń. Snapshoty stanu są kompresowane do limitu pakietu danych.
- **Tryby**: kampania, Boss Rush, fale bez końca, Ciemność (dynamiczne oświetlenie), Arena PvP, Turniej PvP i wyzwania tygodnia.
- **System Psychozy (0-200%)**: mechanika, która wpływa jednocześnie na obraz, dźwięk i zachowanie wrogów.
- **Zawartość**: 14 postaci, bossowie, kilka typów wrogów z odrębnym AI, losowo generowane mapy, destrukcja otoczenia.
- **Dostępność**: tryby dla daltonistów, regulacja wstrząsów ekranu, skalowanie HUD i opcjonalny licznik FPS.

## Uruchomienie

Otwórz `index.html` w nowoczesnej przeglądarce lub wejdź na stronę demo. Multiplayer wymaga połączenia z internetem.

## Licencja

Licencja własnościowa, szczegóły w [LICENSE](LICENSE).
