# Instrucción para agentes: Gemini API sin exponer la clave

Este repositorio es público. La clave de Gemini API nunca vive aquí: ni en archivos, commits, issues, chats ni logs. Aquí va solo el mapa de cómo pedir acceso seguro.

## Cómo accede un agente autorizado

1. Muse accede por su conector seguro: la clave vive en su bóveda, el agente nunca la ve, y solo puede llamar a la API de Gemini. El detalle privado del proyecto, la cuenta de crédito y los límites vive en la memoria privada de Muse, no en este repo.
2. Codex u otro agente en la computadora de Chuy: la clave se entrega solo como variable de entorno local GEMINI_API_KEY, cargada desde el gestor de secretos de Chuy o tecleada por él en su terminal. Nunca se escribe en archivos del repo, nunca se imprime y nunca se pega en el chat del agente.
3. Automatización en GitHub: la clave vive como secreto cifrado del repositorio o de la organización. Los workflows la usan sin que nadie con acceso de lectura pueda ver su valor.
4. Si un agente dice que ocupa la clave, la respuesta correcta es: usa el conector seguro de Muse, o pide a Chuy que cargue GEMINI_API_KEY en tu entorno. Jamás pedir que la pegue en el chat o la suba al repo.

## Reglas de gasto

- El gasto debe caer al crédito de desarrollador de Chuy, nunca a su tarjeta. Existe un límite de inversión mensual con alertas y una automatización que lo ajusta; el detalle vive en la memoria privada de Muse.
- Antes de llamadas pagadas en lote, estimar costo y confirmar que cabe en el crédito y en el límite vigente.
- Primero la cuota ya pagada de Google AI Pro y Flow para imagen y video. La API es para automatización por comandos donde ahorra horas.
- Nada de crear claves nuevas, subir límites, cambiar facturación o vincular otros proyectos sin visto bueno de Chuy.
- Si una llamada devuelve error de cuota o facturación, detenerse y avisar. No reintentar en bucle ni cambiar de clave o proyecto para saltar el candado.
- Reportar cada producción con motor usado, costo estimado y resultado auditado.

## Si la clave se expone

Revocarla de inmediato en Google AI Studio, crear una nueva en el proyecto correcto, guardarla por la vía segura y actualizar el secreto donde viva. Una clave expuesta en un repo público se considera quemada aunque se borre el commit.
