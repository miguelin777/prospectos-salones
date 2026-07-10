# Prospectos · Salones de eventos del Bajío

Panel de prospección para venderles sitios web a **salones, haciendas y jardines de eventos**
del Bajío. Mismo formato que el panel de agencias.

- **506 prospectos reales** (75 haciendas · 224 jardines · 207 salones), recopilados por 16 agentes
  por ciudad. **392 sin sitio web** = los mejores leads.
- **33 ciudades:** Celaya, Cortazar, Salamanca, Irapuato, León, Guanajuato, San Miguel de Allende,
  Salvatierra, Valle de Santiago, Querétaro, San Juan del Río, SLP, Aguascalientes, Morelia,
  Guadalajara y más.

## Uso

Abre `index.html`. Funciones: filtros por tipo (hacienda/jardín/salón), ciudad, sin-web,
con-WhatsApp/FB/IG; buscador; contadores; botones directos (WhatsApp con mensaje de venta editable
que mete `{nombre}`, Facebook, Instagram, Maps); "marcar como listo" (se guarda en tu navegador);
"ver fuente" por tarjeta.

## Actualizar

Edita `data.js`:
```js
window.PROSPECTOS = [{ nombre, tipo, ciudad, direccion, telefono, whatsapp,
                       facebook, instagram, web, maps, rating, seguidores, fuente }]
```
`tipo` = `hacienda` | `jardin` | `salon`. Si un prospecto tiene `web`, se marca "Tiene web"
(peor lead). Orden actual: sin-web primero, luego por # de seguidores.

> Datos de fuentes públicas (Google Maps, Facebook, Instagram, directorios). Verifica antes de
> contactar; algunos datos cambian.
