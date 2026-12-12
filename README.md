# Datos – Análisis geoespacial del precio de los carburantes en España (2020–2026)

Datos necesarios para ejecutar el notebook del proyecto final de la asignatura **Big Data Geoespacial** (UPM, Tema 3).

**Autor:** Carlos del Valle Fontán

## Descarga

Los datos están en un único ZIP dentro de la release **v1.0**:

👉 **[datos.zip](https://github.com/delva889/datos-gasolineras-bigdata-geoespacial/releases/download/v1.0/datos.zip)** (≈137 MB comprimido, ≈420 MB descomprimido)

## Uso

1. Descargar `datos.zip`.
2. Descomprimirlo en la misma carpeta que el notebook `proyecto_final_BD_CarlosDelValle.ipynb`, de forma que quede una carpeta `datos/` junto a él.
3. Ejecutar el notebook.

```
proyecto_final_BD_CarlosDelValle.ipynb
imagenes/
datos/
├── gasolineras.json
├── renta_municipios_2024.csv
├── comunidades/
├── municipios/
├── provincias/
└── provincias_poligonos/
```

## Contenido

| Fichero / carpeta | Descripción | Fuente |
|---|---|---|
| `gasolineras.json` | Precios de carburantes de todas las gasolineras de España, día 1 de cada mes (enero 2020 – noviembre 2026), unificados en un solo fichero | Ministerio para la Transición Ecológica y el Reto Demográfico (API REST de precios de carburantes) |
| `renta_municipios_2024.csv` | Renta neta media por persona de cada municipio (2024) | INE – Atlas de Distribución de Renta de los Hogares |
| `provincias/` | Líneas límite provinciales (península y Baleares, ETRS89) | CNIG – Centro de Descargas |
| `municipios/` | Recintos municipales (península y Baleares, ETRS89) | CNIG – Centro de Descargas |
| `comunidades/` | Recintos autonómicos (península y Baleares, ETRS89) | CNIG – Centro de Descargas |
| `provincias_poligonos/` | Polígonos provinciales en ETRS89 / UTM 30N | Material de la asignatura |

Los 83 ficheros JSON mensuales originales descargados de la API (≈0,9 GB) no se incluyen; `gasolineras.json` es el resultado de unirlos.
