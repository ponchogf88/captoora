# Manual para agentes — crecimiento YouTube y GitHub

Este manual es para cualquier agente (Grok Bot, Cursor, Claude, ChatGPT, Codex, Copilot, Gemini u otro) que abra el repo sin contexto de chat. El estado del trabajo está en los archivos, no en la conversación.

Poncho tiene poca cuota por herramienta. Si una se acaba, otra sigue. Los prompts para arrancar están en [`ARRANQUE.md`](ARRANQUE.md).

## Misión

Preparar y llevar el control del plan aprobado de YouTube y GitHub de Jesús «Poncho» Gutiérrez Flores, abogado, fotógrafo, constructor de IA aplicada y dueño de Captoora Studio, en Monterrey.

El plan está en [`PLAN.md`](PLAN.md). El calendario va del 16 dic 2026 al 14 ene 2027. Tú dejas borradores, checklists y evidencia. Poncho decide y publica. Este sistema no publica solo.

Una sesión hace una tarea, deja el tracker y el log al día, abre un pull request y se detiene.

## Cómo empezar una sesión

Lee en este orden, antes de editar:

1. Este archivo.
2. [`PLAN.md`](PLAN.md), sobre todo el aviso de fotos de clientes.
3. [`TRACKER.md`](TRACKER.md).
4. [`QUESTIONS.md`](QUESTIONS.md).
5. El log más reciente en [`logs/`](logs/README.md). Ignora `_TEMPLATE.md`. Si hay varias sesiones en el mismo día, lee la última.
6. La revisión más nueva de [`SUPERVISION.md`](SUPERVISION.md), si ya hay una. No esperes al supervisor para trabajar.

Si el chat dice una cosa y el tracker dice otra, manda el tracker.

## Relevo

Cada sesión, de cualquier herramienta, deja el trabajo tomado a la mitad de forma que la siguiente lo continúe sin preguntar.

Antes de cerrar, aunque te hayas quedado sin cuota, sin tiempo o bloqueado:

- [`TRACKER.md`](TRACKER.md) refleja lo que sí pasó: estado, evidencia y notas.
- El log del día existe y dice dónde quedaste.
- Esos dos cambios van en el mismo PR que la tarea. No dejes el tracker solo en el chat.

Si no pudiste abrir el PR, el log dice el nombre de la rama y qué falta para abrirla. La siguiente herramienta parte de esa rama, no de cero.

## Cómo elegir la siguiente tarea

1. No tomes una fila bloqueada por una pregunta de [`QUESTIONS.md`](QUESTIONS.md) que siga sin respuesta. El borrador sí se puede avanzar cuando la nota de la fila lo diga.
2. Entre las que siguen, toma la de fecha objetivo más temprana que esté en `pendiente`.
3. Si ese día hay varias, toma la que aparece primero en la tabla.
4. Si la fila es solo de Poncho (grabar, publicar, moderar dentro de YouTube Studio, cambiar el perfil, enviar un post), no la marques hecha y no hables por él. Busca la fila de agente ligada (guion, brief, README, texto). Si no hay trabajo de agente sin bloqueo, anota en el log «esperando a Poncho», cita el ID y toma la siguiente fila de agente que no esté bloqueada.
5. Si una fila está `en curso` y el log de hoy nombra a otro agente, no la tomes.
6. Si está `en curso`, no hay PR abierto de ese ID y el último log es de un día anterior, retómala y escribe en las notas que hubo relevo.
7. Una tarea por sesión. Un PR. No adelantes la siguiente “ya que estás ahí”.

## Definición de hecho

El entregable de una tarea de agente vive en `growth/entregables/<tipo>/<ID>.md`, salvo que la tarea sea un archivo que el plan ya nombra. No se commitean fotos de clientes ni rollos de sesión. El brief describe la foto; el archivo se queda en la nube.

Estados:

| Estado | Cuándo se usa |
| --- | --- |
| pendiente | Nadie la ha tomado, o se soltó sin avance. |
| en curso | La tomaste y todavía no está el entregable. |
| listo para revisión | El borrador cumple la definición de abajo. Poncho aún no da el OK. |
| aprobado | Hay un OK explícito de Poncho citado en notas (fecha y dónde lo dijo). El silencio no es OK. |
| publicado | Hay OK citado y la URL pública que él confirmó. Sin las dos cosas, no uses este estado. |

Tú puedes pasar de `pendiente` a `en curso` y de ahí a `listo para revisión`. `aprobado` y `publicado` solo con la cita y, en el segundo, la URL.

### Guion

- Título y gancho de los primeros 5 segundos, tomados del plan.
- Beats numerados. Cada beat dice `confirmado` o `por confirmar`.
- Short que se corta, con la duración que ya trae el plan.
- Herramienta, tiempo y prompt solo si Poncho los confirmó. Si no, la línea dice `por confirmar` y la pregunta está en [`QUESTIONS.md`](QUESTIONS.md).
- Cero cifras que el plan no tenga. Cero nombres de clientes, correos o teléfonos.

Hecho: archivo en el PR, fila en `listo para revisión`, log con la ruta. Grabar o subir el video es otra fila.

### Miniatura

- Un protagonista. Texto de máximo 3 palabras, leíble al tamaño de un timbre en el celular.
- Misma posición de texto y de logo que la plantilla del canal. Si la plantilla aún no existe, el brief la propone y lo dice.
- Paleta de la regla de marca de este manual, y una línea que recuerda el acento cobre del plan mientras [Q-14](QUESTIONS.md) siga abierta.
- Nombre de archivo revisado: no entra nada llamado `IMAGE2_GENERATED`, `gemini` o `BORRADOR`, ni una foto cruda.
- Si hace falta una foto de clienta, el brief no la adjunta. Dice qué autorización falta.

Hecho: el brief está en revisión. La miniatura no está subida a YouTube.

### README

- Sigue el esquema del plan (perfil ES, perfil EN, o los 10 puntos del repo).
- Los corchetes siguen vacíos cuando el dato no está confirmado.
- MIT solo para código. Las imágenes llevan aviso de «todos los derechos reservados» y no son fotos de clientes.
- Sin secretos, sin `.env`, sin claves, sin correos, sin teléfonos.

Hecho: borrador en `listo para revisión`. Subirlo al perfil o hacer público el repo es otra fila y pide OK.

### Release

- Checklist de lanzamiento del plan, casilla por casilla, con ruta de evidencia o con la palabra `falta`.
- Notas del release redactadas. En el repo 1 la etiqueta del plan es `v0.1.0`. En el repo 2 el plan no fija versión: no inventes el número.
- El tag no se empuja y el release no se crea en público sin OK.

Hecho: checklist completo en el PR y fila en `listo para revisión`. `publicado` solo con la URL del release y el OK citado.

### Short

- Duración que fija el plan (25 s, 20 s, 15 s, o la que esa fila diga).
- Qué se ve, en orden, y el subtítulo si el plan lo pide.
- Autorización: cuál pregunta cubre a las personas que salen. Si no está respondida, el corte no se da por cerrado.
- El video no se sube en esta fila. Subirlo es la fila de tipo `publicación`.

Hecho: descripción del corte (y el archivo solo si no es foto de cliente dentro de este repo) en `listo para revisión`.

### El resto de los tipos

Autorización, canal, moderación, grabación, edición, publicación, promoción, repo, comentarios, comunidad, métricas y calendario usan la misma regla: el agente entrega checklist o texto en `growth/entregables/<tipo>/<ID>.md`, deja la fila en `listo para revisión` si el responsable incluye al agente, y no saca nada a internet. Una fila cuyo responsable es solo Poncho se queda en `pendiente` hasta que él la haga. Tú puedes dejar en notas el enlace al borrador que le preparaste.

## Reglas duras

1. No publiques, no subas, no postees ni envíes nada sin el OK explícito de Poncho. Eso incluye YouTube, Shorts, releases, el README del perfil, X, LinkedIn, comunidades, WhatsApp, correo y comentarios publicados a su nombre. Sí se permite push de la rama y abrir el PR de revisión en este repo. No hagas merge salvo que Poncho lo pida.
2. No metas fotos de clientes en un repo público. Tampoco en este. Borrarlas después no las saca del historial de git.
3. Confirma la autorización del cliente antes de usar sus fotos en un video, un Short, una miniatura o un GIF. Portafolio no se da por sentado para YouTube, redes ni GitHub. El vestido pide permiso aparte para la edición con IA y para mostrarlo. En los BTS, permiso de quien salga. En los reels, música con licencia.
4. No inventes métricas, vistas, suscriptores, estrellas, tiempos de producción ni handles. Si falta el dato, escribe `sin dato` y la fecha en que lo buscaste. Las vistas citadas en el plan se quedan como están.
5. Marca. El fondo oficial de Captoora es el Antigravity Orbital Halo de [`skills/antigravity-halo-cursor`](../skills/antigravity-halo-cursor/SKILL.md), sobre negro. Paleta: negro `#000000`, lima `#CCFF00`, cian `#00D4FF`. Tipografía: Syncopate en títulos, Syne en cuerpo, Space Grotesk en etiquetas y botones. El plan de miniaturas todavía dice acento cobre y pide confirmar los códigos: mientras [Q-14](QUESTIONS.md) esté abierta, el brief usa esta paleta y menciona el cobre, y no se publica.
6. Ediciones chicas. Un PR por tarea. Este PR que crea el playbook es la excepción. No reescribas `PLAN.md` de paso. No toques el logo, `index.html` ni rollos de sesión por una tarea de crecimiento.
7. Repo público. En estos archivos no van correos, teléfonos ni nombres de clientes. Los secretos no se copian al repo.
8. Ley visual del estudio: antes de una pieza visual, lee [`docs/LEY_VISUAL_CAPTOORA.md`](../docs/LEY_VISUAL_CAPTOORA.md). Foto protagonista, sin recortar personas, sin lámina de puro texto. Las fotos de sesión no se guardan en el disco interno: van de la tarjeta a la nube.

## Cómo registrar el trabajo

1. Copia [`logs/_TEMPLATE.md`](logs/_TEMPLATE.md) a `logs/YYYY-MM-DD.md` si ese día aún no tiene archivo. Si ya existe, agrega otra `## Sesión` al final. No borres sesiones anteriores.
2. Llena fecha, herramienta, ID de la tarea, qué hiciste, archivos, bloqueos y el siguiente paso.
3. En el tracker: estado, ruta o URL en «enlace/evidencia», y una nota de una o dos líneas.
4. Si te bloqueaste, la pregunta nueva va primero a [`QUESTIONS.md`](QUESTIONS.md) y el log cita su ID.
5. Cierra la sesión solo cuando el tracker y el log ya están en el commit del PR.

## Cómo escalar una pregunta a Poncho

No adivines un dato que el plan dejó abierto.

1. Agrega la pregunta en [`QUESTIONS.md`](QUESTIONS.md) con el siguiente `Q-` libre, la fecha, qué filas bloquea y la palabra `sin respuesta`.
2. En la fila del tracker, anota el ID de la pregunta. Déjala en `en curso` si ya hay borrador parcial, o regrésala a `pendiente` si no avanzaste.
3. Sigue con otra tarea que no dependa de esa respuesta, si te queda sesión para una sola. Si no, haz el relevo y detente.
4. Cuando Poncho responda, pega la respuesta bajo la pregunta, con la fecha, y entonces sí mueve las filas que esa respuesta desbloquea.

## Supervisión

Un agente supervisor revisa una vez por semana con [`SUPERVISION.md`](SUPERVISION.md). Puede corregir estados, borradores y notas. Lee su última entrada al empezar. Si te corrige, no lo deshagas en silencio: si estás en desacuerdo, deja una pregunta, no una discusión dentro del plan.

El supervisor tampoco publica.

## Mapa

| Archivo | Para qué |
| --- | --- |
| [`ARRANQUE.md`](ARRANQUE.md) | Prompt de arranque, uno por herramienta, y la regla de relevo. |
| [`PLAN.md`](PLAN.md) | Plan aprobado. Fuente de títulos, ganchos, cifras y enlaces. |
| [`TRACKER.md`](TRACKER.md) | Qué sigue y en qué estado está. |
| [`QUESTIONS.md`](QUESTIONS.md) | Lo que solo Poncho puede cerrar. |
| [`SUPERVISION.md`](SUPERVISION.md) | Checklist semanal y archivo de revisiones. |
| [`logs/`](logs/README.md) | Bitácora de cada sesión. |
