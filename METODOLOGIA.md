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

## 🧱 Descripción visual (Mermaid)

```mermaid
graph TD
  A[Feature/*] -->|Merge --no-ff| B[Develop]
  B -->|Integración + Pruebas E2E| C[QA]
  C -->|Release + Tag vX.Y.Z| D[Main]
  D -->|Hotfix| E[Hotfix/*]
  E -->|Merge a Develop| B
  E -->|Merge a Main| D



