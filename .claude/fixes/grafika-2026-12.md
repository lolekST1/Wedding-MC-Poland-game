# Poprawki po recenzji grafiki (2026-12-29, runda 1)

**Poprawione**
- Napisy traciły wygładzanie po każdym `setText` (Phaser z `pixelArt` wraca do NEAREST): opakowane `updateText`.
- Karol maszerował w miejscu, gdy koniec czasu lub okno zastały go w ruchu.
- Panna młoda i goście na moment odwracali się plecami po zmianie głębi: krok liczy się tylko ze zmiany `x`.
- Ponowna gra: złota strzałka celu znikała, a wężyk zostawał zablokowany (błędy sprzed tej zmiany).
- Obrót telefonu w trakcie gry: rozdzielczość i rozmiar płótna dopasowują się od nowa.

**Sprawdzone:** bot przeszedł trzy minigry do końca (przed tą rundą), po niej restart scen, piruet, obrót telefonu, brak błędów w konsoli.

**Nie sprawdzone:** prawdziwy telefon, przeglądarka bez WebGL.
