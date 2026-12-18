# Feature: web-redesign

Redesign jesusjbriceno.dev away from the pixel-art "cracktro void" look towards a readable, intuitive personal site, and add a personal projects section.
Flow: design directions (design/web-redesign/) → user picks one → implement in static/ (no build step, ES/EN, existing contact form).

## Specs

- S1 Readability and intuitiveness: "quería algo estilo retro, pixelart, etc, pero es muy poco legible, no me termina de convencer" / "Vamos a replantearla para hacerla más intuitiva, legible"
- S2 Projects section: "agregar un apartado de proyectos personales en los que vayamos incluyendo:"
  - "miamigoinvisible.es"
  - "caminodeclase.es"
  - "universo-invisible.es (pendiente de publicar, te lanzará un 502)"
- S3 Repo-linked projects: "y otros que tengo que decidir aún o que están en desarrollo y que será mejor enlazar a sus repos de GitHub, de momento tenemos:"
  - "CAD Viewer - https://github.com/jesusjbriceno/cad-viewer"
  - "RAG API - https://github.com/jesusjbriceno/rag-api"
  - "Invisible Engine - https://github.com/jesusjbriceno/invisible-engine"
- S4 Existing constraints kept (PRODUCT.md): static HTML/CSS, bilingual ES/EN, no trackers/cookies/external scripts, no invented content; existing contact form (n8n webhook) keeps working.

## Tasks

- T1 [S1-S4] Design directions in design/web-redesign/ (3 artboards) — route: inline — commit: see git log (docs(design))
- T2 [S1] User picks a direction — route: human decision — commit: n/a
- T3 [S1-S4] Implement chosen direction in static/ (projects section, ES/EN, contact form) — route: inline — commit: pending
- T4 [S1-S4] Update DESIGN.md and PRODUCT.md to the new system and project list — route: inline — commit: pending
- T5 [S1-S4] Verify in browser (desktop/mobile, contrast, language switch, form, links) — route: inline — commit: n/a

## Log

- L1 (user, verbatim): "Esta es mi web personal y la verdad, quería algo estilo retro, pixelart, etc, pero es muy poco legible, no me termina de convencer. La publiqué para tener algo, pero no, no es lo que quiero.
Vamos a replantearla para hacerla más intuitiva, legible y a agregar un apartado de proyectos personales en los que vayamos incluyendo:
- miamigoinvisible.es
- caminodeclase.es
- universo-invisible.es (pendiente de publicar, te lanzará un 502)
y otros que tengo que decidir aún o que están en desarrollo y que será mejor enlazar a sus repos de GitHub, de momento tenemos:
- CAD Viewer - https://github.com/jesusjbriceno/cad-viewer
- RAG API - https://github.com/jesusjbriceno/rag-api
- Invisible Engine - https://github.com/jesusjbriceno/invisible-engine"
- L2 Decision: design system sync of static/css/void.css skipped on purpose — S1 rejects that system; artboards must not be bound to its tokens.
- L3 T1: design/web-redesign/ with 01-editorial-claro, 02-oscuro-tecnico, 03-dos-columnas (ES/EN toggle, real project copy from sites/READMEs, contrast >= 4.99:1 checked, headless screenshots 1440/390). universo-invisible.es returned 521 at research time: shown as "Próximamente" without link. User offered an avatar photo: slot with "JB" initials in 02 and 03.
- L4 Slice note: commit 684d249 is ~750 lines of throwaway design artboards (three alternative prototypes), not production code; it stays one slice and can be dropped from the PR once a direction is chosen.
- L5 (user decision): direction "02 · Oscuro técnico" (design/web-redesign/02-oscuro-tecnico.html, chosen; 01 and 03 are alternatives). Avatar: "De momento las iniciales «JB»" (photo may come later).
