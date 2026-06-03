# Templates SPDD

Estos archivos **NO son docs activos** — son templates para arrancar specs nuevos en este repo.

## Cómo usar

1. Decidir si el trabajo amerita SPDD (ver `../../SPDD.md` §1).
2. Copiar los 3 templates al directorio del feature:

   ```bash
   cp templates/spdd/*.template.md <subproyecto>/specs/<feature-kebab>/
   ```

3. Renombrar quitando el sufijo `.template`:

   ```bash
   cd <subproyecto>/specs/<feature-kebab>/
   for f in *.template.md; do mv "$f" "${f%.template.md}.md"; done
   ```

4. Reemplazar placeholders `<topic>`, `<YYYY-MM-DD>`, `<subproyecto>`.
5. Llenar `requirements.md` primero. NO avanzar a `design.md` sin aprobación.

## Reglas completas

Ver `repo-FacundoG97/SPDD.md`.
