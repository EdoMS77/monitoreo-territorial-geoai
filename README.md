# 🗺️ Monitoreo Territorial GeoAI

**Visualizador interactivo de Humedales Urbanos y Generadores de Residuos (SINADER) de Chile**

[![GitHub Pages](https://img.shields.io/badge/demo-online-34d399?style=flat-square&logo=githubpages&logoColor=white)](https://EdoMS77.github.io/monitoreo-territorial-geoai/)
[![Licencia](https://img.shields.io/badge/license-MIT-64748b?style=flat-square)](https://opensource.org/licenses/MIT)
[![MapLibre](https://img.shields.io/badge/map-MapLibre%20GL-06b6d4?style=flat-square)](https://maplibre.org/)
[![Chart.js](https://img.shields.io/badge/charts-Chart.js-ff2d95?style=flat-square)](https://www.chartjs.org/)

---

## ✨ Funcionalidades

- **🗺️ Mapa interactivo** con MapLibre GL sobre base CartoDB Dark Matter
- **🌿 Humedales Urbanos** — 107 polígonos con filtros acumulativos (región, comuna, área, proceso)
- **🏭 SINADER** — 9.103 establecimientos generadores de residuos peligrosos, categorizados por rubro
- **🔍 Filtros AND** acumulativos con highlight cálido y dimming de base
- **📐 Buffer geoespacial** con Turf.js — distancia configurable en metros, dissolve de superpuestos
- **📥 Descarga de resultados** en GeoJSON y Shapefile (.shp.zip)
- **📊 Gráficos dinámicos** con Chart.js — distribuciones por región, categoría, toneladas y tratamiento
- **💡 Tooltips hover** con glassmorfismo y popups al click con detalle completo
- **🎨 Estética cyberpunk/neon** — interfaz oscura con acentos de neón

## 🛠️ Stack Tecnológico

| Tecnología | Propósito |
|------------|-----------|
| [MapLibre GL](https://maplibre.org/) | Renderizado de mapas vectoriales |
| [Turf.js](https://turfjs.org/) | Operaciones geoespaciales (buffer, dissolve, intersect) |
| [Chart.js](https://www.chartjs.org/) | Visualización de gráficos |
| [Tailwind CSS](https://tailwindcss.com/) | Estilos utilitarios |
| [shp-write](https://github.com/topojson/shp-write) + [JSZip](https://stuk.github.io/jszip/) | Exportación a Shapefile |

## 📊 Datos

- **Humedales Urbanos** — Ministerio del Medio Ambiente, Chile. Polígonos de humedales declarados urbanos.
- **SINADER** — Sistema Nacional de Declaración de Residuos. Establecimientos que declaran generación de residuos peligrosos (2024).

## 🚀 Uso

1. Abre [la página](https://EdoMS77.github.io/monitoreo-territorial-geoai/)
2. Usa los filtros del panel lateral para segmentar humedales por región, comuna, área o proceso
3. Explora los 9.103 puntos SINADER — el color indica la categoría del rubro
4. Haz clic en cualquier punto para ver detalles del establecimiento
5. Activa la herramienta Buffer para generar áreas de influencia alrededor de los humedales filtrados
6. Descarga los resultados en GeoJSON o Shapefile
7. Abre la sección de Gráficos (botón 📊 en el mapa) para visualizar distribuciones

## 📁 Estructura

```
├── index.html                      # Aplicación completa (SPA)
├── Humedales Urbanos.geojson       # Polígonos de humedales
├── sinader.geojson                 # Puntos de establecimientos SINADER
├── .gitignore
└── README.md
```

## 👤 Autor

**Eduardo Morales Santana** — [GitHub](https://github.com/EdoMS77)

## 📄 Licencia

MIT
