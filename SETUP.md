
---

### `SETUP.md`
```markdown
# Instrucciones de instalación — GestionConocimiento

Este documento explica, paso a paso, cómo preparar el proyecto en tu equipo.

## Prerrequisitos
Asegúrate de tener instalado:
- [Node.js](https://nodejs.org/) **v18 o superior** (recomendado v20)
- [Angular CLI](https://angular.io/cli) (instala/actualiza con `npm install -g @angular/cli@latest`)

## Clonar el repositorio
```bash
git clone https://github.com/jeiscar/GestionConocimiento.git
cd GestionConocimiento

## Instalar dependencias

npm install


Ejecutar la aplicación en desarrollo
ng serve

# Opción recomendada (usa la configuración "production" del angular.json):
ng build --configuration production

# Alternativa válida (usa la configuración por defecto del proyecto):
ng build


Información adicional

Uso de la app: ver USAGE.md

Guía de contribución (si aplica): revisa .github/CONTRIBUTING.md en el repositorio