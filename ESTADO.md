# ESTADO de fuerza-en-seco
Actualizado: 13-nov-2026. Contexto: `%USERPROFILE%\agencia-carlos\AGENTS.md`.

## Qué es
**Fuerza en Seco**, una PWA de preparación física en seco para Juan, nadador de pecho (50 y 100 pecho, 50 libre), con miras a los Juegos Deportivos Nacionales del 15-nov-2026. Publicada en https://thecarlos583.github.io/fuerza-en-seco/

## Cómo está hecho y cómo se publica
- HTML, CSS y JS puro, sin build, con tema acuático y animaciones de cada ejercicio en SVG.
- El plan vive en `js/data.js` y las poses en `js/poses.js`. Estructura completa en `README.md`.
- Publicar: subir `VERSION` en `sw.js` y hacer `git push`.

## Estado
- Completa (5-oct-2026): plan por fases hacia la competencia, pesos y discos en kg o lb, agarres, activación con ligas, marcas de natación y progreso.
- Después del 15-nov la competencia ya pasó: el plan habría que reprogramarlo si Juan sigue usándola.

## Archivos de referencia
`AUDITORIA-ANIMACIONES.md`. Prompts en `agencia-carlos\claude\`: `prompt_app_natacion.md`, `prompt_correcciones_natacion.md`, `prompt_agarres.md` y `prompt_activacion_ligas.md`.

- 9-dic (seguridad 71): .gitignore ampliado. Informe: Paginas_webs/docs/seguridad.md.
