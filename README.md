# Validaciones de los pull requests

Un mismo control para los PR de todos mis repos. Lo hacen dos piezas:

1. **El workflow reutilizable** (`.github/workflows/validaciones-reutilizable.yml`): revisa cada PR y deja un solo check final, `validaciones / Resultado`.
2. **La regla de rama** (`regla-rama-main.json`): hace que `main` solo cambie por PR y solo si ese check pasó.

## Qué revisa

| Revisión | Qué frena el PR | Dónde |
|---|---|---|
| Título y descripción | Título de menos de 10 letras, genérico ("Update", "fix", "WIP") o con "no mergear"; descripción vacía | Todos |
| Tamaño | Solo avisa desde 600 líneas cambiadas (sin lockfiles). Con `tamano-maximo` puede frenar | Todos |
| Archivos peligrosos | `.env`, `.dev.vars`, claves `.pem`/`.key`, archivos de más de 5 MB, marcas de conflicto sin resolver | Todos |
| Secretos | Claves, tokens o contraseñas en los commits nuevos (gitleaks) | Todos |
| Node | Instala con el lockfile, audita dependencias (nivel `high`), corre los scripts `lint`, `typecheck`, `test` y `build` que existan, y `tsc --noEmit` si es TypeScript sin script de tipos | Repos con `package.json` (raíz o un nivel abajo) |
| Python | Audita dependencias (pip-audit), ruff (completo si el repo lo configura, si no solo errores graves) y pytest si hay pruebas | Repos con `pyproject.toml` o `requirements.txt` |
| CodeQL y dependencias nuevas | Fallas de seguridad en el código y dependencias vulnerables agregadas en el PR | Solo repos públicos: en privados GitHub los cobra aparte |
| SonarQube | Quality gate de SonarQube Cloud | Solo si el repo lo pide con `sonar: true` |

Usa las herramientas que cada proyecto ya declara: no agrega reglas de estilo nuevas a repos que no las tienen.

## Sumarlo a un repo

Copiar `ejemplo-validaciones.yml` como `.github/workflows/validaciones.yml` en el repo y completar lo de `with:` si hace falta.

Este repo es privado, así que tiene que tener activado Settings → Actions → General → Access → "Accessible from repositories owned by the user". Si no, los otros repos no lo pueden llamar.

Cada cambio en este repo se publica moviendo la etiqueta `v1` (o creando `v2` si rompe algo):

```sh
git tag -f v1 && git push -f origin v1
```

## SonarQube

SonarQube Cloud se puede usar de dos maneras, y en un mismo repo no van juntas:

- **Análisis automático** (la app de SonarCloud en GitHub, sin archivos en el repo). Es lo que usa Energym. Ahí va `sonar: false` y el check de SonarCloud (normalmente "SonarCloud Code Analysis") se suma aparte en la regla de rama.
- **Desde el workflow** (`sonar: true`). Sirve para repos que ya tienen un `sonar-project.properties` o un paso de Sonar en su CI, o para pasar a este método. Antes hay que apagar el análisis automático en SonarCloud (Administration → Analysis Method), cargar el secreto `SONAR_TOKEN` en el repo y llamar al workflow con `secrets: inherit`. El job espera el quality gate y frena el PR si no pasa.

Si un repo ya tenía su propio workflow de Sonar, conviene borrarlo al pasar a `sonar: true` para que no analice dos veces.

## La regla de rama

Una cuenta personal de GitHub no tiene reglas para todos los repos a la vez (eso es solo para organizaciones), así que va **una regla por repo**. La de `regla-rama-main.json`:

- No se puede subir directo a `main`: todo entra por PR.
- El check `validaciones / Resultado` tiene que pasar, con la rama al día con `main`.
- Las conversaciones del PR tienen que estar resueltas.
- No se puede borrar `main` ni reescribir su historia (force-push).
- No pide aprobaciones: GitHub no deja aprobar tus propios PR. Si se suma alguien, subir `required_approving_review_count` a 1.

**Ojo con el plan:** en el plan gratis de GitHub las reglas de rama solo se aplican en repos **públicos**. En los privados hace falta GitHub Pro. Sin eso, el workflow igual corre y marca el PR en rojo, pero no impide mergear.

Para cargarla: Settings → Rules → Rulesets → New ruleset → Import a ruleset, y elegir el JSON. O desde la terminal:

```sh
gh api -X POST repos/Facundo-Gauna/NOMBRE-DEL-REPO/rulesets --input regla-rama-main.json
```

## Costo

En repos privados cada corrida usa minutos de GitHub Actions (el plan gratis trae 2.000 por mes); una corrida tarda unos pocos minutos. En repos públicos es gratis.
