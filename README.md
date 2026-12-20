# Android Auto pe BMW CIC – ghid simplu

Ghid în limba română pentru proiectul
[bmw-cic-androidauto](https://github.com/josemalm32/bmw-cic-androidauto)
(autor: josemalm32). Acest repo **nu conține codul proiectului**, doar instrucțiuni
și un audit. Codul și licența (PolyForm Noncommercial, doar uz necomercial) sunt la autor.

## Ce face
Pune Android Auto **pe cablu USB** pe ecranul unui BMW cu **CIC HIGH** (Seria 3 E9x, Seria 5 E60 etc.).
Imaginea, sunetul și iDrive-ul merg. **Microfonul / Google Assistant nu merg.**

## Merge și wireless?
**Nu.** CIC-ul nu are WiFi, iar Bluetooth-ul lui e doar pentru apeluri.
Singura variantă este un **adaptor wireless USB** (AAWireless, Carlinkit etc.) băgat în portul USB.
Pentru mașină el arată ca un telefon pe cablu. **Nu e testat cu acest plugin.**

## Ce trebuie să ai
- BMW cu **CIC HIGH** și software **C1A sau C16A**. Nu merge pe NBT, EVO sau CIC MID.
- Stick USB **FAT32**.
- Un telefon Android cu Android Auto.
- Certificatul Android Auto al head-unit-ului, ca `AAHU.CRT` și `AAHU.KEY` (vezi „Atenție").
- Pentru compilare: un PC Windows cu **QNX Momentics 6.3.x** (licență proprie) și Python 3.8+.

## Instalare (varianta simplă: fișiere gata făcute)
1. Descarcă `AAPlugin-<versiune>-usb.zip` de la
   [Releases](https://github.com/josemalm32/bmw-cic-androidauto/releases), dacă există.
2. Dezarhivează și copiază **conținutul** folderului `usb/` în **rădăcina** stick-ului:
   fișierul `copie_scr.sh` și folderul `AAP/`.
3. Pune în rădăcina stick-ului și `AAHU.CRT` și `AAHU.KEY`.
4. Pornește mașina. Bagă stick-ul și **repornește CIC-ul**. Fișierul rulează doar la pornire.
5. Așteaptă. Pe ecran apare progresul. Dacă a instalat ceva, CIC-ul **se repornește singur**.
6. Scoate stick-ul. Raportul e în `AAINSTALL.TXT` pe stick.

## Instalare (varianta compilată de tine)
```bash
git clone --recursive https://github.com/josemalm32/bmw-cic-androidauto.git
cd bmw-cic-androidauto
python tools/build.py
```
Rezultatul e în `out/usb/`. Continuă de la pasul 2 de mai sus.

## Folosire
1. În meniu: **Multimedia → Android Auto**.
2. Apasă **Conectează Android Auto** și bagă telefonul în USB.
3. După câteva secunde apare Android Auto. Controlezi din iDrive (rotire, apăsare, direcții).
4. **MENU** sau **Înapoi** te duc în meniul mașinii fără să închidă AA.
5. **Logs ON/OFF** pornește jurnalul. Implicit nu se scrie nimic.

## Dezinstalare
Șterge `Plugins/AAP` din flash (cu remontare read-write) și `/mnt/hbdebug/aap`.
Repo-ul autorului are și un uninstaller USB (`tools/build_uninstaller.py`).

## Atenție
- **Pierzi garanția** și riscul e al tău. Instalatorul scrie în flash-ul mașinii. Verifică versiunea
  de software înainte. Dacă nu e cunoscută, plugin-ul nu face nimic.
- Certificatul `AAHU` din repo-ul autorului e cel public din proiectele open-source de Android Auto.
  Folosirea lui poate încălca termenii Google. Decizia e a ta.
- Probleme cunoscute: întârziere ~0,5 s, uneori sacadări când DSP-ul e la 100%.

## Audit
Vezi [AUDIT.md](AUDIT.md): securitate, performanță și ce se poate optimiza.

## Reparații (patch)
`reparatii.patch` se aplică peste codul autorului: `git apply reparatii.patch`.
- Audio: limita de lag redusă de la 96 KB la 32 KB (`live.inc`).
- Seed-ul de aleatoriu merge pe HDD, nu în RAM (`aap_paths.h`).
- Entropie: 64 de iterații în loc de 256, deci conectare mai rapidă (`cic_entropy.h`).
- Cod mort PCM/DVD LPCM șters din `live.inc` (~110 de linii).
- Jurnalul rămâne deschis între linii, nu se mai deschide la fiecare (`cicaa.c`).
- Test nou pentru parserul video (`tests/test_video.c`), rulat pe PC: trece.

**Netestat în mașină și necompilat pentru QNX/SH4.** Doar testul video a rulat, pe PC.
Nu am schimbat `read_msg` și copierile video: câștigul e mic, iar gâtuirea reală e DSP-ul.
