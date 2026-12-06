# Site Irish Pub Târgu Jiu

Site static găzduit pe GitHub Pages, la adresa irish-pub.ro.

## Cum adaugi un eveniment în calendar

1. Pe GitHub, deschide fișierul `events.json` și apasă pe creionul (Edit).
2. Copiază un bloc `{ ... }` existent și schimbă valorile. Pune o virgulă între blocuri.
   - `data`: data în formatul `AAAA-LL-ZZ`, de exemplu `2027-03-17`
   - `ora`: ora, de exemplu `21:00`, sau lasă `""`
   - `titlu`, `descriere`: textul în română
   - `titlu_en`, `descriere_en`: textul în engleză (opțional)
3. Apasă „Commit changes”. În 1–2 minute evenimentul apare pe site, în română și în engleză.

Evenimentele trecute dispar singure de pe site.

## Versiunea în engleză

`en.html` se generează din `index.html` cu `python3 tools/build_en.py`. După orice modificare în `index.html`, rulează scriptul din nou.
