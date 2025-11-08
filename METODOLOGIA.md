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

### 🔹 Pasos principales:
1. **Feature → Develop:** integración de nuevas funcionalidades (`merge --no-ff`).
2. **Develop → QA:** pruebas de integración y validación E2E.
3. **QA → Main:** release con etiquetado (`tag vX.Y.Z`).
4. **Hotfix:** corrección crítica desde main, merge hacia main y develop.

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



