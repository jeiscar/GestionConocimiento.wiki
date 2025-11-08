# Arquitectura de GestionConocimiento

## Resumen
Aplicación **Angular** con componentes desacoplados y un servicio central para acceder a la API de criptomonedas. Se prioriza simplicidad, mantenibilidad y una navegación clara entre **lista** → **detalle**.

## Estructura general del proyecto
```
src/
├─ app/
│ ├─ components/
│ │ ├─ data-table/ # Lista y filtro de criptomonedas
│ │ └─ detalle/ # Vista de detalle por símbolo
│ ├─ services/
│ │ └─ data.service.ts # Peticiones HTTP y estado (símbolo seleccionado)
│ ├─ app.routes.ts # Definición de rutas
│ └─ app.component.{ts,html,css}
├─ assets/
└─ main.ts
```


## Flujo de datos (simplificado)
1. **DataService** realiza peticiones HTTP a la API.
2. **DataTableComponent** muestra el listado y permite filtrar.
3. Al seleccionar una fila, se navega a `/detalle/:symbol`.
4. **DetalleMonedaComponent** lee `:symbol` y carga datos específicos.

## Decisiones de diseño
1. **Componentización**: cada vista (tabla, detalle) contiene su `.ts`, `.html`, `.css`.
2. **Servicio único de datos** (`DataService`): centraliza HTTP y un estado ligero (p. ej. símbolo seleccionado).
3. **RxJS + AsyncPipe**: manejo reactivo de datos; menos `subscribe/unsubscribe` manual.
4. **Routing**: rutas declarativas en `app.routes.ts`; parámetro `:symbol` para la vista de detalle.
5. **Estilos por componente**: evita fugas de estilos.
6. **Estados de carga/error**: se reflejan en la UI con mensajes simples.
7. **Pruebas**: `*.spec.ts` en servicios/componentes clave.

## Posibles extensiones
- **Caché** con `shareReplay` en el servicio.
- **Paginación/sorting** en la tabla.
- **Guards/Resolvers** si el detalle requiere pre-carga o validación.
- **i18n** si se necesita internacionalizar.

## Archivos de configuración relevantes
- `angular.json` — configuración de build/serve.
- `tsconfig*.json` — opciones de TypeScript.
- `package.json` — scripts y dependencias.

Consulta también **ROUTES.md** para el detalle de navegación.
