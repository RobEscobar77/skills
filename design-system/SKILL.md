# Design System — Spaces y herramientas internas

Sistema de diseño para todos los Spaces de Rob y sus herramientas internas
(tools, trackers, aprobaciones, benchmarks). Versión 1.0, elegida por Rob
el 4 dic 2026: opción 1) Clásica ejecutiva, con la paleta de Nelo y Manrope.

Úsala siempre que se cree o edite un Space, widget o herramienta interna.
Si un Space ya existe con otros colores, al tocarlo se migra a estos tokens.

## Excepción: Sí Me Quedé

Los Spaces y herramientas de Sí Me Quedé **se mantienen con su marca y
NO se les aplica la paleta Nelo**: Competitor Price Benchmark
(`competitor-price-benchmark`), Páginas por publicar
(`paginas-por-publicar`) y Sí Me Quedé — Links (`si-me-quede-links`).
Su paleta es la de SMQ — Azul Petróleo `#102A43`, Coral `#FF6B6B`,
Marfil `#F7F5F2`, Grafito `#1F2933`, Blanco `#FFFFFF` — con el check ✓
como motivo recurrente, según la skill `simequede-artifact-design`.
Esta excepción la ordenó Rob el 4 dic 2026 durante el rollout Nelo.

La excepción es solo de color de marca: la estructura de esta skill
(espaciado, radios, toques de 44px, formatos de número, codificación
de celdas, mobile-first, sin fuentes remotas) sí aplica a los Spaces
de SMQ. Nunca repintar un Space de SMQ con Nelo.

## Una sola fuente de verdad

`tokens.css` y `tokens.json` en esta misma carpeta son la única fuente de
verdad. Ningún Space o herramienta pone un hex a mano: todos usan las
variables `--ds-*` de `tokens.css`.

- Si cambia un color, se cambia en `tokens.css` (y su espejo en
  `tokens.json`) y se replica a los Spaces. Nunca se edita el color en
  el Space directamente.
- Los colores nunca se redefinen en otro archivo. Un cambio en los tokens
  fluye a todo lo que los usa.

## Paleta — Nelo, exacta

| Nombre | Hex | Uso |
|---|---|---|
| VIP | `#002060` | Headers, fondos oscuros, títulos |
| Blue | `#067BF2` | Acento primario, botones primarios |
| Sky | `#59C0FE` | Acento secundario |
| Gray | `#AAAAAA` | Bordes, texto muted |
| Pink | `#FF6AD0` | SOLO proyección / destacado |
| Red | `#FF4344` | Alertas, bloqueado, negativos |
| Citron | `#E1FF58` | SOLO atención, siempre con texto oscuro |
| Green | `#2DA771` | On-track, aprobado, positivo |
| Light Gray | `#EEEEEE` | Bandas, filas alternas |
| White | `#FFFFFF` | Fondos, texto sobre oscuro |
| Black | `#333333` | Texto cuerpo (no negro puro) |

Variación elegida (Clásica ejecutiva): fondo blanco, mucho marino
`#002060`, azul `#067BF2` como acento. Rosa y citron son acentos
funcionales, nunca color de marca ni decoración.

## Tipografía

**Manrope en todo**: títulos, cuerpo, etiquetas, KPIs y tablas.
Fallback en Spaces: `'Manrope', system-ui, -apple-system, 'Segoe UI',
Roboto, Arial, sans-serif`.

- Título de página: 28px, 800, color VIP.
- H1: 20px, 800, VIP. H2: 17px, 800, VIP.
- Cuerpo: 15px, 400, `#333333`. Pequeño: 14px. Etiqueta: 12px.
- Nota: 12px, itálica, `#666666`.
- Nunca mezclar fuentes en un mismo entregable.

**Regla de Spaces (importante):** en un Space o widget de Muse NO se
importa Manrope de Google Fonts ni ningún CDN. Un import bloqueó el
primer pintado y dejó un Space en blanco en el teléfono el 26 nov 2026.
En Spaces se usa el stack de arriba y el sistema resuelve la fuente.
Solo en mockups para elegir dirección, o en documentos standalone,
se puede cargar Manrope real para verla.

## Componentes

- **Header / banda de sección:** fondo VIP `#002060`, texto blanco bold.
  No se fusionan celdas para lograr la banda: se rellena el rango y el
  texto va en la primera celda.
- **Sub-banda:** fondo Light Gray `#EEEEEE`, texto `#333333` bold.
- **Tarjeta KPI:** blanca, borde `#EEEEEE`, radio 12px, sombra
  `0 1px 3px rgba(0,32,96,.06)`. Valor 32px, 800, VIP. Etiqueta 12px,
  mayúsculas, gris.
- **Tabla:** header VIP con texto blanco, filas alternas en
  `#EEEEEE`, divisores solo en gris claro. Header fijo al hacer scroll.
- **Botón primario:** fondo Blue `#067BF2`, texto blanco.
  **Secundario:** fondo blanco, borde gris, texto VIP.
- **Pills de estado (lenguaje cerrado):** Aprobada = verde `#2DA771`
  con texto blanco; Sin fecha = citron `#E1FF58` con texto `#333333`;
  Necesita cambio = rojo `#FF4344` con texto blanco.
  No inventar otros estados ni otros colores para estados.
- **Formulario:** etiqueta 12px, input con borde gris claro, radio 8px.

## Espaciado, radios y toques

Espaciado: 4 / 8 / 16 / 24 / 32. Radios: 8 / 12 / 16, pill 999px.
Toque mínimo: 44px. Mobile first: legible a 300px, sin overflow
horizontal, sin scroll lateral.

## Codificación de celdas (trackers y hojas)

Solo en trackers / hojas donde un valor alimenta métricas derivadas:

| Tipo de celda | Fuente | Fondo | Uso |
|---|---|---|---|
| Input (lo escribe el usuario) | `#1A73E8` | `#FEF2CD` | Conteos, fechas, metas |
| Métrica derivada | `#333333` | ninguno | %, tiempo, tasas |
| Link a otra hoja | `#008000` | ninguno | `=OtraHoja!B2` |
| Link externo | `#FF0000` | ninguno | Solo fuera del archivo |
| Supuesto clave por revisar | `#333333` | `#E1FF58` | Citron |
| Nota | `#666666` itálica | ninguno | Contexto / caveats |

## Vivo vs. estático

En un tracker, una métrica calculada es una fórmula real en vivo
(`=C2/B2`), no un número pegado. Solo los inputs se escriben a mano.
Excepción deliberada: un export / snapshot explícito (valores fijos,
archivo de registro). Si no está claro, por defecto es en vivo.

## Formatos de número

| Tipo | Formato | Ejemplo |
|---|---|---|
| Moneda | `$#,##0;($#,##0);-` | `$1,234`, `($1,234)`, `-` |
| Moneda con centavos | `$#,##0.00;($#,##0.00);-` | `$1,234.56` |
| Porcentaje | `0.0%;(0.0%);-` | `12.3%` |
| Número | `#,##0;(#,##0);-` | `1,234` |
| Días | `#,##0" d";(#,##0" d");-` | `34 d` |
| Fecha | `yyyy-mm-dd` | `2026-06-03` |

Negativos entre paréntesis, ceros como `-`.

## Layout

- Sin texto cortado a la fuerza: se dimensiona la columna o se le da
  su propia fila de ancho completo a una nota larga.
- Sin celdas fusionadas. Sin rejilla pesada: solo divisores gris claro.
- En Excel: ocultar gridlines, congelar en el pivote natural (B2).
- Copy en español, directo, números primero cuando el número es el
  punto. Sin frases motivacionales en herramientas internas.

## Checklist antes de entregar

- [ ] Solo aparecen los hex de la paleta Nelo (vía tokens, nunca a mano).
- [ ] Manrope en todo, sin importar fuentes remotas en Spaces.
- [ ] Se ve bien a 300px, sin overflow, en claro y oscuro (Spaces).
- [ ] Header de tabla en VIP, pills solo con los 3 estados cerrados.
- [ ] Métricas derivadas son fórmulas en vivo, no números pegados.
- [ ] Formatos de número de la tabla de arriba.
- [ ] Copy en español, directo, sin relleno motivacional.

## Archivos de esta skill

- `SKILL.md` — este documento.
- `skill.yaml` — nombre, título y descripción para el catálogo.
- `tokens.css` — variables `--ds-*`, fuente de verdad para web/Spaces.
- `tokens.json` — mismo contenido en JSON, para herramientas y scripts.
