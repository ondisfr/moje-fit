# Můj talíř

Osobní sledování jídla, kalorií a makroživin. Jedna stránka bez serveru: všechna data jsou jen v tvém telefonu (v prohlížeči), nic se neposílá na žádný server kromě dotazů na AI.

## Spuštění na GitHub Pages

1. V repozitáři otevři **Settings → Pages**.
2. U **Build and deployment** vyber **Deploy from a branch**, větev `main`, složku `/ (root)`.
3. Za minutu bude aplikace na `https://<tvoje-jméno>.github.io/<název-repozitáře>/`.

## Ikona na ploše (iPhone)

1. Otevři odkaz v **Safari**.
2. Klepni na **Sdílet → Přidat na plochu**.
3. Spouštěj aplikaci z ikony. Funguje i bez připojení (kromě AI).

Pozor: aplikace z plochy má na iPhonu **vlastní úložiště**, oddělené od Safari. Data zadaná v Safari se do ní nepřenesou, proto ji rovnou přidej na plochu a začni v ní.

## AI (Gemini)

AI poradce, odhad z fotky, návrh dne a týdenní report běží přes Gemini.

1. Na <https://aistudio.google.com/apikey> vytvoř bezplatný klíč.
2. V aplikaci otevři **Nastavení (ozubené kolečko) → AI poradce** a klíč vlož.
3. Klepni na **Vyzkoušet**.

Klíč se uloží jen v tomto zařízení. Nedávej ho do kódu ani do repozitáře.

Bezplatné Gemini může Google odeslané texty a fotky používat k vylepšování svých produktů a lidé je mohou číst. Posíláš tak svou váhu, věk a co jíš.

## Data

Ukládají se do `localStorage` prohlížeče. Smazání dat webu nebo odinstalace aplikace z plochy je smaže. Aplikace žádá prohlížeč o trvalé úložiště, ale neručí za něj.

## Přenos dat z jiné verze

V původní aplikaci otevři **Nastavení → Zálohovat nebo přenést data → Zkopírovat**. V této aplikaci (při prvním spuštění **Mám zálohu z jiné verze**, jinak **Nastavení → Zálohovat nebo přenést data**) text vlož do pole **Načíst zálohu**.

## Aktualizace

Nahraj nové soubory do repozitáře. Aplikace při otevření online načte novou verzi. Pokud ne, zavři ji úplně a otevři znovu.
