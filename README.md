#index

- **roles-y-modelos** — Roles y organización (Muse Chief of Staff, Engineering, Writing, Marketing), modelos por tarea, bolsas de uso y workflows. `roles-y-modelos/SKILL.md`
  - Codex (ChatGPT): código. Gemini API (`gemini-3.5-flash-lite`): extracción de PDFs. Antigravity: revisión de PR y relevo de Codex. Claude: constructor de respaldo y especialista académico.
  - Gemini CLI **no está instalada** (desinstalada 4 dic 2026, no reinstalar sin preguntar a Rob).

### Diseño

- **design-system** — Design system para todos los Spaces y herramientas internas de Rob: paleta Nelo (VIP `#002060`, Blue `#067BF2`), Manrope, tokens como única fuente de verdad (`tokens.css` / `tokens.json`), codificación de celdas, formatos de número y checklist de entrega. Opción elegida 4 dic 2026: 1) Clásica ejecutiva. `design-system/SKILL.md`

### Redacción

- **redactar** — Crear y revisar contenido público: definir el encargo, trabajar con referencias, redactar según el formato, revisar y entregar. Mismas reglas que la versión de Sí Me Quedé, sin mención a SMQ. `redactar/SKILL.md`

### Ingeniería

- **code-review** — Revisión en dos ejes, Standards y Spec, en paralelo y sin mezclarlos. Standards: AGENTS.md y skills del repo, más los code smells de Fowler. Spec: ticket de Linear SIM-* o brief. Adaptada de mattpocock/skills (MIT), 4 dic 2026. `code-review/SKILL.md`
- **diagnosing-bugs** — Bucle de diagnóstico para bugs difíciles y regresiones de rendimiento: primero un feedback loop ajustado que se ponga en rojo, luego reproducir y minimizar, 3–5 hipótesis falsables, instrumentar una variable a la vez, fix con test de regresión y limpieza. De mattpocock/skills (MIT), 4 dic 2026. `diagnosing-bugs/SKILL.md`
- **prototype** — Prototipo desechable para responder una pregunta de diseño: demo HTML de un solo archivo para lógica/modelo de estados (`LOGIC.md`), o 3 variantes de UI en la misma ruta con `?variant=` (`UI.md`). Nunca se fusiona a main. De mattpocock/skills (MIT), 4 dic 2026. `prototype/SKILL.md`

### Productividad y aprendizaje

- **handoff** — Compactar la conversación en un documento de handoff para que otro agente la retome, guardado en el temp del sistema, con sección de skills sugeridas. Redacta secretos. De mattpocock/skills (MIT), 4 dic 2026. `handoff/SKILL.md`
- **teach** — Enseñar un tema en varias sesiones: misión, recursos, lecciones HTML, registros de aprendizaje y glosario. De mattpocock/skills (MIT), 4 dic 2026. `teach/SKILL.md`
