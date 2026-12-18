# Mapa gminy Stoczek Łukowski

Interaktywna mapa wszystkich miejscowości gminy Stoczek Łukowski (powiat łukowski,
woj. lubelskie) - drogi, zabudowa, woda, lasy, pokrycie terenu, rezerwaty, kolej,
hipsometria i cieniowanie terenu. Przełączniki warstw w panelu.

## Uruchomienie
Otwórz `index.html` dwuklikiem w przeglądarce. Nie wymaga serwera.
Potrzebny internet (biblioteka MapLibre z unpkg + kafelki DEM do cieniowania terenu).

## Dane i atrybucja
- Miejscowości, drogi, woda, lasy, pokrycie terenu, zabudowa, kolej, rezerwaty,
  granice: **© OpenStreetMap contributors (ODbL)**, pobrane przez Overpass API.
- Hipsometria (warstwa wysokości): **GUGiK - Numeryczny Model Terenu (NMT)**.
- Cieniowanie terenu: **Terrain Tiles on AWS** (agregat SRTM/NASADEM/GMTED).
- Mapa: **MapLibre GL JS** (v4.7.1).

Dane wektorowe są wbudowane w pliki `*_geo.js` (ładowane przez `<script src>`),
dzięki czemu mapa działa z dwukliku bez serwera.
