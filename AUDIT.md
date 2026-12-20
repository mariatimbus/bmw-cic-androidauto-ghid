# Audit (citit din cod, nemăsurat)

Proiect: josemalm32/bmw-cic-androidauto, versiunea 1.1.2. Nu am compilat și nu am rulat nimic.

## Siguranță
- Fără cod de rețea (nu există socket, curl sau eval). Nimic nu iese din mașină.
- Instalatorul verifică fiecare fișier byte cu byte și face rename atomic.
- Imaginea DSP e modificată doar în RAM. Originalul din flash rămâne neatins.
- Plugin-ul compară codul HmiMain cu semnături și nu face nimic pe versiuni necunoscute.
- Cheia `certs/AAHU.KEY` e în repo. Este cheia publică din proiectele open-source de AA.

## De reparat
1. **Audio cu întârziere:** în `cicaalive/live.inc`, `aac_take`, comentariul zice ~16 KB, dar codul taie la 98304 de octeți. Pornirea așteaptă 24000. Redu-le la ~0,3–0,4 s după ce măsori bitrate-ul.
2. **Entropie lentă:** `cic_entropy.h` face 256 de sleep-uri pentru 32 de octeți. Cere entropie o dată pe boot.
3. **Seed în RAM:** comentariul zice „pe HDD", dar `AAP_SEED` e în `/dev/shmem`.
4. **Fără teste** pentru parserul video (`aa_video.c`).
5. **Cod mort:** funcțiile PCM/DVD LPCM din `live.inc` (~100–150 de linii).

## Opțional
6. `memmove` per cadru în `read_msg` (`aa_core.c`).
7. ~4 copieri per cadru video. Gâtuirea reală e DSP-ul.
8. `lg()` deschide fișierul la fiecare linie (doar cu Logs ON).

## Stare
Reparate în patch: 1, 2, 3, 4, 5, 8. Nereparate din alegere: 6 și 7.
