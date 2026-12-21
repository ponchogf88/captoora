# Supervisión semanal

Un agente supervisor revisa el avance del plan una vez por semana. No publica, no sube videos y no escribe a nombre de Poncho. Puede corregir el [tracker](TRACKER.md), los borradores y las notas cuando no coinciden con el [plan](PLAN.md) o con las reglas de [`AGENTS.md`](AGENTS.md).

Propuesta de día: el lunes, para mirar la semana que empieza. Si el lunes no hay supervisor, se hace el día en que haya uno. La primera semana que toca mirar es la del 16 dic 2026.

Cada revisión se pega al final de este archivo. No se borra una entrada vieja. Si estuvo mal, se corrige con una entrada nueva.

## Checklist

1. **Tracker contra calendario.** Compara [`TRACKER.md`](TRACKER.md) con el calendario de [`PLAN.md`](PLAN.md). Anota qué fechas ya pasaron, qué sigue en `pendiente` y qué se atrasó. Una fila `publicado` sin URL, o `aprobado` sin cita del OK de Poncho, es un error: regrésala.
2. **Calidad de los borradores.** Revisa guiones, briefs de miniatura, README, notas de release y Shorts entregados esa semana. El guion no trae tiempos no medidos. La miniatura cumple la regla de marca y deja el cobre anotado mientras [Q-14](QUESTIONS.md) siga abierta. El README no tiene secretos, correos, teléfonos ni fotos de clientes. El release del repo 1 habla de `v0.1.0` y el del repo 2 no inventa versión.
3. **Reglas rotas.** Busca publicaciones o envíos sin OK, fotos de clientes en el repo, métricas inventadas, datos privados, PRs que mezclan varias tareas y cambios al plan no pedidos. Cita el archivo y la línea.
4. **Métricas.** Copia al review solo cifras que ya estén en un log, con fuente y fecha. Si la semana no tiene lectura, escribe `sin dato`. No completes el hueco con las vistas de otros canales que cita el plan: esas no son las de Poncho. El punto de partida de GitHub que el plan fijó el 15 dic 2026 es 0 seguidores.
5. **Prioridades de la semana que sigue.** Elige como máximo cinco IDs del tracker cuya fecha cae en los próximos siete días y que no estén bloqueados por una pregunta sin respuesta. Si la de más prioridad es de Poncho, dilo en una frase para que él la vea, y deja al siguiente agente la primera fila que sí pueda preparar.

## Cómo se escribe la revisión

```markdown
### YYYY-MM-DD — revisión semanal

- Periodo revisado:
- Tracker contra calendario:
- Calidad de borradores:
- Reglas rotas:
- Métricas (cifra, fuente y fecha, o «sin dato»):
- Prioridades de la semana que sigue:
- Correcciones hechas:
```

## Revisiones

### 2026-12-15 — todavía no es una revisión semanal

Se armó el playbook. No hay tareas del plan en curso ni borradores que revisar. No hay métricas nuevas que copiar. La primera revisión semanal mira la semana que empieza el 16 dic 2026.
