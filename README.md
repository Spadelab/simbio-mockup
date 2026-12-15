# Maqueta · Módulo de Restauración Ecológica (SIMBIO)

Maqueta navegable de la ficha de registro propuesta en el Producto 2 de la consultoría
"Diseño conceptual del módulo de restauración para SIMBIO" (FAO · MMA).

- **Sitio publicado:** https://simbio-mockup.netlify.app (se redespliega con cada push a `main`)
- **Archivo único:** `index.html` (HTML/CSS/JS; Leaflet desde CDN). Logo en `img/`.
- Vistas (por `#hash`): `#inicio` (portada), `#ficha` (registro), `#resumen` (dashboard con datos ficticios, arreglo `INI`) y `#glosario`.
- Flujo de la ficha: 0 Instrucciones → 1 Iniciativa → 2 Unidad de Restauración (UR) → 3 Caracterización (4 dimensiones) → 4 Monitoreo y seguimiento → 5 Revisar y enviar.
- UR: arreglo `URS` (geometría, nombre); `cur` es la seleccionada. Al importar, cada entidad con polígono crea una UR; puntos y líneas se rechazan.
- Reglas del informe v5 ya activas: línea base obligatoria por UR para enviar, seguimiento no anterior al inicio ni a la línea base, solape entre UR propias como advertencia.
- Los campos de Nivel 2 llevan la clase `n2` y solo se muestran si en el paso 0 se elige "Nivel 1 + Nivel 2".
