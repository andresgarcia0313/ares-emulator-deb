# Guia de configuracion grafica - ares v147

Guia para obtener la mejor calidad visual en ares, especialmente para SNES, segun tu tipo de pantalla.

## Acceso a las opciones

Todas las opciones graficas estan en el menu superior de ares:

- **Settings > Output** -- Driver de video, escala, aspecto
- **Settings > Shaders** -- Seleccion de shader (filtro grafico)
- **Settings > Boot Options** -- Color bleed y opciones por sistema

## Configuracion por tipo de pantalla

### Pantalla de portatil (LCD/IPS, 1080p)

Las pantallas LCD no tienen phosphor ni scanlines naturales, asi que simular CRT no se ve bien en tamanhos pequenhos. La mejor opcion es **pixel art upscaling**.

**Configuracion recomendada:**

| Opcion | Valor |
|---|---|
| Output scale | **4x** (llena 1080p vertical) |
| Aspect correction | **Activado** (mantiene 4:3) |
| Shader | **`edge-smoothing/scalefx.slangp`** |

ScaleFX suaviza las diagonales y curvas del pixel art, haciendo que los sprites se vean como arte vectorial limpio sin perder detalle.

**Alternativas para portatil:**

| Shader | Ruta | Efecto |
|---|---|---|
| ScaleFX | `edge-smoothing/scalefx.slangp` | Suavizado inteligente de pixel art -- **recomendado** |
| xBR | `pixel-art-scaling/` (buscar .slangp) | Algoritmo alternativo de upscaling |
| Sharpen | `sharpen/` | Afilar imagen si se ve borrosa |
| Sin shader | (ninguno) | Pixeles puros, crisp |

### Monitor externo grande (24"+, LCD/IPS)

En pantallas grandes los pixeles se ven demasiado cuadrados. Dos buenas opciones:

**Opcion A -- CRT simulado:**

| Opcion | Valor |
|---|---|
| Output scale | **4x** o **5x** |
| Shader | **`crt/crt-geom.slangp`** |

CRT-Geom simula la curvatura, scanlines y phosphor glow de un televisor CRT clasico. Mas ligero que CRT-Royale.

**Opcion B -- CRT premium (GPU dedicada recomendada):**

| Opcion | Valor |
|---|---|
| Output scale | **4x** |
| Shader | **`crt/crt-royale.slangp`** |

CRT-Royale es el shader CRT mas completo: simula phosphor triads, bloom, curvatura y enmascaramiento. Requiere mas GPU.

### Cualquier pantalla -- Nostalgia analogica

Si quieres el look "composite" de conectar el SNES por cable amarillo:

| Opcion | Valor |
|---|---|
| Shader | **`ntsc/ntsc-adaptive.slangp`** |

Simula la senhal NTSC con color bleeding y artefactos de la epoca. Combinable con shaders CRT.

## Catalogo completo de shaders

ares incluye 39 packs de shaders slang. Los mas relevantes para SNES:

### Mejora de pixel art (recomendados para LCD)

| Shader | Archivo | Descripcion |
|---|---|---|
| **ScaleFX** | `edge-smoothing/scalefx.slangp` | Suavizado de bordes preservando detalle |
| **xBR** | `pixel-art-scaling/` | Upscaling inteligente multi-pass |
| **Anti-aliasing** | `anti-aliasing/` | AA generico para suavizar |

### Simulacion CRT (recomendados para monitores grandes)

| Shader | Archivo | Descripcion |
|---|---|---|
| **CRT-Royale** | `crt/crt-royale.slangp` | CRT completo: phosphor, bloom, curvatura. Pesado |
| **CRT-Geom** | `crt/crt-geom.slangp` | CRT con curvatura y scanlines. Ligero |
| **CRT-Lottes** | `crt/` (buscar lottes) | CRT minimalista por Timothy Lottes |
| **Scanlines** | `scanlines/` | Solo scanlines sin curvatura |

### Simulacion de senhal analogica

| Shader | Archivo | Descripcion |
|---|---|---|
| **NTSC Adaptive** | `ntsc/ntsc-adaptive.slangp` | Simula senhal composite NTSC |
| **PAL** | `pal/` | Simula senhal PAL europea |
| **VHS** | `vhs/` | Efecto cinta VHS (divertido) |

### Otros efectos

| Shader | Archivo | Descripcion |
|---|---|---|
| **Film grain** | `film/` | Granulado cinematografico |
| **Cel shading** | `cel/` | Efecto cartoon/comic |
| **Sharpen** | `sharpen/` | Afila la imagen |
| **Deblur** | `deblur/` | Reduce borrosidad |
| **HDR** | `hdr/` | Rango dinamico expandido |

## Como aplicar un shader

1. Abre ares y carga un juego
2. Ve a **Settings > Shaders**
3. Navega a `/usr/share/ares/Shaders/shaders_slang/` (instalacion .deb) o `/usr/local/share/ares/Shaders/shaders_slang/` (compilacion manual)
4. Selecciona el archivo `.slangp` del shader deseado
5. El cambio se aplica inmediatamente -- puedes probar varios sin reiniciar

## Como quitar un shader

- **Settings > Shaders > None** o seleccionar un shader vacio

## Librashader requerido

Los shaders necesitan [librashader](https://github.com/SnowflakePowered/librashader) instalado. Sin el, veras el mensaje "Failed to load librashader" y los shaders no funcionaran.

Instrucciones de instalacion en [README.md](README.md#librashader-opcional).

## Otras opciones de calidad

### Run Ahead (reduccion de input lag)

**Settings > (sistema) > Run Ahead: 1 frame**

Reduce la latencia de entrada en 1 frame (~16ms). Duplica los requisitos de CPU pero vale la pena para juegos de accion.

### VSync

Activar para evitar screen tearing. En la mayoria de sistemas modernos ya esta habilitado por el compositor de escritorio (KDE Plasma, GNOME).

### Aspecto 4:3

Siempre activar **Aspect Correction** para mantener la proporcion original del SNES. Sin esto, la imagen se estira a 16:9 y los sprites se ven deformados.

## Recomendacion final por genero

| Genero | Shader sugerido | Ejemplo de juegos |
|---|---|---|
| RPG (sprites detallados) | ScaleFX | Chrono Trigger, FF6, Earthbound |
| Plataformas (accion rapida) | ScaleFX o ninguno | Super Mario World, DKC, Mega Man X |
| Carreras (Mode 7) | CRT-Geom o NTSC | F-Zero, Super Mario Kart |
| Peleas | Sin shader (latencia minima) | Street Fighter II, Killer Instinct |
| Aventura | CRT-Royale | Zelda: ALttP, Secret of Mana |
