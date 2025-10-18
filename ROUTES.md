# Rutas de la aplicación

## Vista general
1. **Inicio**
   - **Path:** `/`
   - **Componente:** `DataTableComponent`
   - **Descripción:** Tabla de criptomonedas con filtro por nombre/símbolo.

2. **Detalle**
   - **Path:** `/detalle/:symbol`
   - **Componente:** `DetalleMonedaComponent`
   - **Descripción:** Información detallada de la criptomoneda seleccionada (parámetro `:symbol`).

## Configuración (src/app/app.routes.ts)
```ts
import { Routes } from '@angular/router';
import { DataTableComponent } from './components/data-table/data-table.component';
import { DetalleMonedaComponent } from './components/detalle/detalle.component';

export const routes: Routes = [
  { path: '', component: DataTableComponent },
  { path: 'detalle/:symbol', component: DetalleMonedaComponent },
];
