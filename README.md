# Noční bezpečnostní audit a ranní semafor

Návod pro Ubuntu VPS: v noci sesbíráš základní informace o stavu serveru, ráno dostaneš krátký český souhrn na Telegram. Podrobný report zůstává na serveru.

**Audit je pouze čtecí.** Neinstaluje aktualizace, nemění nastavení ani nerestartuje služby. Případné opravy se schvalují zvlášť. Zelená znamená, že se v provedených kontrolách nenašel problém vyžadující pozornost, ne že je server zaručeně bezpečný.

## Jak to funguje

| Čas v pásmu `Europe/Prague` | Co se děje |
| --- | --- |
| 03:00 | Noční audit uloží lokální report. |
| 07:30 | Pojistka bez AI upozorní, pokud chybí platný report. |
| 07:45 | Semafor pošle krátké shrnutí do soukromého Telegram chatu. |

## Jak začít

1. Otevři [návod na noční audit a ranní semafor](nocni-bezpecnostni-audit-a-ranni-semafor.md). Obsahuje rozvrh, prompt pro agenta, přehled kontrol a postup pro sestavení potřebných skriptů.
2. Předej návod agentovi, například Hermes, a nech si nejdřív ukázat plán a náhled lokálního reportu. Ověř časy a cíl doručení, než zapneš pravidelné úlohy.
3. Pro první zkoušku použij oddělený testovací server a běžný účet. Tokeny, soukromé reporty ani výpisy ze serveru do veřejného repozitáře neukládej.

V repozitáři je **návod, ne hotová služba ani instalační skript**.
