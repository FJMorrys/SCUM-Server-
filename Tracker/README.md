# SCUM Survivor Tracker – veřejný HTML report

Tato složka obsahuje pouze veřejný HTML report a soubory potřebné k jeho zobrazení.

## Co bude report obsahovat
- aktuální statistiky hráčů,
- profily hráčů,
- historické grafy s volbou 24 hodin, 7, 30 a 90 dní,
- automatické střídání pozadí.

## Publikování
Lokální Tracker vygeneruje samostatný HTML soubor a publikační skript odešle pouze `Tracker/index.html`. GitHub Actions následně nasadí obsah této složky na GitHub Pages.

## Bezpečnost – důležité
Do veřejného repozitáře se nikdy nesmí nahrávat:
- `SCUM.db`, `SCUM.db-wal`, `SCUM.db-shm`,
- `tracker_history.sqlite3`,
- `tracker_config.json`,
- lokální Python aplikace, logy, přihlašovací údaje nebo tokeny.

Historická data se čtou z lokální databáze Trackeru a do HTML se vkládají pouze hodnoty grafů a anonymní technické klíče. Jména hráčů a statistiky jsou veřejné, proto je před zveřejněním nutný souhlas hráčů.

## GitHub Pages
Workflow je uložen v `.github/workflows/pages.yml`. V nastavení repozitáře musí být u **Settings → Pages → Build and deployment → Source** zvoleno **GitHub Actions**.
