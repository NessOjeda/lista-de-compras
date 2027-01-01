# Lista de mercado

Aplicación web para organizar las compras de mercado desde el teléfono o el computador, compartir la lista y comparar precios en Barranquilla, Colombia.

**Es un proyecto de uso personal.** Lo hice principalmente para mí y mi hogar. El repositorio es público, pero no es un producto comercial ni tiene soporte, y no está afiliado a ninguna tienda.

## Para qué sirve

- Anotar lo que falta comprar y marcarlo al echarlo al carrito.
- Compartir la misma lista con otras personas.
- Guardar el precio de cada producto por tienda y ver dónde sale más barato.
- Calcular el total estimado en pesos colombianos (COP).
- Dejar un inventario en una hoja de Google.

## Funciones

- Agregar varios productos a la vez, escribiendo o dictando (“dos libras de arroz y una panela”).
- Botones − y + para la cantidad.
- Lista desplegable de tiendas y precio por unidad en cada producto.
- Buscador de precios en las tiendas en línea de Olímpica y D1.
- Productos comprados antes, para volver a pedirlos con un toque.
- Diseño lila, adaptado a teléfono y computador.

## Cómo funciona

| Parte | Qué hace |
|---|---|
| `index.html` en GitHub Pages | La aplicación que se ve |
| Google Apps Script | Guarda y lee la lista, y consulta precios |
| Google Sheets | Pestañas `Datos` (lista) e `Inventario` (resumen legible) |

La lista se protege con una clave que se define en Apps Script. **La clave no debe subirse a este repositorio.** El código de Apps Script se guarda en Google, no aquí.

La aplicación consulta cambios de otras personas cada 10 segundos.

## Problemas resueltos

| Problema | Solución |
|---|---|
| La versión inicial pedía cuenta de Claude | Versión web en GitHub Pages con Google Apps Script |
| El micrófono no funcionaba en el teléfono | En la web se usa el reconocimiento de voz del navegador, con el teclado como alternativa |
| Error `doGet` no encontrada | Pegar el código y publicar una versión nueva |
| Error de Google Drive al abrir el enlace | Probar sin varias cuentas abiertas y dar acceso a cualquier usuario |
| Los productos desaparecían al agregarlos | Se quitó una instrucción sobrante (`later()`) que impedía guardar |
| Editar cada producto era incómodo | Cantidad, tienda y precio en la misma tarjeta |
| El buscador no respondía | La línea del buscador debe ir antes del `return` en `doGet` |

## Limitaciones

- Los precios del buscador son de internet. Pueden diferir del estante o de la ciudad.
- Éxito y Makro no respondieron a la consulta automática; sus precios se anotan a mano.
- Hay que revisar el tamaño y la marca antes de comparar.
- Las tiendas pueden cambiar sus páginas y el buscador dejar de funcionar.

## Ideas para después

- Historial de compras y consumo.
- Precio por kilo o litro.
