---
name: motor-edith
description: Usa el motor EDITH (segundo motor, opcional) para piezas reutilizables de catálogo (cierres, títulos de producto, transiciones, ficha técnica, portadas y carruseles de plan, lista de equipo, sting de logo), videos de producto y clips ordenados por su contenido con revisión de oficio. Usar cuando el usuario diga "una ficha técnica", "video de producto", "un carrusel del plan", "la portada", "un cierre", "animar el logo", "qué piezas hay", "usa el motor EDITH" o "instala el motor EDITH".
---

# Motor EDITH

El plugin trae dos motores con una sola instalación. Elige así:

| Pedido | Motor |
|---|---|
| Reel a partir de clips con voz: subtítulos, gráficos, música, marca | **reel** (skill **flujo-edicion**) |
| Piezas de catálogo: cierres, títulos de producto, transiciones, ficha técnica, portadas y carruseles de plan, lista de equipo, sting de logo | **EDITH** |
| Videos de producto | **EDITH** |
| Clips que hay que ordenar por su contenido, con revisión de oficio | **EDITH** |

## Instalar y licencia (una sola vez)
Solo Mac con Apple Silicon o Linux x86_64. Avisa antes que descarga ~1-2 GB y tarda varios minutos.

```
node "$CLAUDE_PLUGIN_ROOT/scripts/reel.cjs" activar <clave>
node "$CLAUDE_PLUGIN_ROOT/scripts/reel.cjs" edith instalar
```
La clave se activa una sola vez con `activar`; `edith instalar` la activa solo en el motor EDITH y corre el doctor. `edith licencia activar <clave>` solo si reinstalas el motor a mano. Si la licencia no incluye el motor, explícalo y sigue con el motor reel. No muestres la clave.

## Flujo de un video
Datos en `~/ReelStudio/edith/clientes/<slug>/` (marca: `brand-profile.json`) y dentro cada `<campaña>/`. Abajo `<CLIENTE>` = `$HOME/ReelStudio/edith/clientes/<slug>` y `<CAMPAÑA>` = `<CLIENTE>/<campaña>`.

Obligatorios: 1, 3, 4, 5, 7, 8, 9 y 10. Opcionales: 2 y 6. Guía del motor: `edith flujo`. Si algo falla: `edith doctor --reparar`.

**1. Cliente** (una vez por negocio)
```
node "$CLAUDE_PLUGIN_ROOT/scripts/reel.cjs" edith nuevo-cliente cliente <slug> --nombre "Nombre" --whatsapp 0999999999 --colores "#bg,#primary,#accent,#text,#highlight" --logo /ruta/logo.png --glosario "Nombre,masa madre"
```
Pasa los colores que tengas (hasta 5, en ese orden, o `primary=#ff8a3d,text=#fff`): los que falten se derivan de los del cliente. Igual revisa `colors` en `brand-profile.json`. En `--glosario` van los nombres propios para la transcripción (productos, personas, lugares); el nombre comercial ya entra solo.

**2. Marca** (opcional): edita `<CLIENTE>/brand-profile.json`.
- Logo durante las escenas: por defecto solo sale en el cierre (`"persistent": false`). Para dejarlo visible en todas, pon `"persistent": true` dentro de `logo`, antes del paso 7.
- Para sumar nombres al glosario, repite el comando del paso 1 con `--glosario` (no hace falta editar el JSON).
- `piezas`: cierre, título y transición (ids de `edith piezas listar [--tipo outro|title|transition|logo]`). La clave `logo` (`logo-producto`) es solo para videos de producto.
```json
"logo": {"file": "logo.png", "position": "top-center", "persistent": true},
"piezas": {"outro": "cierre-sobrio", "title": "titulo-producto", "transition": "transicion-diagonal"}
```
En videos de producto se añade `"logo": "logo-producto"` dentro de `piezas`.

**3. Campaña**
```
node "$CLAUDE_PLUGIN_ROOT/scripts/reel.cjs" edith nuevo-cliente campaña "<CLIENTE>" <campaña>
```

**4. Brief** (sin él `editplan` no corre)
```
node "$CLAUDE_PLUGIN_ROOT/scripts/reel.cjs" edith brief plantilla <slug> <campaña>
```
Edita `<CAMPAÑA>/00_brief/plan-maestro.json` (guía en `LEEME.md`, al lado): en `guion_hablado` va lo que de verdad se dice. El cierre suma ~3-4 s a `duracion_objetivo` (12 s → ~14 s); descuéntalos.

**5. Clips y música**: un video = una carpeta `<CAMPAÑA>/01_raw/<clip_id>/` (p. ej. `clip1`) con una o varias tomas `.mp4`; un solo video largo también sirve. Música libre de derechos en `<CAMPAÑA>/02_assets/music/*.mp3` (el motor no la exige; nosotros sí).

**6. Revisar material** (opcional)
```
node "$CLAUDE_PLUGIN_ROOT/scripts/reel.cjs" edith media "<CAMPAÑA>/01_raw/clip1" -o "<CAMPAÑA>/03_analysis/media-info.json"
node "$CLAUDE_PLUGIN_ROOT/scripts/reel.cjs" edith transcribir "<CAMPAÑA>/01_raw/clip1/toma1.mp4" -o "<CAMPAÑA>/03_analysis/toma1.json"
```

**7. Edit-plan** → `<CAMPAÑA>/04_edit/edit-plan.json`
```
node "$CLAUDE_PLUGIN_ROOT/scripts/reel.cjs" edith editplan "<CAMPAÑA>" clip1
```
Revisa textos y cortes, y cópialo como `04_edit/clip1-edit-plan-v1.json` (`editplan` sobrescribe `edit-plan.json`).

**8. Borrador** → `<CAMPAÑA>/06_preview/clip1-draft-v1.mp4` y su página `06_preview/clip1-draft-v1-revision/index.html`
```
node "$CLAUDE_PLUGIN_ROOT/scripts/reel.cjs" edith render "<CAMPAÑA>" --edit-plan clip1-edit-plan-v1.json --output clip1-draft-v1.mp4 --sin-abrir
```
`--edit-plan` y `--output` son nombres de archivo, sin ruta.

**Muestra al usuario el borrador y su página de revisión y espera su visto bueno real.** No apruebes por tu cuenta. Cada cambio es un plan y un borrador nuevos (v2, v3…). La página de revisión muestra los avisos de QA: revísalos y cuéntaselos al usuario.

**9. Aprobar** (solo tras su visto bueno)
```
node "$CLAUDE_PLUGIN_ROOT/scripts/reel.cjs" edith aprobar "<CAMPAÑA>" --edit-plan clip1-edit-plan-v1.json --draft clip1-draft-v1.mp4
```

**10. Final** → `<CAMPAÑA>/07_output/clip1-final.mp4` (el nombre es el que pases en `--output`)
```
node "$CLAUDE_PLUGIN_ROOT/scripts/reel.cjs" edith render "<CAMPAÑA>" --edit-plan clip1-edit-plan-v1.json --output clip1-final.mp4 --final --sin-abrir
```
El final exige que el borrador vigente (el último del clip) esté aprobado con `edith aprobar`. Si el plan cambió después del borrador, rehaz el borrador (paso 8), muéstralo y apruébalo de nuevo (paso 9). Existe `--sin-aprobacion`, pero **no lo uses** salvo que el usuario lo pida expresamente; un rechazo del motor no es motivo para usarlo.

El final no hace preguntas ni genera página de revisión.

## Avisos y ayuda
- Si aparece el aviso `frame_negro`, revisa la primera toma.
- Sin pantalla: usa `--sin-abrir` en `render`, `revisar`, `clip` y `producto`.
- Usa `--help` de cada comando antes de ejecutarlo (`node "$CLAUDE_PLUGIN_ROOT/scripts/reel.cjs" edith render --help`); no inventes opciones.
- Antes de diseñar algo a mano, mira si ya existe la pieza en el catálogo (`edith piezas listar`).
- Explica en simple qué vas a hacer; no muestres JSON ni comandos salvo que los pidan.

## Reglas de calidad (también aplican aquí)
- **Siempre muestra una vista previa** y espera su visto bueno antes del render final.
- Videos completos: música (libre de derechos y sin Content ID), subtítulos, marca del negocio, llamado a la acción y cierre.
- En vehículos, oculta patentes/placas y datos de terceros. Si una pieza de EDITH no lo hace, tápalas antes en los clips (`ocultar`, skill **flujo-edicion**) y verifica el resultado.
- Lo que no se grabó no se inventa: di qué falta.
