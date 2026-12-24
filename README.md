# Oficina de agentes

Una oficina en 3D donde cada sala es un agente de IA de Claude Code y se ve cómo viaja el trabajo entre ellos.

Abrí `index.html` en el navegador (o activá GitHub Pages en el repo). No necesita instalar nada: carga three.js desde jsDelivr.

## Cómo está armado el equipo

| Agente | Modelo | Rol |
|---|---|---|
| Líder | Opus | Conversación principal: piensa, planea, resuelve lo difícil y verifica |
| Explore | Haiku | Solo lectura: barre muchos archivos y devuelve hallazgos con ruta y línea |
| totvs | Sonnet | Funcional de TOTVS Protheus: diccionario, impacto y planes |
| advpl | Sonnet | Escribe, revisa y compila AdvPL/TLPP |
| tms-logistica | Sonnet | Ingeniería inversa del TMS sobre SQL Server |
| power-bi | Sonnet | Modelo estrella, DAX y actualización |
| creador-de-agentes | Sonnet | Crea agentes nuevos solo si ninguno encaja y aplica el feedback |
| captacion-leads | Sonnet | Investigación de leads B2B, sin enviar nada |

La regla: cuando digo "implementalo", el líder le pasa el plan al especialista del dominio; cuando hay que revisar muchos archivos, va Explore.

## Qué se puede hacer

- Girar y acercar la oficina; tocar una sala o un agente para ver qué hace, su modelo y sus herramientas.
- Elegir un caso y seguir al mensajero de sala en sala, con el registro de actividad al costado.

Los casos están basados en tickets reales, sin datos de personas ni clientes. Es una simulación: no muestra la actividad en vivo de los agentes.
