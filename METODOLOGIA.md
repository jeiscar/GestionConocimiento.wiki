# ⚙️ Metodología

Este proyecto implementa un **modelo de desarrollo colaborativo y controlado**, basado en las mejores prácticas de **GitFlow**, **QA automatizado**, **versionado semántico (SemVer)** y **gobernanza de PRs mediante OPA (Open Policy Agent)**.

Su objetivo principal es garantizar **transparencia, calidad y trazabilidad** en la evolución del código.

---

## 🌿 Estructura de Ramas

| Rama | Color | Propósito |
|------|--------|------------|
| `main` | 🟩 Verde | Versión estable / Producción |
| `develop` | 🟧 Naranja | Integración de funcionalidades |
| `qa` | 🟨 Amarillo | Validación funcional / Aceptación |
| `feature/*` | 🟦 Azul | Una por cada nueva funcionalidad |
| `hotfix/*` | 🟪 Morado | Corrección crítica en producción |

# Pasos principales:

* Feature → Develop: integración de nuevas funcionalidades (merge --no-ff).

* Develop → QA: pruebas de integración y E2E.

* QA → Main: release con etiquetado de versión (tag vX.Y.Z).

* Hotfix desde main: corrección urgente, merge a main y develop.


# ✍️ Convenciones de Commits

<!--StartFragment--><html><head></head><body>
Tipo | Descripción
-- | --
feat: | Nueva funcionalidad
fix: | Corrección de error
docs: | Cambios en documentación
refactor: | Mejora del código sin cambiar funcionalidad
perf: | Optimización de rendimiento
build: | Cambios en la configuración de compilación o dependencias
ci: | Cambios en la configuración de CI/CD
style: | Cambios de formato o estilo (espacios, comas, etc.)
test: | Añadir o modificar pruebas


# 🧩 Versionado Semántico

El proyecto sigue las reglas del versersionado semántico permitiendo identificar el impacto de cada versión.



<!--StartFragment--><html><head></head><body>
Tipo | Descripción | Ejemplo
-- | -- | --
MAJOR | Cambios incompatibles | v2.0.0
MINOR | Funcionalidades nuevas (compatibles) | v1.1.0
PATCH | Correcciones menores o de bugs | v1.0.1

</body></html><!--EndFragment-->

# 🧠 Gobernanza de Pull Requests (PRs) con OPA

Las políticas de control de calidad se definen en código mediante Rego (policy/pr.rego).
Durante el pipeline, OPA evalúa criterios como:

Etiquetas (labels) correctas.

Estado de pruebas (tests OK).

Aprobaciones requeridas (según la rama).

<!--StartFragment--><html><head></head><body>
Flujo | Condiciones
-- | --
dev → qa | label: ready-for-qa, tests OK, ≥2 aprobaciones
qa → main | label: qa-approved, tests OK, ≥1 aprobación

</body></html><!--EndFragment-->

⚠️ Si no cumple la política OPA, el merge se bloquea automáticamente, garantizando estándares uniformes y evitando fusiones prematuras.

🚀 CI/CD por Rama

<!--StartFragment--><html><head></head><body>
Rama | Acciones automáticas
-- | --
develop | Build + Unit tests + Lint
qa | Build + Integration / E2E + Artefacto
main | Build + Full tests + Release + Tag

</body></html><!--EndFragment-->

 Protecciones activas:

> branch protection rules

> status checks obligatorios

# 🧱 Procedimientos Operativos

🔧 1. Desarrollo de nuevas funcionalidades

Procedimientos Operativos
git checkout develop
git checkout -b feature/<slug>

# Desarrollo y pruebas...

git checkout develop
git merge --no-ff feature/<slug>
git branch -d feature/<slug>

# Desarrollo y pruebas...

git checkout develop
git merge --no-ff feature/<slug>
git branch -d feature/<slug>

🧪 2. Preparar ambiente QA

git checkout develop && git pull
git checkout qa || git checkout -b qa
git merge --no-ff develop
git push origin qa

📦 3. Publicar en Main (Release + Tag)

git checkout main
git merge --no-ff qa
git tag -a vX.Y.Z -m "Versión estable"
git push origin main --tags

🩹 4. Hotfix en producción

git checkout main
git checkout -b hotfix/vX.Y.Z+1

# Corregir el error...

git checkout main && git merge --no-ff hotfix/...
git checkout develop && git merge --no-ff hotfix/...

## 🧱 Descripción visual (Mermaid)

```mermaid
graph TD
  A[Feature/*] -->|Merge --no-ff| B[Develop]
  B -->|Integración + Pruebas E2E| C[QA]
  C -->|Release + Tag vX.Y.Z| D[Main]
  D -->|Hotfix| E[Hotfix/*]
  E -->|Merge a Develop| B
  E -->|Merge a Main| D

#########################

# 🧭 Recomendaciones y Gestión de Riesgos
* Activar protecciones de rama en main, qa y develop.

* Exigir status checks y aprobaciones mínimas antes del merge.

* Mantener develop y main sincronizadas tras cada release/hotfix.

* Automatizar el versionado, tagging y notas de release.

* Enfocar las revisiones de código en:

* Seguridad

* Mantenibilidad

* Cobertura de tests

# 📘 Resultado esperado:

Una metodología de desarrollo robusta, auditable y colaborativa, que garantiza entregas seguras, controladas y alineadas con estándares de calidad profesional.
