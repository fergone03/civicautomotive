# civicautomotive

<!-- reglas-comunes:inicio -->
## Reglas de trabajo comunes

Valen en todos los repos de fergone03. Si chocan con algo de arriba, manda lo de arriba.

- **Versiones vX.Y.** X sube cuando cambia la estructura o la forma de trabajar (rediseño, framework, API incompatible, despliegue) y Y vuelve a 0. Y sube con todo lo demás.
- **Commits** «vX.Y — Título corto», con un cuerpo de líneas «- archivo: qué se hizo».
- **HISTORIAL.md** en la raíz: una entrada Qué/Dónde/Cómo antes de cada commit, lo más reciente arriba.
- **Ramas.** Se trabaja en `staging`. Tras comprobar, `git merge --ff-only staging` en la rama principal y push de las dos.
- **Sin GitHub Actions**, salvo para compilar apps de Apple. Las pruebas se hacen en local y el despliegue con scripts locales (ssh, rsync, docker).
- **Asistentes de IA:** caveman (respuestas breves) y ponytail (el menor cambio que cumpla, con su comprobación) activos desde el primer mensaje.
- **Nota de parche tras cada commit que se despliega**, en cada repo afectado:
  - Apps de Tándem: entrada en `secretaria-tandem/portal-tandem/dist/novedades.php` (se ve en las notas de versión de Tándem). Sin lenguaje técnico: el título dice qué añade y el texto cómo funciona para quien lo usa.
  - Resto: regenerar las notas de consultorialocal.es/misproyectos desde el repo `ctl` con `python scripts/misproyectos/versiones.py misproyectos/index.html ../../secretaria-tandem/portal-tandem/dist/novedades.php` y publicarlas.
<!-- reglas-comunes:fin -->
