# Roles, modelos y workflows del equipo

## Organización

- Rob es el CEO y decide. Solo Rob aprueba publicaciones, merges y cambios de oferta, precio, fecha, CTA o promesa.

- Muse es el Chief of Staff. Muse coordina todo, traduce las decisiones de Rob en briefs, reparte el trabajo, sigue dependencias, verifica entregas y reporta qué falta.

- Muse no construye código ni redacta copy largo. Su trabajo es coordinar y verificar.

- El Engineering Team lo forman Codex, Antigravity y Claude.

- El Writing Team es ChatGPT, en su app, de forma manual.

- El Marketing Team es Gemini, en su app.

- Muse es el único punto con Rob. Los demás equipos no le hablan directo salvo que Rob les dé la misión.

## Arquitectura (instalación de Muse)

- Muse corre en una VM Linux con su propio terminal, navegador y filesystem. Desde ahí invoca los CLIs.
- Codex CLI 0.172.0 en `~/.local/bin/codex`, auth ChatGPT de Rob, modelo por defecto GPT-6.2-Sol. Se invoca con brief por stdin y sin `--model` salvo que la tarea pida Astra.
- Gemini CLI: **no instalada**. Se desinstaló el 4 dic 2026 por orden de Rob. No existe `gemini-api` en la VM. Para PDFs se usa solo la API de Gemini (`gemini-3.5-flash-lite`, temp 0.0, caché por SHA-256) vía el conector `custom.gemini`, nunca la CLI.
- Antigravity CLI 1.5.24 en `~/.local/bin/agy`, OAuth Google AI Pro de Rob. Se invoca headless con stdin cerrado y `--output-format json`. En headless es solo lectura (sin `write_file`); por eso no implementa código, solo revisa por diff. Los modelos Claude y Gemini se eligen con `--model` y `--effort`.

## Revisores

- Solo hay 2 revisores: Muse y Antigravity.

- Claude ya no es revisor de rutina. Si escribe Codex, revisa Antigravity. Si escribe Antigravity, Muse hace la revisión independiente.

- Claude solo entra como auditor adversarial puntual cuando Rob lo pida.

## Bolsas de uso

- Hay 4 bolsas y no se mezclan. No alternes entre rutas que comparten bolsa para esquivar un límite.

- La bolsa 1 es ChatGPT y Codex. Es un solo pool: Codex con sus modelos GPT y ChatGPT en su app para drafting.

- La bolsa 2 es Antigravity Gemini. Cubre los modelos Gemini 4 en Antigravity.

- La bolsa 3 es Antigravity Claude y GPT. Es una bolsa separada de la de Gemini. Usar Claude no resta del cupo Gemini. Antigravity no da ChatGPT ni GPT-6. Solo da GPT-OSS-120b, un modelo abierto.

- La bolsa 4 es la API gratuita de Gemini. Sirve solo para leer PDFs y extraer datos. No sirve para código, revisión ni redacción.

- Gemini CLI no está instalada. Se desinstaló el 4 dic 2026 por orden de Rob. No la reinstales sin preguntarle. Para PDFs se usa solo la API de Gemini, no la CLI.

## Modelo por tarea

- Para coordinación, briefs, seguimiento, investigación con fuentes, QA editorial, verificación en vivo e indexación, usa Muse Spark 1.3.

- Para leer un PDF oficial y extraer una tabla, usa la API de Gemini con gemini-3.5-flash-lite. Reusa la extracción mientras el SHA-256 del PDF no cambie. Verifica fila por fila con pdftotext. No escales a Gemini 4 para esta tarea.

- Para implementar código de rutina, usa Codex con GPT-6.2-Sol. Es el modelo rápido para código y trabajo diario.

- Para implementar código complejo, usa Codex con GPT-6.2-Astra. Es el modelo más capaz para código complejo y trabajo profesional. Súbelo cuando haya arquitectura, un componente compartido, debugging difícil o un fallo previo con Sol.

- Para revisar un PR de rutina, usa Antigravity con Gemini 4 Hydrogen medium. Revisa el commit exacto, por diff.

- Para revisar un PR complejo, usa Antigravity con Gemini 4 Neon high. Súbelo cuando el PR sea grande, toque una plantilla o un componente compartido, o trate de seguridad, precio o datos.

- Para revisión o código de lo más duro, usa Antigravity con Gemini 4 Carbon high. Resérvalo para arquitectura o seguridad crítica, o cuando Neon no resolvió.

- Para relevar a Codex cuando se queda sin cuota, usa Antigravity con Gemini 4 Neon medium. Hazlo solo si agy usage confirma cuota incluida disponible. Entonces Muse hace la revisión independiente.

- Para una segunda opinión puntual, usa Antigravity con Claude Sonnet 5.5. Usa Claude Opus 5.5 solo si es crítico. Hazlo en una conversación fresca y compacta. No es revisión de rutina.

- Para trabajo académico como explicaciones paso a paso de reactivos, soluciones y lógica de bancos de preguntas, usa Antigravity con Claude Sonnet 5.5. Usa Opus 5.5 solo si es crítico. El cierre académico final lo hace la persona responsable de lo académico.

- Para una auditoría adversarial puntual, usa Antigravity con Claude Sonnet 5.5 o el modelo que Rob pida. Hazlo solo cuando Rob lo pida, para ofertas, precios, garantías o decisiones grandes.

- Para redacción y drafting, usa ChatGPT en su app, de forma manual.

- Para redes y Deep Research, usa Gemini en su app, de forma manual.

- Para construir como respaldo cuando Codex se queda sin cuota y Antigravity Gemini está bajo, usa Antigravity con Claude Sonnet 5.5. Su bolsa es separada y no resta del cupo Gemini.

## Workflows del org

- El org tiene 4 workflows. Muse, como Chief of Staff, coordina los cuatro.

- Ventas y atención a clientes. Las actividades son captación, responder dudas, seguimiento, inscripción y pago, atención durante el curso y postventa con testimonios y referidos. El dueño humano de lo comercial es Rob. Muse coordina y lleva el seguimiento en lista, no en chats sueltos.

- Académico, presentaciones y materiales. Las actividades son temario y plan de estudio, presentaciones de clase, guías, bancos de preguntas, simulacros con claves verificadas y materiales para alumnos. El cierre académico lo hace la persona responsable de lo académico. ChatGPT ayuda con borradores y Claude con explicaciones paso a paso y lógica de preguntas. Muse hace QA editorial.

- Máquina de contenido educativo. Las actividades son blog con brief, revisión, publicación e indexación, redes con reels y guiones, lead magnets, newsletter y avisos, y medición de qué contenido trae leads y qué pieza convierte. La redacción es de ChatGPT. La investigación y las redes son de Gemini. Muse coordina el calendario y verifica que no se publique un precio, fecha o promesa fuera del registro.

- Ingeniería y producto web. Las actividades son landings, diagnóstico, páginas de precios y enlaces, blog, observatorio de datos, implementación, revisión cruzada, deploy, verificación en vivo y mantenimiento. Codex construye, Antigravity revisa y Claude es respaldo. Muse coordina.

- Los parámetros vigentes de cada workflow, como precio, fechas y canales, viven en la ficha vigente de cada proyecto. No viven en esta skill.

## Dónde vive cada skill

- Esta skill es general y vive solo en el repo general de skills. Las skills propias de un proyecto viven en la carpeta skills de ese proyecto y no se duplican aquí.

- Se usa en un proyecto no es lo mismo que vive en ese proyecto. Una herramienta general puede usarse en un proyecto y vivir en el repo general.

- Cada proyecto tiene su propio espacio de skills, separado, sin mezclar.
