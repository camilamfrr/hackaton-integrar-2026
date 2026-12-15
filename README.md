<div align="center">

<img src="docs/banner.png" alt="CHUNKERO — The Fae Delivery Quest" width="100%">

# 🧚 CHUNKERO — The Fae Delivery Quest

**Un hada quiere panchos con papas. Ningún delivery llega a su dimensión. Hasta hoy.**

[![Jugar ahora](https://img.shields.io/badge/▶_JUGAR_AHORA-e4002b?style=for-the-badge)](https://hackaton-integrar-2026.vercel.app/)

![Phaser](https://img.shields.io/badge/Phaser-3.80.1-8a2be2)
![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-f7df1e)
![Offline](https://img.shields.io/badge/100%25-offline-2ea44f)

<img src="docs/gameplay.png" alt="Gameplay de CHUNKERO — Claro inicial y Portal Sellado" width="600">

</div>

---

## 🌭 La misión

| 1. Aceptá | 2. Equipate | 3. Cruzá | 4. Entregá |
|:---:|:---:|:---:|:---:|
| El pedido de **Lumina del Claro** | Encontrá tus **alitas de cotillón** | Decí `CHUNKERO` y entrá al portal | Los panchos, uno por uno |

> [!TIP]
> Hay una Coca-Cola escondida. Y cruzar el portal sin alitas tiene consecuencias 🌿

## 🎮 Controles

| Tecla | Acción |
|:---:|---|
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> / flechas | Moverte (movimiento diagonal normalizado) |
| <kbd>E</kbd> | Recoger objetos cercanos y poner o sacar las alitas |
| <kbd>Espacio</kbd> | Interactuar con **Lumina del Claro** en el Reino Fae |

## 🚀 Jugar en local

```bash
python3 -m http.server 4173
```

Abrí `http://localhost:4173`. No necesita `npm install` ni conexión a internet.

<details>
<summary><b>🗺️ Guía paso a paso (contiene spoilers)</b></summary>

1. Presioná **ACEPTAR PEDIDO** y observá la cantidad solicitada en el HUD.
2. *(Opcional)* Acercate a la lata roja abajo a la derecha y presioná <kbd>E</kbd> para activar el turbo **Coca-Cola (45 s)**.
3. *(Opcional)* Caminá hacia el portal sin alitas para ver la **transformación en helecho** y presioná **VOLVER A INTENTARLO**.
4. Buscá las alitas arriba a la izquierda: <kbd>E</kbd> para recogerlas y nuevamente <kbd>E</kbd> para equiparlas.
5. Escribí **`CHUNKERO`** (no distingue mayúsculas ni espacios), presioná **ACTIVAR PORTAL** y caminá hacia el portal.
6. En el Reino Fae, seguí el sendero hacia **Lumina del Claro** (este), presioná <kbd>Espacio</kbd> y entregá todos los panchos.
7. Verificá el **Comprobante Oficial** y presioná **DESCARGAR COMPROBANTE PDF**.

</details>

<details>
<summary><b>⚙️ Mecánicas y tecnología</b></summary>

- **Pedido variable:** cada partida solicita `2`, `3` o `5` panchos con papitas que se conservan durante toda la misión.
- **Alitas y mochila:** el repartidor comienza sin alitas; al equiparlas con <kbd>E</kbd> se colocan en su espalda sin tapar la mochila térmica roja de **PedidosYa**.
- **Helecho vs. contraseña:** cruzar el portal sin alitas transforma al repartidor en un helecho mágico con un modal recuperable (sin perder el progreso); con alitas equipadas y palabra clave incorrecta, muestra un rechazo específico de contraseña sin transformarse.
- **Potenciador Coca-Cola:** lata coleccionable que aumenta velocidad y tamaño por hasta **45 segundos**, con cuenta regresiva visible en el HUD persistente entre escenas.
- **Entrega incremental exacta:** controla `Solicitados`, `Entregados` y `Pendientes` sin permitir entregas excedentes.
- **Stack técnico:** HTML5, CSS3 (HUD, modales narrativos y soporte `prefers-reduced-motion`), JavaScript modular (`gameState.js`, `pixelSprites.js`, `playerController.js`, `pdfGenerator.js`, `scenes/`), **Phaser 3.80.1** incluido localmente en `vendor/phaser.min.js` y generador **PDF 1.4** propio sin dependencias externas en `js/pdfGenerator.js`.

</details>

---

## 🏆 Hackathon 2026 · La Feria de Soluciones Improbables

**Pabellón 3 — Mundos Inventados**

- **Problema:** **Lumina del Claro** quiere panchos con papas fritas, pero ningún servicio de delivery humano puede acceder al Reino Fae.
- **Solución:** videojuego 2D top-down en estilo *Fantasy Pixel Art* donde una persona repartidora de **PedidosYa** consigue alitas de cotillón, pronuncia `CHUNKERO` y cruza un portal interdimensional para entregar el pedido completo.
- **Ingrediente improbable N.º 3 — Comprobante oficial:** al completar exactamente la entrega, se emite el **COMPROBANTE OFICIAL DE ENTREGA — REINO FAE**, con sello mágico, firma ficticia de Lumina, fecha/hora y descarga del PDF real (`comprobante-chunkero-reino-fae.pdf`).
- **Deploy / Demo en vivo:** [https://hackaton-integrar-2026.vercel.app/](https://hackaton-integrar-2026.vercel.app/)
- **IA utilizada:** Antigravity (Google DeepMind / Gemini) — Agent Skills: `frontend-design`, `web-animation-design`, `design-ui-ux-game`.
- **SHA:** rama `dev`, commit `b84fc62`.
