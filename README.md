# 🚵 Mapa Bosque Abierto MTB - ARAUCO

[![Versión](https://img.shields.io/badge/versión-V38-brightgreen)]()
[![Senderos](https://img.shields.io/badge/senderos-16-blue)]()
[![Estado](https://img.shields.io/badge/estado-producción-success)]()

Mapa interactivo de senderos de Mountain Bike en predios ARAUCO a lo largo de Chile. 

**Proyecto Guardianes del Bosque** - Promoviendo el uso responsable de predios forestales para deportes outdoors

## 🎯 Características Principales

- **16 senderos MTB** georreferenciados con datos reales
- **Navegación GPS** integrada (Google Maps + Waze)
- **Descarga GPX** - Archivos listos para Strava, Garmin, Komoot
- **Mapa interactivo** con MapLibre GL JS
- **Responsive** - Funciona perfecto en móvil, tablet y desktop
- **Lazy loading** - Carga optimizada de rutas

## 📍 Senderos Incluidos

| Nombre | Tipo | Región | Distancia | Club |
|--------|------|--------|-----------|------|
| Pista Dichato Clasica | DH | Biobío | 2.42 km | SKILL BIKE |
| Villa Esperanza | DH | Los Ríos | 0.91 km | ADRENALINA DOWNHILL |
| 2do Desafío Zona 7 | XC | Maule | 59.99 km | CICLISMO ZONA 7 |
| FUNDO MANCO | DH | Biobío | 1.16 km | FUNDO MANCO |
| Dh antigua P1 2022 | DH | Biobío | 1.88 km | HIJOS DE PENCO |
| Potrerito Molino | XC | Biobío | 43.23 km | LANPU BIKE |
| LEFU XC | XC | Biobío | 48.85 km | LEFU BIKE |
| Desafío AMT 2025 | XC | La Araucanía | 18.75 km | MAULEN RIDERS |
| XCM Ruta del Oro | XC | Los Ríos | 47.76 km | MTB 3 PEDALES |
| LOS ALAMOS XC | XC | Biobío | 58.3 km | MTB LOS ALAMOS |
| DH Series | DH | Maule | 2.42 km | PRO BIKE |
| PUMONES | DH | Maule | 2.42 km | PUMONES FAST |
| XCM PUTÚ PEDALEA | XC | Maule | 56.62 km | PUTU BIKE |
| RUKARACE | DH | Ñuble | 1.0 km | RUKAFEST |
| Meloza | DH | Maule | 2.17 km | ASSEM |

**Total**: 16 rutas | ~340 km acumulados

## 📁 Estructura del Proyecto

```
bosque-abierto-mtb/
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos responsive
├── js/
│   └── app.js          # Lógica de la aplicación
├── data/
│   └── trails.js       # Base de datos de 16 senderos
├── gpx/                # 16 archivos GPX listos para Strava
│   ├── skill-bike-park-negro.gpx
│   ├── lefu-bike-xc-azul.gpx
│   └── ... (14 más)
├── kmz/                # 16 archivos KMZ originales
│   └── ...
├── README.md           # Esta documentación
└── .gitignore          # Archivos ignorados por Git
```

## 🚀 Instalación y Despliegue

### Opción 1: GitHub Pages (Recomendado)

```bash
# 1. Clonar el proyecto
git clone https://github.com/TU_USUARIO/bosque-abierto-mtb.git
cd bosque-abierto-mtb

# 2. Subir a tu repositorio
git add .
git commit -m "Proyecto Bosque Abierto MTB"
git push

# 3. Activar GitHub Pages
# Settings > Pages > Source: main branch > Save
```

Tu sitio estará en: `https://TU_USUARIO.github.io/bosque-abierto-mtb`

### Opción 2: Servidor Local

```bash
# Python 3
python -m http.server 8000

# Node.js
npx http-server

# Abrir: http://localhost:8000
```

### Opción 3: Hosting Web

Sube todos los archivos via FTP/cPanel. No requiere configuración especial.

## 🎨 Personalización

### Agregar/Modificar Senderos

Edita `data/trails.js`:

```javascript
{
  id: "ruta-017",
  name: "Nuevo Sendero",
  type: "XC",  // o "DH"
  club: "CLUB MTB",
  difficulty: "azul",  // o "negro"
  distanceKm: 10.5,
  ascent: 350,
  descent: 350,
  location: "CIUDAD",
  region: "REGIÓN",
  kmz: "kmz/archivo.kmz",
  gpx: "gpx/archivo.gpx",
  startCoords: [-72.9308, -36.5489]  // [longitud, latitud]
}
```

**Importante**: Asegúrate de incluir los archivos GPX y KMZ correspondientes.

### Cambiar Colores

En `css/styles.css`:

```css
:root {
  --color-xc: #4a90e2;      /* Azul para XC */
  --color-dh: #e74c3c;      /* Rojo para DH */
  --color-primary: #2c5f2d; /* Verde principal */
}
```

## 📱 Uso

### Para Usuarios

1. **Explorar**: Abre el mapa y verás puntos verdes en cada sendero
2. **Ver Info**: Click en cualquier punto verde o línea
3. **Navegar**: Usa "Google Maps" o "Waze" para llegar
4. **Descargar**: Click en "Descargar GPX" para usar en Strava

### Archivos GPX

Los archivos GPX incluidos están **listos para usar** en:
- ✅ Strava (web y móvil)
- ✅ Garmin Connect
- ✅ Komoot
- ✅ Wahoo ELEMNT
- ✅ Cualquier dispositivo GPS compatible

**Formato**: GPX 1.1 estándar con namespace completo y metadatos.

## 🔧 Tecnologías

- **MapLibre GL JS 4.x** - Renderizado de mapas
- **OpenStreetMap** - Tiles del mapa base
- **JSZip 3.10.1** - Lectura de archivos KMZ
- **Vanilla JavaScript** - Sin frameworks pesados
- **CSS3 Grid/Flexbox** - Layout responsive

## ✅ Navegadores Compatibles

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- iOS Safari 14+
- Android Chrome 5+

## 📊 Rendimiento

- Peso total: ~15 MB (incluye 16 GPX completos)
- Carga inicial: ~200 KB
- Lazy loading de GPX
- Optimizado para móviles

## 🐛 Solución de Problemas

### El mapa no carga
- Verificar conexión a internet (requiere tiles de OpenStreetMap)
- Abrir consola (F12) y buscar errores

### Los senderos no aparecen
- Revisar que `data/trails.js` no tenga errores de sintaxis
- Verificar consola del navegador (F12)

### GPX no se descarga
- Verificar que el archivo existe en `/gpx`
- Revisar el path en `trails.js`

### Navegación no funciona
- Google Maps/Waze se abren en navegador si las apps no están instaladas

## 📝 Changelog

### V38 (Actual)
- ✅ Navegación GPS integrada (Google Maps + Waze)
- ✅ 16 senderos georreferenciados
- ✅ Archivos GPX con namespace completo
- ✅ Lazy loading de rutas
- ✅ Responsive design mejorado

## 🤝 Contribuir

Este es un proyecto abierto. Para contribuir:

1. Fork el repositorio
2. Crea una rama (`git checkout -b feature/nueva-ruta`)
3. Commit tus cambios (`git commit -m 'Agregar nueva ruta'`)
4. Push a la rama (`git push origin feature/nueva-ruta`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto es parte de la iniciativa **Guardianes del Bosque** de ARAUCO Renovables.

## 📞 Contacto

Para consultas sobre el proyecto o para agregar nuevos senderos, contactar al equipo de Guardianes del Bosque.

---

**Desarrollado para ARAUCO - Bosque Abierto**  
Promoviendo el uso responsable de predios forestales 🌲🚵
