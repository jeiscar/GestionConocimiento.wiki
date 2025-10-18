# Instrucciones de uso — GestionConocimiento

## Resumen
**GestionConocimiento** es una aplicación Angular para consultar y buscar criptomonedas, mostrando precios y datos de mercado en tiempo real (vía API pública). Aquí encontrarás cómo navegar e interactuar con la app.

## Inicio rápido
1. **Inicia la aplicación**  
   Tras seguir la instalación de `SETUP.md`, ejecuta:
   ```bash
   ng serve
Abre el navegador en http://localhost:4200.

Página de inicio (tabla)
Verás una tabla de criptomonedas. Cada fila representa una cripto e incluye:

Icono

Nombre

Símbolo

Precio actual

Variación de precio (24h)

Búsqueda de criptomonedas

Usa el campo de búsqueda en la parte superior para filtrar por nombre o símbolo. La tabla se actualiza en tiempo real a medida que escribes.

Ver detalles de una criptomoneda

Haz clic en cualquier fila de la tabla para ir a la página de detalle de esa cripto.

Página de detalle

La vista de detalle muestra, entre otros:

Nombre y símbolo

Precio actual

Capitalización de mercado

Volumen total

Porcentaje de cambio (24h)

Puedes volver a la página inicial haciendo clic en el botón de volver (p. ej. “Pág. ant.”) o usando la navegación del navegador.

Características adicionales

Interfaz responsiva y fácil de usar.

Datos obtenidos de una API pública (p. ej. CoinGecko), para información actualizada.

Conclusión

La aplicación ofrece una forma simple y eficaz de consultar y explorar datos de criptomonedas. Para más detalles sobre arquitectura y rutas, revisa ARCHITECTURE.md y ROUTES.md.