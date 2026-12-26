# Slagalice

Slagalice za mobitel, do 10 000 puzli: https://tocki96.github.io/slagalice/

- Slike po motivima, uzorci ili vlastita slika s uređaja, s izborom omjera (3:4, 16:9…), rezolucije i broja puzli
- Od 250 puzli slaže se odjednom ili po dijelovima: rub, pa polja slike. Svaki dio ima svoj plato s puzlama.
- **Donesi** stavi u ladicu puzle za sredinu ekrana, **Skupi** zbije nespojene na jednu hrpu, **Po boji** ih poreda; drugi pritisak ih vraća na izvorna mjesta
- Radi bez interneta (osim preuzimanja nove slike). Sprema se jedna započeta slagalica, samo na uređaju.

## Izrada
- `logika.js`: pravila, bez crtanja; `slike.js`: oblik puzli i uzorci (WebGL 2); `igra.js`: crtanje, dodir, izbornik; `galerija.js`: popis slika iz `slike/`
- Provjera: `node test.js`. Kod svake izmjene povećaj broj verzije u `sw.js` i `index.html`.
- Vlastita slika se smanji na odabranu rezoluciju (najviše 8192 točke) i malo obreže da puzle budu kvadratne.

Autori i licence slika: `slike/IZVORI.txt`.
