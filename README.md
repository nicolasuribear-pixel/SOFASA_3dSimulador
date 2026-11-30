# SOFASA 3D Simulador

Visor 3D (gemelo digital) de la planta Renault-Sofasa en Envigado, Antioquia, y su entorno.
Proyecto de Renault Lab con la Universidad EAFIT (Dirección de Innovación y Transferencia Tecnológica).

## Cómo abrirlo

El visor carga sus datos con `fetch`, así que debe servirse por HTTP (no funciona abriendo `index.html` con doble clic):

```bash
python3 -m http.server 8000
# luego abrir http://localhost:8000
```

También funciona publicado en GitHub Pages o en cualquier hosting estático.

## Archivos

| Archivo | Contenido |
|---|---|
| `index.html` | Visor (three.js): vistas, línea de tiempo solar, selección |
| `model.txt` | Modelo 3D empaquetado (gzip + base64): terreno, vías, agua, zonas verdes, edificios del entorno, planta reconstruida, árboles y vehículos |
| `ground.png` | Textura del suelo (vías, andenes, demarcación de parqueaderos, canchas) |
| `marks.txt` | Marcas viales |
| `three.min.js`, `OrbitControls.js`, `pako_inflate.min.js` | Librerías |
| `figtree.woff2` | Tipografía |
| `logo_*.png` | Logos de Renault, Renault Lab y EAFIT |

## Fuentes y alcance

- Entorno: exportación de topoexport.com (EPSG:32618 · UTM 18N). Edificios, vías, río y zonas verdes de Overture Maps (ODbL); árboles de Overture + Meta/WRI Canopy Height (CC BY 4.0); terreno EDTM 30 m de OpenGeoHub (CC BY 4.0).
- Planta: reconstruida a mano sobre imagen satelital (naves en diente de sierra, cubiertas a dos aguas, parqueaderos y vehículos medidos sobre la imagen). Precisión de posición ≈ 2–4 m; alturas estimadas a partir de fotos aéreas, no medidas.
