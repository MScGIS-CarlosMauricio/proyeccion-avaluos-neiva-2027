# Avalúos catastrales de Neiva: proyección 2027

Tablero interactivo con la proyección del reajuste anual de los avalúos catastrales (3 % por defecto) y el posible recaudo del impuesto predial y los conceptos que se cobran con él, por zona y sector.

**Ver el tablero:** https://mscgis-carlosmauricio.github.io/proyeccion-avaluos-neiva-2027/

- Es una proyección de trabajo, no una cifra oficial. El porcentaje de 2027 es un supuesto.
- Las cifras son solo totales, sin nombres ni documentos, y el mapa no muestra avalúos por predio. Los grupos con menos de 10 predios están unidos.
- `index.html` es la página, `datos.js` los totales y `capas.js` los sectores, las veredas y el perímetro urbano simplificados.
- El mapa consulta los terrenos en el [Geoportal catastral de Neiva](https://visor-catastral-neiva.vercel.app/). Fondos: OpenStreetMap y Esri. Usa OpenLayers (`ol.js`, licencia BSD).
