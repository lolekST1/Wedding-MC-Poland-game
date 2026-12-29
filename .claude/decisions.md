# Rejestr rozstrzygnięć

data | decyzja | uzasadnienie | jak cofnąć

2026-12-29 | Gra rysuje się w 1–2× większej rozdzielczości (`Q.K`), logika zostaje w 1200×600 | ostry obraz i napisy bez ruszania współrzędnych w całym kodzie | `wantK()` ma zwracać 1
2026-12-29 | Czcionka Nunito z Google Fonts zamiast Segoe UI | Segoe UI jest tylko w Windowsie, telefony pokazywały inny krój | stała `FONT` i link do fontów w `<head>`
2026-12-29 | Dymki grup pokazują samą ikonę, a nazwa stylu rozwija się po zmianie, na początku gry i gdy Karol jest blisko | mniej zasłaniania gości przy zachowanej czytelności | `bubbleTick`: `open` zawsze `true`
2026-12-29 | Zbliżenia kamery są wyłączone przy ustawieniu systemowym „ogranicz ruch” | dostępność | stała `CALM`
2026-12-29 | Zmiany tylko w lokalnym commicie na gałęzi `grafika-2026-12` | merge do `main` publikuje grę na żywo | nie dotyczy
