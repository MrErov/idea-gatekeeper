# Idea Gatekeeper

**Decide si una idea merece construirse — antes de gastar tokens o código.**

<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/README-English-287e84?style=for-the-badge" alt="English" height="28"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/README-Espa%C3%B1ol-287e84?style=for-the-badge" alt="Español" height="28"></a>
  <a href="./README.pt.md"><img src="https://img.shields.io/badge/README-Portugu%C3%AAs-287e84?style=for-the-badge" alt="Português" height="28"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/README-Fran%C3%A7ais-287e84?style=for-the-badge" alt="Français" height="28"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/README-%E6%97%A5%E6%9C%AC%E8%AA%9E-287e84?style=for-the-badge" alt="日本語" height="28"></a>
  <a href="./README.zh.md"><img src="https://img.shields.io/badge/README-%E4%B8%AD%E6%96%87-287e84?style=for-the-badge" alt="中文" height="28"></a>
</p>

<p>
  <a href="https://github.com/MrErov/idea-gatekeeper/releases"><img src="https://img.shields.io/github/v/release/MrErov/idea-gatekeeper?style=for-the-badge" alt="Última versión" height="28"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-397b53?style=for-the-badge" alt="Licencia: MIT" height="28"></a>
</p>

<p>
  <img src="readme/assets/hero.svg" width="100%" alt="Idea Gatekeeper: pre-evaluación de ideas en Markdown puro. CRITIC, ARCHITECT y SCORECARD producen un veredicto YAML; salida real del ejemplo: PIVOT. Alpha 0.1.0, MIT.">
</p>

Idea Gatekeeper es una skill de pre-evaluación, agnóstica al harness y escrita en Markdown puro. Evalúa una idea de negocio, un proyecto de hackathon, un repositorio nuevo o una propuesta de funcionalidad con un crítico adversarial, un recorte de MVP con no-objetivos explícitos y un veredicto YAML estructurado.

**Estado: alpha `0.1.0`.** Una skill personal pequeña, no un servicio alojado ni una compuerta automática. El contrato de salida está documentado en [`AGENTS.md`](AGENTS.md); hoy nada lo hace cumplir.

**Tú traes:** una idea y lo que realmente sabes de ella: notas, archivos o `unknown`. **Recibes:** un artefacto Markdown con veredicto YAML, las preguntas y la evidencia que lo sustentan, un MVP mínimo, no-objetivos explícitos y el siguiente paso.

## ¿Por qué esto en lugar de preguntarle a un LLM?

- **Tres compuertas, no un solo prompt.** [CRITIC](CRITIC.md) nombra la suposición letal — la suposición que, si es falsa, elimina la razón de existir de la idea — y se detiene temprano cuando se confirma. [ARCHITECT](ARCHITECT.md) recorta hasta un MVP reversible; [SCORECARD](SCORECARD.md) escribe el veredicto.
- **El puntaje no es la confianza.** `viability_score` mide el potencial si las suposiciones se cumplen; `evidence_level` registra lo que realmente se observó. `evidence_level: assumptions` nunca puede producir `APPROVED`.
- **Dos modos más un pase rápido.** `business` para productos y servicios, `repo` para funcionalidades y repositorios (lee el repositorio objetivo en solo lectura antes de preguntar), y un pase rápido de 3 preguntas para hackathons o fechas límite estrictas.
- **Sin runtime.** Cuatro archivos Markdown y ejemplos opcionales; sin paquetes, base de datos, SDK ni tablero.
- **Veredicto legible por agentes.** El frontmatter YAML permite que un paso posterior consuma el veredicto sin interpretar prosa — si decide optar por hacerlo.

**No** es investigación de mercado (no navega la web ni calcula TAM/SAM/SOM), **no** es una revisión de especificaciones ni de código, y **no** garantiza que una idea funcione.

## Inicio rápido

Idea Gatekeeper es Markdown puro: sin runtime, paquetes ni paso de compilación.

**Ruta más rápida (sin instalar):** en cualquier agente que pueda leer URLs, pega este prompt y reemplaza la última línea:

```text
Lee estos cuatro archivos antes de responder:
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/SKILL.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/CRITIC.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/ARCHITECT.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/SCORECARD.md

Luego aplica Idea Gatekeeper a esta idea: <tu idea>
```

Si tu agente no puede leer URLs, clona el repositorio o pega los cuatro archivos en el contexto. Hay prompts listos para cada modo en [`templates/prompts.md`](templates/prompts.md).

Para instalarlo como skill de OpenCode, clona el repositorio (o descárgalo) y, desde la carpeta que lo contiene:

```bash
git clone https://github.com/MrErov/idea-gatekeeper.git
mkdir -p ~/.config/opencode/skills
cp -r idea-gatekeeper ~/.config/opencode/skills/idea-gatekeeper
```

Estos comandos asumen una shell POSIX (macOS, Linux o WSL); en Windows, copia la carpeta en `%USERPROFILE%\.config\opencode\skills\idea-gatekeeper`.

Para cualquier otro harness o modelo de chat, agrega [`SKILL.md`](SKILL.md), [`CRITIC.md`](CRITIC.md), [`ARCHITECT.md`](ARCHITECT.md) y [`SCORECARD.md`](SCORECARD.md) al contexto y pídele que evalúe tu idea. [`templates/idea.template.md`](templates/idea.template.md) es una plantilla de entrada opcional.

Luego envía la idea:

```text
Usa Idea Gatekeeper con esta idea de negocio:
<describe la idea, el usuario, la alternativa actual, la evidencia y las restricciones>
```

Para una funcionalidad de repositorio, usa el modo `repo`: `Evalúa esta propuesta de funcionalidad para este repositorio con Idea Gatekeeper (modo repo): ...`. Para un hackathon o una fecha límite estricta, usa el pase rápido de abajo: 3 preguntas, un MVP de una sola demo y no-objetivos. El modo se infiere de la solicitud; si es ambiguo, la skill pregunta una vez.

La skill devuelve el artefacto en el chat y ofrece guardarlo. Para escribirlo directamente, agrega: *"Escribe el artefacto en `specs/idea-eval.md`."*

## Pase rápido para hackatones

Usa el pase rápido cuando el equipo tiene minutos, no días, para elegir qué construir. Hace como máximo 3 preguntas críticas, recorta hasta un MVP de una sola demo y exige una lista de **lo que NO se va a construir**.

1. **Empieza por la fecha límite.** Envía: `Pase rápido: tenemos 10 minutos en un hackathon. ¿Deberíamos construir <idea>?` La skill indica el límite de tiempo y la suposición letal, luego hace una pregunta a la vez (como máximo 3) y se detiene temprano si la suposición letal se confirma.
2. **Responde con lo que sabes.** Nombra a las personas concretas con el problema y qué usan hoy. Las respuestas vagas cuentan como suposiciones, no como evidencia; si es todo lo que tienes, el veredicto queda limitado a `PIVOT` o `REJECTED`.
3. **Lee el veredicto.** `REJECTED` significa cambiar de idea ahora; `PIVOT` significa ejecutar el experimento más pequeño o acotar la demo primero; `APPROVED` requiere un MVP concreto y evidencia `partial` o `validated`.
4. **Si sigues adelante, construye solo el MVP.** Respeta el MVP de una sola demo, los criterios de salida y la lista de **lo que NO se va a construir**. Pide guardar el artefacto en `specs/idea-eval.md` si el equipo quiere un registro.

Ejemplo resuelto: [`examples/003-hackathon/`](examples/003-hackathon/idea.md) ejecuta el pase rápido sobre un menú QR offline-first para food trucks (ficticio) y se detiene tras la pregunta 2 con `PIVOT`.

Esto es una recomendación de alcance y de seguir / pivotar / no construir, no investigación de mercado ni una garantía de que la demo funcione o gane.

## Míralo en acción

| Ejemplo | Modo | Veredicto | Evidencia | Qué demuestra |
| --- | --- | --- | --- | --- |
| [`001-business`](examples/001-business/idea.md) | `business` | `PIVOT` | `assumptions` | La evidencia basada solo en suposiciones limita el veredicto a `PIVOT` |
| [`002-repo`](examples/002-repo/idea.md) | `repo` | `APPROVED` | `partial` | Inspección del repositorio en solo lectura y reutilización de código existente |
| [`003-hackathon`](examples/003-hackathon/idea.md) | `business`, pase rápido | `PIVOT` | `assumptions` | Salida temprana en la pregunta 2 al confirmarse la suposición letal |

[`examples/001-business/`](examples/001-business/idea.md) es un ejercicio completo para una idea de negocio ficticia, LatePay (los nombres y números son ilustrativos). Su evaluación empieza así:

```yaml
---
phase: -1-idea-eval
mode: business
status: PIVOT
viability_score: 6
overengineering_risk: MEDIUM
mvp_ready: true
evidence_level: assumptions
---
```

La evidencia son solo suposiciones, así que las reglas del veredicto limitan el resultado a `PIVOT`; el siguiente paso es el experimento más pequeño antes de escribir código. La salida completa está en [`examples/001-business/idea-eval.md`](examples/001-business/idea-eval.md). [`examples/002-repo/`](examples/002-repo/idea.md) muestra el modo `repo`: una funcionalidad respaldada por archivos y un issue, evaluada como `APPROVED` con `evidence_level: partial`.

## Cómo funciona

<p>
  <img src="readme/assets/workflow.svg" width="100%" alt="Flujo: CRITIC (suposición letal), ARCHITECT (MVP y no-objetivos), SCORECARD (veredicto YAML) y el artefacto specs/idea-eval.md. Si CRITIC confirma la suposición letal, se detiene temprano con REJECTED o PIVOT.">
</p>

El camino principal es **CRITIC → ARCHITECT → SCORECARD → artefacto**. CRITIC plantea la suposición letal y hace una pregunta a la vez, como máximo 5 (3 en el pase rápido); si la suposición letal se confirma en la pregunta 1 o 2, se detiene temprano y propone `REJECTED` o `PIVOT`. Una salida temprana igualmente emite el artefacto completo, con las preguntas sin responder como riesgos abiertos. Después ARCHITECT define el MVP mínimo, el experimento más pequeño, el stack con la menor cantidad de piezas nuevas y la lista obligatoria de **lo que NO se va a construir**. SCORECARD escribe el artefacto con el frontmatter YAML; el veredicto sale únicamente del frontmatter y la prosa lo explica.

## Veredictos y evidencia

| `status` | Significado | Siguiente paso típico |
| --- | --- | --- |
| `APPROVED` | Problema creíble, MVP concreto, sin alternativa más simple; requiere `mvp_ready: true` y evidencia `partial` o `validated` | Avanzar a contexto y especificación si la persona responsable decide hacerlo |
| `PIVOT` | El problema puede ser real, pero el enfoque, el alcance o la evidencia son insuficientes; es el veredicto máximo cuando la evidencia son solo suposiciones | Ejecutar el experimento más pequeño y volver a evaluar |
| `REJECTED` | Suposición letal confirmada, ningún problema convincente o una alternativa más simple ya lo cubre | No construir; reabrir solo con nueva evidencia |

`viability_score` (1–10) mide el potencial si las suposiciones se cumplen, no la confianza; `evidence_level` registra la evidencia del mundo real detrás de la evaluación. Las reglas completas están en [`SCORECARD.md`](SCORECARD.md).

- `assumptions`: solo el texto de la idea o una creencia; sin evidencia externa.
- `partial`: alguna señal real (experiencia personal, archivos o issues del repositorio, unos pocos usuarios, gasto observado), con brechas clave pendientes.
- `validated`: evidencia del mundo real fuera de la opinión (entrevistas, uso medido, métricas del repositorio, pago o compromiso).

## Contrato del artefacto

Cada artefacto empieza con exactamente estas claves YAML: `phase` (`-1-idea-eval`), `mode` (`business` | `repo`), `status` (`APPROVED` | `PIVOT` | `REJECTED`), `viability_score` (entero 1–10), `overengineering_risk` (`LOW` | `MEDIUM` | `HIGH`), `mvp_ready` (`true` | `false`) y `evidence_level` (`assumptions` | `partial` | `validated`). La ruta recomendada es `specs/idea-eval.md`.

Reglas de consistencia: `evidence_level: assumptions` solo puede dar `PIVOT` o `REJECTED`; `APPROVED` requiere `mvp_ready: true` y evidencia `partial` o `validated`; un `viability_score` alto nunca anula la evidencia baja.

[`AGENTS.md`](AGENTS.md) define un contrato solo documental para los agentes posteriores: leer solo el frontmatter para el veredicto, tratar un archivo ausente como "sin evaluación", tratar un frontmatter mal formado como no aprobado y nunca editar el veredicto. Nada en este repositorio hace cumplir ese contrato.

## Límites

- **No es investigación de mercado.** No navega la web, no estima el tamaño de mercado ni verifica competidores por defecto.
- **La evidencia es autodeclarada.** `evidence_level` registra lo que la skill o el usuario pudieron mostrar; no es una prueba criptográfica.
- **El veredicto es una recomendación.** La persona responsable (llamada Navigator en los archivos de la skill) toma la decisión y puede anularla con nueva evidencia.
- **Sin compuerta automática.** Los agentes posteriores deben optar por consumirlo; aquí nada impone `APPROVED`, `PIVOT` o `REJECTED`.
- **Los ejemplos son ilustrativos.** Los nombres, repositorios, issues y números de los ejemplos son ficticios.
- **Alpha.** La versión `0.1.0` es la primera entrega; espera pequeños ajustes.

## Antecedentes

| Proyecto | Enfoque | Diferencia de Idea Gatekeeper |
| --- | --- | --- |
| [`idea-validator-claude-skill`](https://github.com/ananyam11/idea-validator-claude-skill) | Skill de Claude que genera un artefacto de análisis de ideas de negocio con 7 pestañas | Agrega el modo `repo` y un artefacto Markdown corto con veredicto YAML en lugar de un artefacto de varias pestañas |
| [`jtbd-idea-validator-agent`](https://github.com/jmanhype/jtbd-idea-validator-agent) / [`AI-Startup-Idea-Validator`](https://github.com/Nikki03-tech/Ai-startup-idea-validator) | Agentes de validación con runtime de Python (por ejemplo, un pipeline de Jobs-to-be-Done o investigación multiagente y recomendaciones de MVP) | Markdown puro; sin runtime, dependencias ni infraestructura |
| [`idea-scout`](https://github.com/Mathews-Tom/idea-scout) | Pipeline de validación con investigación de mercado, análisis competitivo y un informe puntuado con veredicto GO/CAUTION/NO-GO | Una skill ligera, 3–5 preguntas dirigidas, sin investigación automatizada |
| Herramientas de desarrollo guiado por especificaciones, p. ej. [`mcp-server-spec-driven-development`](https://github.com/formulahendry/mcp-server-spec-driven-development) y [Keel Nav](https://github.com/MrErov/keel-nav) | Estructuran el flujo de especificación e implementación antes de programar | Se ejecuta antes de la Fase 0 o de que exista una especificación: decide si la idea merece una especificación; es complementaria, no un reemplazo |

Si necesitas dimensionar un mercado o investigación multiagente, usa una herramienta de investigación. Idea Gatekeeper es para la decisión rápida de seguir / pivotar / no construir.

## Relación con Keel Nav y Poseidon Agent

Idea Gatekeeper es un compañero opcional de pre-evaluación, no una fase del flujo de 5 fases de [Keel Nav](https://github.com/MrErov/keel-nav), y no modifica a Keel Nav ni a [Poseidon Agent](https://github.com/MrErov/poseidon-agent).

- El Goldfish Audit de Keel Nav (Fase 1) revisa una **especificación** contra el repositorio; Idea Gatekeeper revisa una **idea** antes de que exista cualquier especificación.
- Poseidon Agent no lee `specs/idea-eval.md` hoy. El contrato de [`AGENTS.md`](AGENTS.md) está disponible para cualquier agente o flujo que decida consumirlo más adelante.

## Estado y contribuciones

Alpha `0.1.0`. Los cambios se listan en [`CHANGELOG.md`](CHANGELOG.md); las reglas de contribución están en [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Licencia

MIT. Ver [`LICENSE`](LICENSE).
