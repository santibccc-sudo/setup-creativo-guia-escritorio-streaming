# Guía de referencia técnica: Streaming (OBS), Ergonomía de Escritorio y Conectividad USB-C / DisplayPort

Colección abierta de tablas rápidas, umbrales técnicos y listas de comprobación en español para montar y ajustar un escritorio de teletrabajo o streaming sin conjeturas.

Mantenido por **[Setup Creativo](https://setupcreativo.com/)** · Índice completo de calculadoras y conjuntos de datos abiertos en **[datos-y-herramientas-setup.html](https://setupcreativo.com/datos-y-herramientas-setup.html)**.

---

## 1. Bitrate recomendado para streaming en OBS (H.264)

Al emitir en directo conviene no consumir el 100 % del ancho de banda de subida para evitar fotogramas perdidos durante picos de red o partidas online. La tabla reserva un **20 % de margen** más el flujo de audio:

| Resolución | FPS | Bitrate vídeo H.264 | Subida mínima recomendada (con 20 % margen + audio) |
| :--- | :-: | :---: | :---: |
| **720p** | 30 | 4 Mbps | 5,2 Mbps |
| **720p** | 60 | 6 Mbps | 7,7 Mbps |
| **1080p** | 30 | 10 Mbps | 12,7 Mbps |
| **1080p** | 60 | 12 Mbps | 15,2 Mbps |
| **1440p** | 30 | 15 Mbps | 19,0 Mbps |
| **1440p** | 60 | 24 Mbps | 30,2 Mbps |
| **4K** | 30 | 30 Mbps | 37,7 Mbps |
| **4K** | 60 | 35 Mbps | 44,0 Mbps |

- 👉 **Calculadora interactiva gratuita (OBS / Twitch / YouTube):** [calculadora-bitrate-streaming.html](https://setupcreativo.com/calculadora-bitrate-streaming.html)
- ℹ️ Nota sobre **Twitch**: aunque tu subida permita 12 Mbps en 1080p60, recuerda comprobar el límite vigente de ingestión de Twitch (~6.000 kbps base según cuenta/región) antes de subir el bitrate; en **YouTube Live** sí admite márgenes más altos.

---

## 2. Ergonomía de escritorio por estatura (sentado y de pie)

Valores orientativos basados en referencias ergonómicas (INSST / OSHA) buscando un ángulo cercano a 90° en rodillas y codos, hombros relajados y borde superior de la pantalla alineado con la línea horizontal de los ojos:

| Estatura | Silla (altura asiento) | Escritorio sentado | Escritorio de pie | Altura de ojos (borde superior monitor) |
| :-: | :-: | :-: | :-: | :--- |
| **160 cm** | 41 cm | 66 cm | 100 cm | 110 cm sentado / 148 cm de pie |
| **170 cm** | 44 cm | 71 cm | 106 cm | 116 cm sentado / 157 cm de pie |
| **180 cm** | 46 cm | 75 cm | 113 cm | 123 cm sentado / 167 cm de pie |
| **190 cm** | 49 cm | 79 cm | 119 cm | 130 cm sentado / 176 cm de pie |

- 👉 **Calculadora exacta por estatura en cm:** [calculadora-altura-escritorio-ergonomico.html](https://setupcreativo.com/calculadora-altura-escritorio-ergonomico.html)
- 👉 **Calculadora de distancia al monitor (24", 27", 32" y 34" ultrawide):** [distancia-monitor-calculadora.html](https://setupcreativo.com/distancia-monitor-calculadora.html)

---

## 3. Diagnóstico rápido: USB-C carga pero no da vídeo + DisplayPort vs HDMI 144 Hz

### Checklist cuando USB-C carga pero el monitor no recibe señal
1. **Puerto del portátil:** confirma en la ficha técnica o junto al conector que admite **DisplayPort Alt Mode** (icono `D`) o **Thunderbolt / USB4** (icono de rayo). Muchos USB-C económicos solo llevan datos + carga.
2. **Cable compatible con vídeo:** un cable USB-C de carga rápida (USB 2.0, incluso de 100 W) no transmite señal de pantalla. Usa cable certificado USB 3.1/3.2 Gen 2, USB4 o Thunderbolt.
3. **Aísla el hub o dock:** prueba conexión directa al monitor; algunos hubs baratos dividen carriles y pierden 4K60 o no pasan señal si el portátil exige otra negociación.
4. **Alternativa si tu puerto no tiene vídeo:** **DisplayLink** (adaptador/dock con chip gráfico USB y driver dedicado) funciona incluso sin DisplayPort Alt Mode, aunque no es recomendable para gaming competitivo por latencia/compresión.

- 👉 **Guía completa de diagnóstico (Windows y Mac):** [usb-c-no-da-imagen-monitor.html](https://setupcreativo.com/usb-c-no-da-imagen-monitor.html)
- 👉 **Comparativa DisplayPort 1.4 vs HDMI 2.0 / 2.1 para 144 Hz y 240 Hz:** [displayport-vs-hdmi-144hz.html](https://setupcreativo.com/displayport-vs-hdmi-144hz.html)
- 👉 **Calculadora de cargadores GaN multipuerto y cable E-Marker:** [calculadora-cargador-gan.html](https://setupcreativo.com/calculadora-cargador-gan.html)

---

## 4. Datasets y recursos abiertos relacionados

Si estás preparando comparativas, proyectos o utilidades sobre periféricos y escritorios, puedes consultar también los conjuntos de datos abiertos (brazos de micrófono, barras de luz para monitor y cargadores GaN) en:
- [https://setupcreativo.com/datos-y-herramientas-setup.html](https://setupcreativo.com/datos-y-herramientas-setup.html)

## Licencia
Contenido y tablas de referencia disponibles bajo licencia abierta para consulta y cita con atribución a `setupcreativo.com`.
