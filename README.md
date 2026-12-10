# Polfinans Grupa Partnerska — strona agencji ubezpieczeniowej

Serwis wizytówka i lead page agencji ubezpieczeniowej Polfinans z Wrocławia: strona główna, 6 obszarów ubezpieczeń (dom i majątek, samochód, życie, podróże, firma, gospodarstwo), poradnik „pomoc przy szkodzie” i polityka prywatności. Wersje PL i EN.

**Na żywo:** https://www.gppolfinans.pl

> *EN: Production website for a Wrocław insurance agency — 9 pages, PL/EN generated from one Python build script, static hosting on GitHub Pages with a custom domain.*

## Stack

- Statyczny HTML/CSS/JS, bez frameworka; hosting GitHub Pages + własna domena (`CNAME`)
- `build.py` generuje wszystkie strony; wersję angielską (`/en/`) z tłumaczeń w `content_en.py`
- Kroje Source Serif 4 + Source Sans 3 (OFL), hostowane lokalnie; tryb jasny i ciemny
- SEO: `sitemap.xml`, `robots.txt`, `llms.txt`, hreflang pl/en/x-default
- Formularz kontaktowy przez FormSubmit

## Budowanie

```bash
python3 build.py
```

Decyzje projektowe (tokeny, ruch, zdjęcia, lista TODO): [`DESIGN.md`](DESIGN.md).
