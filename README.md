# Buspedia Ecuador — Archivo Fotográfico (`buspedia-ecuador-media`)

Repositorio público de fotografías del transporte público del Ecuador para **[Buspedia Ecuador](https://buspedia-ecuador.blocklife-billy.workers.dev)** (código principal en [`blocklife-billy/buspedia-ecuador`](https://github.com/blocklife-billy/buspedia-ecuador)).

Las imágenes de este repositorio se sirven de forma gratuita y global a través de **jsDelivr CDN**.

## Estructura de carpetas

```text
quito/
├── epmtpq/           # Trolebús y Ecovía (Yutong ZK6180BEVG, Volvo B340M, Mercedes-Benz/Hispano, etc.)
├── central-norte/    # Corredor Central Norte (Metrobús-Q)
├── sur-occidental/   # Corredor Sur Occidental
├── urbano/           # Rutas urbanas convencionales (ej. Calderón, Carapungo)
└── estaciones/       # Terminales, estaciones de transferencia y paradas
```

> A medida que el proyecto crezca a otras ciudades (Guayaquil, Cuenca, Ambato, etc.), se añadirán carpetas al mismo nivel (`guayaquil/`, `cuenca/`, ...).

## Convención de nombres y formato

- **Formato recomendado:** `.webp` o `.jpg` (ancho máximo sugerido: `1600px`, peso ideal `< 400 KB`).
- **Sin espacios ni tildes** en los nombres de archivo (usar guiones bajos `_` o medios `-`).
- **Patrón sugerido para buses:** `<UNIDAD>_<YYYY-MM-DD>_<N>.webp`  
  Ejemplos:
  - `quito/epmtpq/V01_2026-12-28_1.webp`
  - `quito/epmtpq/ET01_2026-12-28_1.jpg`
  - `quito/epmtpq/01_museo_2026-12-28.webp`
- **Patrón sugerido para estaciones:** `<slug-parada>_<YYYY-MM-DD>.webp`  
  Ejemplo: `quito/estaciones/terminal-el-labrador_2026-12-28.webp`

## Formato de URL en jsDelivr CDN

Cualquier archivo subido a `main` queda disponible automáticamente en:

```text
https://cdn.jsdelivr.net/gh/blocklife-billy/buspedia-ecuador-media@main/<ruta-del-archivo>
```

Ejemplo:

```text
https://cdn.jsdelivr.net/gh/blocklife-billy/buspedia-ecuador-media@main/quito/epmtpq/V01_2026-12-28_1.webp
```

> **Nota de caché:** Para evitar problemas de caché al reemplazar una foto existente, prefiere subir un archivo nuevo (por ejemplo `_2.webp`) o usar un tag/commit específico en lugar de sobrescribir el mismo nombre.
