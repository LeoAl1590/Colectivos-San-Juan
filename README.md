<div align="center">
  <h1>🚌 Colectivos San Juan</h1>

  <p>Plataforma web progresiva (PWA) y app Android independiente para usuarios del transporte público (RedTulum) en la provincia de San Juan, Argentina. Permite consultar arribos en tiempo real, ubicar colectivos en vivo, revisar métricas de puntualidad y explorar recorridos desde el celular o la computadora.</p>

  <p>
    <a href="https://colectivossj.com.ar"><img src="https://img.shields.io/badge/Estado-En_Producci%C3%B3n-success?style=for-the-badge" alt="Estado: En Producción" /></a>
    <a href="https://colectivossj.com.ar"><img src="https://img.shields.io/badge/Plataforma-Web%20%2F%20PWA-blue?style=for-the-badge" alt="Plataforma: Web / PWA" /></a>
    <a href="https://play.google.com/store/apps/details?id=com.colectivossanjuan.mobile"><img src="https://img.shields.io/badge/Android-Google%20Play-b4194f?style=for-the-badge&logo=google-play&logoColor=white" alt="Android: Google Play" /></a>
  </p>

  <p>
    <strong>🌐 Plataforma Web:</strong> <a href="https://colectivossj.com.ar">colectivossj.com.ar</a> &nbsp;•&nbsp;
    <strong>📱 App Android:</strong> <a href="https://colectivossj.com.ar/app/">colectivossj.com.ar/app</a> &nbsp;•&nbsp;
    <strong>🗺️ Directorio de Líneas:</strong> <a href="https://colectivossj.com.ar/lineas/">/lineas</a> &nbsp;•&nbsp;
    <strong>💳 Tarifas y SUBE:</strong> <a href="https://colectivossj.com.ar/guias/sube-tarifas/">/guias/sube-tarifas</a>
  </p>
</div>

---

## 💻 Visualización de la Plataforma

| Vista Principal del Mapa en Vivo | Consulta de Parada y Arribos | Detalle de Línea y Puntualidad |
| :---: | :---: | :---: |
| <img src="assets/captura1.png" width="400" alt="Vista Principal del Mapa en Vivo" /> | <img src="assets/captura2.png" width="400" alt="Consulta de Parada y Arribos en Tiempo Real" /> | <img src="assets/captura3.png" width="400" alt="Detalle de Línea, Recorrido y Puntualidad" /> |

| Directorio Oficial de Líneas | App Android Nativa |
| :---: | :---: |
| <img src="assets/captura4.png" width="420" alt="Directorio Oficial de 137 Líneas de RedTulum" /> | <img src="assets/captura5.png" width="420" alt="App Android de Colectivos San Juan" /> |

---

## ✨ Resumen de Funcionalidades para el Pasajero

*   **Ubicación Exacta en Vivo y Vista 3D:** Motor de tracking (`SmoothVehicleLayer`) sobre mapa vectorial acelerado por hardware, con modo 3D opcional que incluye edificios (OSM) y unidades en ruta (`Three.js`).
*   **Tiempos de Llegada Claros (ETA):** Cálculo por parada con respaldo en cascada de tres niveles (GPS en tiempo real, horario programado y estimación cinemática).
*   **Fiabilidad y Puntualidad por Línea:** Métricas de puntualidad global y desglose por franja horaria (Mañana, Tarde y Noche), demora promedio e itinerario interactivo de paradas.
*   **Directorio de 137 Líneas, Cobertura Departamental y Guía SUBE:** Catálogo completo organizado por áreas del Gran San Juan y los 19 departamentos de San Juan con frecuencias habituales, más guía actualizada de tarifas, medios de pago y trasbordos.
*   **Alertas Comunitarias, Favoritos y Viajes Compartidos:** Reportes de desvíos o inconvenientes confirmados por la comunidad, favoritos sincronizados con cuenta de Google, paleta de comandos rápida (`Ctrl+K` / `/`) y enlaces para compartir viajes en vivo.
*   **Diseño Editorial, Adaptabilidad Visual, PWA y App Android:** Interfaz editorial renovada con soporte nativo para Modo Claro, Oscuro y AMOLED e instalación como PWA, complementada con la [aplicación nativa para Android](https://colectivossj.com.ar/app/) con planificador puerta a puerta y alarmas de bajada.

---

## 🛠️ Stack Tecnológico y Arquitectura

La plataforma web está diseñada como una SPA/PWA enfocada en el procesamiento geoespacial en el cliente y la recepción de telemetría de alta frecuencia.

### 1. Tecnologías Base
*   **Core / UI:** React 19 + Vite 7 + Tailwind CSS + Framer Motion + `vite-plugin-pwa`.
*   **Motor Gráfico (Mapas y 3D):** MapLibre GL (`maplibre-gl`) y Three.js (`three`), usando renderizado vectorial acelerado por hardware para una navegación fluida independientemente de la carga de marcadores.
*   **Cálculos Geoespaciales:** `@mapbox/polyline` y utilidades propias para decodificar trazados, agrupar líneas y calcular distancias en el cliente.
*   **Tiempo Real y Datos:** WebSockets (`ws`) y Firebase (Authentication y Firestore para favoritos y alertas comunitarias).
*   **Infraestructura:** Alojado en Cloudflare Pages + Cloudflare Pages Functions (`/functions`), conectado al backend propio en `api.colectivossj.com.ar`.

### 2. Flujo de Datos en Tiempo Real (Telemetría)
La actualización de los vehículos se realiza a través de conexiones persistentes:
1.  Se establece una conexión **WebSocket (`wss`)** directa al seleccionar una parada o una línea.
2.  Las tramas entrantes son capturadas por el custom hook `useVehicleTracking`.
3.  Para evitar que los re-renderizados de React congelen la interfaz ante la llegada masiva de paquetes, los datos se almacenan en referencias mutables (`useRef`).

### 3. Motor de Animación (`SmoothVehicleLayer`)
Dado que los GPS vehiculares emiten paquetes con varios segundos de diferencia, la plataforma implementa una capa personalizada sobre MapLibre:
*   **Desacoplamiento:** El movimiento de los marcadores no depende de los re-renders de los paneles de UI.
*   **Interpolación:** Cuando se recibe una nueva coordenada, el motor calcula la distancia desde el punto anterior y anima la transición de forma fluida hasta el siguiente paquete.
*   **Cálculo de Bearing (Rotación):** Los íconos de los colectivos rotan automáticamente siguiendo la trayectoria de la ruta.

### 4. Sistema de Alertas (`useCommunityAlerts`)
Las alertas de servicio combinan fuentes oficiales con eventos generados y confirmados por los usuarios, sincronizados con el backend y Firestore para reflejar novedades activas en tiempo real.

---

## ✉️ Soporte y Comunidad

*   **Web:** [colectivossj.com.ar](https://colectivossj.com.ar)
*   **X (Twitter):** [@colectivos_sj](https://x.com/colectivos_sj)
*   **Contacto:** [contacto@colectivossj.com.ar](mailto:contacto@colectivossj.com.ar)
*   **Reportes y sugerencias:** Usá la pestaña de **Issues** en este repositorio o escribinos desde la sección "Acerca de" en la plataforma.

> **Aviso:** Colectivos San Juan es un proyecto independiente y no representa a ninguna entidad gubernamental ni es la aplicación oficial del Gobierno de San Juan o RedTulum.
