# Internet fijo en los municipios de Colombia
*Fixed internet in Colombian municipalities*

[Español](#español) · [English](#english)

## Español

Datos abiertos de Aptología (https://www.aptologia.com), con licencia **CC BY 4.0**. Internet fijo en los municipios de Colombia. Hay 678 estudios de origen y **cada fila trae `estudio_url`**, el enlace al estudio exacto en aptologia.com. El archivo `ESTUDIOS.csv` lista todos los estudios del repositorio con su título y periodo.

| Archivo | Contenido | Filas | Columnas |
|---|---|---|---|
| `data/municipios.csv` · `.parquet` | Internet fijo por municipio (2026 T2) | 678 | `municipio`, `departamento`, `periodo`, `accesos_fijos`, `accesos_fibra`, `pct_fibra`, `proveedores`, `velocidad_bajada_mbps`, `accesos_satelitales`, `accesos_anio_anterior`, `sitios_5g`, `estudio_url` |

Cada tabla está en CSV (UTF-8) y en Parquet.

### Columnas
- `estudio_url`: URL del estudio exacto en aptologia.com / exact study URL on aptologia.com
- `periodo`: periodo de los datos / reference period
- `pct_fibra`: % de accesos fijos de fibra óptica / % of fixed accesses on fiber

### Metodología
Los precios salen de avisos públicos de arriendo y venta (precios pedidos, no de cierre). Se publican medianas, y una cifra solo aparece con al menos 30 avisos únicos (100 para ciudades y países en los indicadores generales). Detalle: https://www.aptologia.com/datos/metodologia

### Estudios de ejemplo
- https://www.aptologia.com/estudios/internet-fijo-fibra-optica-abrego-colombia
- https://www.aptologia.com/estudios/internet-fijo-fibra-optica-acacias-colombia
- https://www.aptologia.com/estudios/internet-fijo-fibra-optica-acandi-colombia
- https://www.aptologia.com/estudios/internet-fijo-fibra-optica-acevedo-colombia
- https://www.aptologia.com/estudios/internet-fijo-fibra-optica-agua-de-dios-colombia

### Cómo citar
Fuente: Aptología, https://www.aptologia.com/estudios (CC BY 4.0). Incluye el archivo `CITATION.cff`. Cuando uses una cifra, enlaza el `estudio_url` de su fila.

## English

Open data from Aptología (https://www.aptologia.com), licensed **CC BY 4.0**. Fixed internet in Colombian municipalities. It draws on 678 source studies and **every row carries `estudio_url`**, the link to the exact study on aptologia.com. `ESTUDIOS.csv` lists every study in this repository with its title and period.

| File | Content | Rows |
|---|---|---|
| `data/municipios.csv` · `.parquet` | Fixed internet by municipality (2026 Q2) | 678 |

Each table ships as CSV (UTF-8) and Parquet.

### Methodology
Prices come from public rent and sale listings (asking prices, not closing prices). Medians are published, and a figure only appears with at least 30 unique listings (100 for cities and countries in the general indicators). Details: https://www.aptologia.com/datos/metodologia

### How to cite
Source: Aptología, https://www.aptologia.com/estudios (CC BY 4.0). See `CITATION.cff`. When you use a figure, link the `estudio_url` of its row.

Datos y estudios / Data and studies: https://www.aptologia.com/estudios
