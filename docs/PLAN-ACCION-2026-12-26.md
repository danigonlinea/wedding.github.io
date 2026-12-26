# Plan de acción — wedding-app (2026-12-26)

## Estado

- Evento: boda Sandra y Pablo, **2024-10-12** (`src/components/invitation/weddingLastMessage.vue`).
  Cerrada hace ~26 meses: la web ya solo cumple función de recuerdo.
- Dominio: `bodasandraypablo.com` y `www.bodasandraypablo.com` **no resuelven en DNS**
  (curl: "Could not resolve host"). El sitio no es accesible.
- GitHub Pages: repo canónico `danigonlinea/wedding.github.io` (redirección desde `wedding-app`),
  `build_type: legacy`, `source: gh-pages`, `cname: www.bodasandraypablo.com`, `https_enforced: false`.
  El fichero `CNAME` de `gh-pages` y `og:url` dicen `bodasandraypablo.com` (discrepancia www vs apex).
- `gh-pages` se desplegó por última vez el 2026-07-19 (main@821d78a). Desde entonces en `main` solo
  hay cambios de lint/Node: el artefacto publicado no difiere funcionalmente.
- Verificado con Node 26.13.1 (`nvm use`) + `yarn install --immutable`: `yarn build` OK (1,13 s,
  dist ~357 kB JS / 124 kB CSS gzip), `yarn lint` 0 errores / 5 warnings antes de este PR.
- GitHub Issues está **deshabilitado** en el repo; no hay cola de tickets.

## Recomendación

**Congelar** (no archivar aún si se quiere conservar la opción de reabrir el dominio):
el evento pasó y el dominio está caído. No invertir en features ni rediseños.
Si se quiere archivar: `gh repo edit danigonlinea/wedding.github.io --archived=true`
(deja el código en solo lectura; reversible). Decisión del owner.

## Hecho en este PR (seguro y reversible)

- [x] `yarn lint` 5 warnings → 0 (props tipadas en `src/components/ui/weddingTextarea.vue`).
- [x] `package.json`: script `deploy` sin doble build (ya lo hace `predeploy`) y `--cname`
  alineado con `CNAME`/`og:url` (`bodasandraypablo.com`, antes `www.`).
- [x] `.gitignore`: ignorar `.yarn/install-state.gz` (estaba trackeado y se ensuciaba en cada install).
- [x] `docs/agents/issue-tracker.md`: aviso de que Issues está deshabilitado y repo congelado.
- [x] Integrado `docs/` (3 ficheros de `docs/agents/`) en este commit.

## Por revisar (owner)

- [ ] `AGENTS.md` (untracked, protegido para agentes): dice "Vite + vanilla JS" y `npm run ...`;
  la realidad es **Vue 3 + Yarn 4 + Node 26.13.1 (`.nvmrc`)** y el tracker está deshabilitado.
  Corregir y commitear, o borrar si no se usa. No se ha tocado.
- [ ] Coherencia de dominio: poner el `cname` de Pages en apex (o cambiar `CNAME`/`og:url` a `www`)
  y decidir si se renueva DNS/HTTPS. Sin DNS, Pages no sirve nada.
- [ ] `.github/workflows/deploy.yml` (workflow_dispatch + `deploy-pages`) no encaja con Pages
  configurado en rama `gh-pages` (`legacy`): fallaría si se lanza. Borrar o migrar a Actions.

## Por implementar (solo si se reabre)

- [ ] `index.html` deja `%VITE_GA_MEASUREMENT_ID%` literal en `dist/index.html` (sin `.env`);
  quitar el snippet de GA o condicionarlo.
- [ ] Sin `.env` (gitignored) el formulario RSVP/Firebase queda inerte en builds locales/CI.
- [ ] `src/components/invitation/weddingScheduleOld.vue` sin usar; assets pesados (4 MP3 ~20 MB).

## Bloqueos humanos

- Renovación del dominio (registrador) y `cname` de Pages: requiere decisión/credenciales del owner.
- `AGENTS.md` protegido: la corrección debe aplicarla el owner.
