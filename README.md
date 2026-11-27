# Colección Bruno modular de FashionStyle

Esta colección está organizada por módulos funcionales para que cada grupo de endpoints aparezca separado en Bruno. La raíz contiene `bruno.json`, que permite que Bruno reconozca correctamente la colección.

## Carpetas

00 Autenticación, 01 Usuarios, 02 Roles, 03 Categorías, 04 Catálogos, 05 Productos, 06 Variantes e Imágenes, 07 Inventario, 08 Ventas, 09 Clientes, 10 Pedidos, 11 Carrito, 12 Promociones, 13 Proveedores, 14 Materias Primas, 15 Unidades de Medida, 16 Fórmulas de Producción, 17 Auditorías y 18 Pruebas de Seguridad.

## Importación

Descomprima el ZIP. En Bruno seleccione `+` > `Import Collection` > `Bruno Collection` y elija la carpeta `Jhonatan_FashionStyle_Bruno_Modular`, donde se encuentran directamente `bruno.json` y `collection.bru`. No seleccione Postman Data Dump.

## Entorno

Seleccione el entorno `local`, ejecute los Login y configure los tokens. La URL es `http://127.0.0.1:8000/api`. Los endpoints de inventario y venta utilizan `variante_id`; los endpoints de carrito y detalle de pedido conservan `producto_variante_id` por el esquema actual del proyecto.
