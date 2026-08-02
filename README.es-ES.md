# Habilidad de Producción de Vídeo con IA

Una habilidad de Claude Code para flujos de trabajo completos de producción de vídeo con IA usando **WAN 2.2** para la generación de vídeo y **Qwen Image Edit 2511** para la generación de fotogramas clave a través de **ComfyUI**. Funciona completamente en local con GPUs de consumo. \
Si deseas generar con **Gemini** en lugar de modelos locales, por favor dirígete a https://github.com/zysilm-ai/gemini-video-producer-skill

## Uso con Claude Code

Simplemente describe el vídeo que quieres crear. Claude automáticamente:
- Iniciará el servidor ComfyUI si es necesario
- Te guiará a través del flujo de trabajo de producción
- Generará fotogramas clave y vídeos con tu aprobación en cada paso

**Ejemplo de conversación:**
```
Tú: Crea una escena de combate anime de 15 segundos con dos guerreros

Claude: Te ayudaré a crear ese vídeo. Voy a comenzar estableciendo
una Filosofía de Producción y descomponiendo las escenas...
```

**Ejemplo con meme:**
```
Tú: Crea un vídeo del meme "quiero ahorrar dinero vs solo vives una vez"

Claude: Crearé un vídeo relacionable que capture la lucha interna.
Voy a planificar la historia y el estilo visual...
```

---

## Descripción General

Esta habilidad te guía para crear vídeos profesionales generados por IA con un flujo de trabajo estructurado e iterativo:

0. **Selección del Modo de Pipeline** - Elige Vídeo-Primero (recomendado) o Fotograma-Clave-Primero
1. **Filosofía de Producción** - Define el estilo visual, el lenguaje de movimiento y el enfoque narrativo
2. **Descomposición de Escenas** - Descompone el vídeo en escenas con requisitos de movimiento
3. **Generación de Recursos** - Crea recursos reutilizables de personajes y fondos
4. **Generación de Fotogramas Clave/Vídeo** - Ejecuta el pipeline de forma determinista mediante `execute_pipeline.py`
5. **Revisión e Iteración** - Refina según los comentarios

El enfoque basado en filosofía asegura coherencia visual en todas las escenas, resultando en vídeos profesionales y cohesivos.

### Modos de Pipeline

| Modo | Descripción | Mejor Para |
|------|-------------|------------|
| **Vídeo-Primero** (Recomendado) | Genera solo el primer fotograma clave, luego los vídeos secuencialmente. El último fotograma de cada vídeo se convierte en el inicio de la siguiente escena. | Continuidad visual entre escenas |
| **Fotograma-Clave-Primero** | Genera todos los fotogramas clave de forma independiente, luego los vídeos entre ellos. | Control preciso sobre los fotogramas finales |

## Características Principales

- **100% Local** - No se necesitan APIs en la nube, funciona en tu GPU
- **Generación Rápida** - ~36 segundos por imagen (caliente), ~2 minutos por vídeo de 5 segundos
- **Baja VRAM** - Funciona en GPUs de 10GB usando cuantización GGUF
- **Alta Calidad** - Lightning LoRA (4 pasos) para imágenes, LightX2V (8 pasos) para vídeo
- **Dos Modos de Vídeo** - Imagen-a-Vídeo (I2V) y Primer-Último-Fotograma (FLF2V)
- **VAE Tiled** - Decodificación eficiente en memoria para VRAM limitada

## Tipos de Vídeo Soportados

- **Promocional** - Lanzamientos de productos, historias de marca, anuncios
- **Educativo** - Tutoriales, explicadores, cursos
- **Narrativo** - Cortometrajes, animaciones, vídeos musicales
- **Redes Sociales** - Contenido optimizado para plataformas (TikTok, Reels, Shorts)
- **Corporativo** - Demos, presentaciones, formación
- **Tráilers de Juegos** - Secuencias de acción, atmósfera, pistas de gameplay

## Requisitos del Sistema

| Componente | Mínimo | Recomendado |
|-----------|---------|-------------|
| VRAM GPU | 10GB | 12GB+ |
| RAM | 16GB | 32GB |
| Almacenamiento | 40GB libres | 60GB+ |
| SO | Windows/Linux | Windows 10/11, Ubuntu 22.04+ |

**Software Requerido:** Python 3.10+, Git, CUDA 12.x

---

## Generación Independiente

Para uso programático o manual sin Claude Code.

### 1. Configuración (Solo Primera Vez)

```bash
cd gemini-video-producer-skill

# Configuración automática completa (instala ComfyUI + descarga modelos ~40GB)
python scripts/setup_comfyui.py
```

Esto hará:
1. Clonará ComfyUI en `./comfyui/`
2. Instalará nodos personalizados (GGUF, VideoHelperSuite, Manager)
3. Descargará todos los modelos requeridos:
   - WAN 2.1 I2V GGUF (~11GB)
   - Qwen Image Edit 2511 GGUF (~13GB)
   - Codificadores de texto, VAEs y LoRAs (~14GB)

### 2. Iniciar el Servidor ComfyUI

```bash
# Usa automáticamente --cache-none para rendimiento óptimo en 10GB VRAM
python scripts/setup_comfyui.py --start
```

Mantén esto ejecutándose en segundo plano. El servidor debe estar en ejecución para la generación.

**Nota:** La marca `--cache-none` se usa automáticamente para permitir la carga secuencial de modelos, lo cual es crítico para la generación de fotogramas clave con múltiples referencias en sistemas con 10GB VRAM.

### 3. ¡Generar!

```bash
# Paso 1: Generar recurso de personaje (pose A neutral, fondo limpio)
python scripts/asset_generator.py character \
  --name warrior \
  --description "Un guerrero en iluminación dramática, estilo anime, armadura roja" \
  --output outputs/assets/warrior.png

# Paso 2: Generar fotograma clave con personaje (--free-memory es OBLIGATORIO)
python scripts/keyframe_generator.py \
  --free-memory \
  --prompt "Guerrero cargando hacia adelante, capa ondeando, iluminación dramática" \
  --character outputs/assets/warrior.png \
  --output outputs/keyframes/KF-A.png

# Paso 3: Generar un vídeo a partir del fotograma clave
python scripts/wan_video_comfyui.py \
  --free-memory \
  --prompt "El guerrero carga hacia adelante, capa ondeando" \
  --start-frame outputs/keyframes/KF-A.png \
  --output outputs/video.mp4
```

---

## Arquitectura

### Pipeline de ComfyUI

La habilidad usa ComfyUI con modelos cuantizados GGUF para un uso eficiente de la memoria GPU:

```
┌─────────────────────────────────────────────────────────────┐
│                    Servidor ComfyUI (:8188)                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐     ┌──────────────────────────────────┐  │
│  │   Prompt    │────▶│  Qwen Image Edit 2511            │  │
│  └─────────────┘     │  ├─ GGUF Q4_K_M (13GB)           │  │
│                      │  ├─ Lightning LoRA (4 pasos)      │  │
│                      │  └─ Tiled VAE Decode               │  │
│                      └──────────────┬───────────────────┘  │
│                                     │                      │
│                                     ▼                      │
│                              ┌─────────────┐               │
│                              │  Fotograma  │               │
│                              │   Clave     │               │
│                              │   (PNG)     │               │
│                              └──────┬──────┘               │
│                                     │                      │
│                                     ▼                      │
│                      ┌──────────────────────────────────┐  │
│                      │  WAN 2.1 I2V                     │  │
│                      │  ├─ GGUF Q4_K_M (11GB)           │  │
│                      │  ├─ LightX2V LoRA (8 pasos)       │  │
│                      │  └─ VAE Decode                   │  │
│                      └──────────────┬───────────────────┘  │
│                                     │                      │
│                                     ▼                      │
│                              ┌─────────────┐               │
│                              │   Vídeo     │               │
│                              │  (81 fotogr.)│               │
│                              └─────────────┘               │
└─────────────────────────────────────────────────────────────┘
```

### Modelos (Cuantizados GGUF)

**Modelos Predeterminados (~40GB):**

| Componente | Modelo | Tamaño | Propósito |
|-----------|-------|------|---------|
| Generación de Vídeo | WAN 2.1 I2V Q4_K_M | 11.3GB | Transformador de vídeo 14B |
| LoRA de Vídeo | LightX2V | 0.7GB | Distilación de 8 pasos |
| Generación de Imagen | Qwen Image Edit Q4_K_M | 13.1GB | Transformador de imagen 20B |
| LoRA de Imagen | Lightning | 0.8GB | Distilación de 4 pasos |
| Codificadores de Texto | UMT5-XXL + Qwen VL 7B | 13GB | Cuantizados FP8 |
| VAEs | WAN + Qwen | 0.4GB | Decodificación Vídeo/Imagen |

**Modelos MoE WAN 2.2 Opcionales (+24GB):**

| Componente | Modelo | Tamaño | Propósito |
|-----------|-------|------|---------|
| Experto HighNoise | WAN 2.2 I2V Q6_K | 12GB | Denoising temprano MoE |
| Experto LowNoise | WAN 2.2 I2V Q6_K | 12GB | Refinamiento MoE |

Descarga con: `python scripts/setup_comfyui.py --q6k`

**Total: ~40GB base** (+ ~24GB opcional para WAN 2.2)

### Rendimiento (RTX 3080 10GB)

| Tarea | Inicio en Frío | Caliente |
|------|------------|------|
| Generación de Imagen | ~63s | ~36s |
| Generación de Vídeo (81 fotogramas) | ~3 min | ~2 min |

---

## Referencia de Scripts

### execute_pipeline.py

Ejecuta un archivo pipeline.json completo de forma determinista.

```bash
# Verificar estado del pipeline
python scripts/execute_pipeline.py output/project/pipeline.json --status

# Validar estructura del pipeline
python scripts/execute_pipeline.py output/project/pipeline.json --validate

# Ejecutar etapa específica (modo vídeo-primero)
python scripts/execute_pipeline.py output/project/pipeline.json --stage assets
python scripts/execute_pipeline.py output/project/pipeline.json --stage first_keyframe
python scripts/execute_pipeline.py output/project/pipeline.json --stage scenes

# Ejecutar etapa específica (modo fotograma-clave-primero)
python scripts/execute_pipeline.py output/project/pipeline.json --stage assets
python scripts/execute_pipeline.py output/project/pipeline.json --stage keyframes
python scripts/execute_pipeline.py output/project/pipeline.json --stage videos

# Ejecutar todas las etapas con pausas de revisión
python scripts/execute_pipeline.py output/project/pipeline.json --all

# Regenerar un elemento específico
python scripts/execute_pipeline.py output/project/pipeline.json --regenerate KF-A
```

El ejecutor del pipeline automáticamente:
- Detecta el modo del pipeline (vídeo-primero o fotograma-clave-primero) desde el esquema
- Gestiona la VRAM usando `--free-memory` apropiadamente
- Registra el estado en pipeline.json
- Extrae los últimos fotogramas para la continuidad de escenas en modo vídeo-primero

### asset_generator.py

Genera recursos reutilizables para la generación de fotogramas clave.

```bash
# Identidad de personaje (pose A neutral, fondo blanco limpio)
python scripts/asset_generator.py character \
  --name [nombre_personaje] \
  --description "[descripción detallada del personaje]" \
  --output ruta/a/personaje.png

# Fondo (sin personas, solo entorno)
python scripts/asset_generator.py background \
  --name [nombre_fondo] \
  --description "[descripción del entorno]" \
  --output ruta/a/fondo.png

# Referencia de estilo
python scripts/asset_generator.py style \
  --name [nombre_estilo] \
  --description "[descripción del estilo]" \
  --output ruta/a/estilo.png
```

### keyframe_generator.py

Genera fotogramas clave usando imágenes de referencia de personajes.

**IMPORTANTE:** Siempre usa `--free-memory` para CADA generación de fotograma clave para prevenir la fragmentación de VRAM.

```bash
python scripts/keyframe_generator.py \
  --free-memory \                        # OBLIGATORIO - previene fragmentación de VRAM
  --prompt "Descripción de acción/escena" \
  --output ruta/a/fotograma_clave.png \
  --character ruta/a/personaje.png      # Identidad del personaje (QUIÉN)
  [--background ruta/a/fondo.png]       # Referencia de fondo
  [--preset low|medium|high]             # Predeterminado de resolución
```

**Generación de Múltiples Personajes:**

```bash
# Dos personajes (hasta 3 soportados) - siempre usa --free-memory
python scripts/keyframe_generator.py \
  --free-memory \
  --prompt "A la izquierda: guerrero atacando. A la derecha: ninja defendiendo." \
  --character assets/warrior.png \
  --character assets/ninja.png \
  --output keyframes/KF-battle.png

# Dos personajes con referencia de fondo
python scripts/keyframe_generator.py \
  --free-memory \
  --prompt "Guerreros enfrentándose en el patio del templo" \
  --background assets/backgrounds/temple.png \
  --character assets/warrior.png \
  --character assets/ninja.png \
  --output keyframes/KF-standoff.png
```

**Asignación de Ranuras de Referencia:**

| Ranura | Sin --background | Con --background |
|------|---------------------|-------------------|
| image1 | Personaje 1 | Fondo |
| image2 | Personaje 2 | Personaje 1 |
| image3 | Personaje 3 | Personaje 2 |

**Nota:** Con `--background`, se soportan máximo 2 personajes (3 ranuras de referencia totales).

### wan_video_comfyui.py

Genera vídeos a partir de fotogramas clave usando WAN 2.1/2.2.

```bash
python scripts/wan_video_comfyui.py \
  --prompt "Descripción del movimiento" \
  --output ruta/a/salida.mp4 \
  --start-frame ruta/a/inicio.png \
  [--end-frame ruta/a/fin.png]     # Para modo Primer-Último-Fotograma
  [--preset low|medium|high]        # Predeterminado de resolución
  [--steps 8]                       # Pasos de muestreo
  [--seed 0]                        # Semilla aleatoria
  [--moe]                           # WAN 2.2 MoE (mejor calidad, lento)
  [--moe-fast]                      # WAN 2.2 MoE + ALG (RECOMENDADO)
```

**Modos de Vídeo:**

| Modo | Argumentos | Caso de Uso |
|------|-----------|----------|
| I2V | `--start-frame` solo | Movimiento continuo desde un solo fotograma |
| FLF2V | `--start-frame` + `--end-frame` | Control preciso sobre el movimiento |

**Selección de Modelo:**

| Bandera | Modelo | Tiempo | Mejor Para |
|------|-------|------|----------|
| (ninguna) | WAN 2.1 Q4K + LoRA | ~6 min | Predeterminado, más rápido |
| `--moe-fast` | WAN 2.2 MoE + ALG | ~7 min | **RECOMENDADO** - Mejor equilibrio |
| `--moe` | WAN 2.2 MoE (20 pasos) | ~30 min | Calidad máxima |

**Nota:** Los modos WAN 2.2 requieren modelos adicionales. Descarga con: `python scripts/setup_comfyui.py --q6k`

### angle_transformer.py

Transforma los ángulos de cámara de fotogramas clave sin regenerar la imagen base.

```bash
python scripts/angle_transformer.py \
  --input ruta/a/fotograma_clave.png \
  --output ruta/a/transformado.png \
  [--rotate -45]                    # Rotación horizontal (-180 a 180)
  [--tilt -30]                      # Inclinación vertical (-90 a 90)
  [--zoom wide|normal|close]        # Tipo de lente
  [--prompt "descripción personalizada del ángulo"]  # Sobrescribir descripción auto-generada
```

**Ejemplos:**

```bash
# Plano dramático desde abajo
python scripts/angle_transformer.py \
  --input keyframes/KF-A.png \
  --output keyframes/KF-A-lowangle.png \
  --tilt -30

# Plano amplio rotado
python scripts/angle_transformer.py \
  --input keyframes/KF-B.png \
  --output keyframes/KF-B-wide.png \
  --rotate 45 \
  --zoom wide
```

### setup_comfyui.py

Configura y gestiona la instalación de ComfyUI.

```bash
python scripts/setup_comfyui.py              # Configuración completa
python scripts/setup_comfyui.py --check      # Verificar estado
python scripts/setup_comfyui.py --start      # Iniciar servidor
python scripts/setup_comfyui.py --models     # Descargar modelos solamente
python scripts/setup_comfyui.py --q6k        # Descargar modelos WAN 2.2 MoE (opcional)
```

---

## Predeterminados de Resolución

| Predeterminado | Resolución | Fotogramas | Uso de VRAM |
|--------|------------|--------|------------|
| low | 640x384 | 49 | ~8GB |
| medium | 832x480 | 81 | ~10GB |
| high | 1280x720 | 81 | ~16GB |

---

## Estructura de Directorios

```
gemini-video-producer-skill/
├── SKILL.md                    # Instrucciones de habilidad de Claude Code
├── README.md                   # Este archivo
├── scripts/
│   ├── execute_pipeline.py     # Ejecutor de pipeline
│   ├── asset_generator.py      # Generar recursos de personaje/fondo/estilo
│   ├── keyframe_generator.py   # Generar fotogramas clave con referencias de personajes
│   ├── angle_transformer.py    # Transformar ángulos de cámara de fotogramas clave
│   ├── wan_video_comfyui.py    # Generación de vídeo (WAN 2.1/2.2)
│   ├── setup_comfyui.py        # Configuración de ComfyUI y gestión del servidor
│   ├── core.py                 # Utilidades de generación compartidas
│   ├── comfyui_client.py       # Cliente API de ComfyUI
│   ├── utils.py                # Utilidades compartidas
│   └── workflows/              # Archivos JSON de flujo de trabajo de ComfyUI
│       ├── qwen_*.json         # Flujos de trabajo de generación de imágenes
│       ├── wan_i2v.json        # Imagen-a-Vídeo (WAN 2.1)
│       ├── wan_flf2v.json      # Primer-Último-Fotograma-a-Vídeo
│       ├── wan_i2v_moe.json    # WAN 2.2 MoE (20 pasos)
│       └── wan_i2v_moe_fast.json    # WAN 2.2 MoE + ALG (RECOMENDADO)
├── comfyui/                    # Instalación de ComfyUI (gitignored)
│   ├── models/                 # Todos los modelos almacenados aquí
│   └── output/                 # Directorio de salida de ComfyUI
├── references/
│   ├── prompt-engineering.md
│   ├── style-systems.md
│   └── troubleshooting.md
└── outputs/                    # Tu contenido generado
```

### Estructura del Directorio de Salida (Por Proyecto)

Cuando generas vídeos, el flujo de trabajo crea esta estructura:

```
outputs/my-project/
├── philosophy.md              # Filosofía de producción
├── style.json                 # Configuración de estilo
├── scene-breakdown.md         # Plan de escenas
├── pipeline.json              # Pipeline de ejecución (todos los prompts)
├── assets/
│   ├── characters/           # Recursos de identidad de personajes
│   ├── backgrounds/          # Referencias de entorno
│   └── styles/               # Referencias de estilo
├── keyframes/                # Fotogramas clave generados/extraídos
│   ├── KF-A.png              # Primer fotograma clave (generado)
│   ├── KF-B.png              # Extraído de scene-01 (vídeo-primero)
│   └── KF-C.png              # Extraído de scene-02 (vídeo-primero)
├── scene-01/
│   └── video.mp4
└── scene-02/
    └── video.mp4
```

**Modo Vídeo-Primero:** Solo KF-A se genera de forma tradicional. KF-B, KF-C, etc. se extraen automáticamente del último fotograma de cada vídeo, asegurando continuidad visual perfecta entre escenas.

**Modo Fotograma-Clave-Primero:** Todos los fotogramas clave se generan de forma independiente, luego los vídeos interpolan entre ellos.

---

## Solución de Problemas

### Servidor ComfyUI No En Ejecución

```bash
# Verificar si el servidor está en ejecución
curl http://127.0.0.1:8188/system_stats

# Iniciar el servidor
python scripts/setup_comfyui.py --start
```

### Modelos No Encontrados

```bash
# Verificar estado de la configuración
python scripts/setup_comfyui.py --check

# Descargar modelos faltantes
python scripts/setup_comfyui.py --models
```

### Sin VRAM / Generación Detenida

La decodificación VAE Tiled debería manejar la mayoría de los problemas de VRAM. Si los problemas persisten:

1. Usa un predeterminado de resolución inferior: `--preset low`
2. Reinicia el servidor ComfyUI para limpiar la memoria
3. Cierra otras aplicaciones GPU

### Generación Lenta

La primera ejecución es más lenta debido a la carga de modelos (~60s). Las ejecuciones posteriores con modelos calientes son más rápidas (~36s para imágenes).

### Fotogramas Clave Multi-Referencia Muy Lentos (30+ minutos)

Si la generación de fotogramas clave con múltiples referencias (fondo + 2 personajes) tarda más de lo esperado:

1. **Asegúrate de que `--cache-none` esté habilitado**: El servidor ComfyUI debe iniciarse con la marca `--cache-none`
   ```bash
   # Correcto - usa --cache-none automáticamente
   python scripts/setup_comfyui.py --start

   # O manualmente:
   python main.py --listen 0.0.0.0 --port 8188 --cache-none
   ```

2. **Por qué ocurre esto**: En 10GB VRAM, el codificador de texto Qwen VL 7B (~8GB) y el modelo de difusión (~12GB) no pueden caber simultáneamente en VRAM. Sin `--cache-none`, compiten por la memoria causando intercambio constante CPU↔GPU.

3. **Qué hace `--cache-none`**: Permite a ComfyUI descargar el codificador de texto después de que se completa la codificación, liberando ~8GB de VRAM para la etapa de muestreo de difusión.

Consulta [references/troubleshooting.md](references/troubleshooting.md) para más soluciones.

---

## Contribuyendo

¡Se aceptan contribuciones! Áreas de mejora:

- Soporte adicional de modelos (SD3.5, FLUX)
- Flujos de trabajo de ControlNet (depth, canny)
- Integración de generación de audio
- Herramientas de procesamiento por lotes

## Licencia

Licencia MIT - Consulta LICENSE.txt

## Reconocimientos

- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) - Framework de interfaz basado en nodos
- [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) - Soporte de modelos GGUF
- [WAN 2.1/2.2](https://github.com/Wan-Video/Wan2.1) - Modelo de generación de vídeo
- [LightX2V](https://huggingface.co/lightx2v) - LoRA de distilación Step/CFG
- [Qwen Image Edit](https://huggingface.co/Qwen/Qwen-Image-Edit-2511) - Modelo de generación de imágenes
- [Lightning LoRA](https://huggingface.co/lightx2v/Qwen-Image-Edit-2511-Lightning) - Generación rápida de 4 pasos
