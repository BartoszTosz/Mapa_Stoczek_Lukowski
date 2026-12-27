# Mapa gminy Stoczek Łukowski

Interaktywna mapa gminy Stoczek Łukowski (powiat łukowski, województwo lubelskie), przedstawiająca miejscowości, sieć drogową i kolejową, zabudowę, hydrografię, lasy, pokrycie terenu, rezerwaty i rzeźbę terenu. Panel umożliwia niezależne włączanie i wyłączanie warstw. Nazwy wsi pojawiają się przy przybliżeniu.

[Otwórz mapę](https://bartosztosz.github.io/Mapa_Stoczek_Lukowski/)

## Uruchomienie
Otwórz `index.html` dwuklikiem w przeglądarce. Nie wymaga serwera.
Potrzebny internet (biblioteka MapLibre z unpkg + kafelki DEM do cieniowania terenu).

## Dane i atrybucja
- Miejscowości, drogi, woda, lasy, pokrycie terenu, zabudowa, kolej, rezerwaty,
  granice: **© OpenStreetMap contributors (ODbL)**, pobrane przez Overpass API.
- Nazwy cieków: [Mapa Podziału Hydrograficznego Polski (MPHP10k), Wody Polskie](https://wody.isok.gov.pl/).
- Hipsometria (warstwa wysokości): **GUGiK - Numeryczny Model Terenu (NMT)**.
- Cieniowanie terenu: **Terrain Tiles on AWS** (agregat SRTM/NASADEM/GMTED).
- Mapa: **MapLibre GL JS** (v4.7.1).

Dane wektorowe są wbudowane w pliki `*_geo.js` (ładowane przez `<script src>`),
dzięki czemu mapa działa z dwukliku bez serwera.
