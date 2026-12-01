# Tienda Don Pedro

Sistema de gestión de archivos planos para el control de inventario, clientes, créditos y domicilios de la **Tienda Don Pedro**.

## ¿Qué vende Don Pedro?

Ofrecemos productos esenciales de la canasta familiar al detal:
* Lácteos (Leche 1L)
* Panadería (Pan tajado)
* Huevos, café, panela y granos (Arroz)

## Estructura del proyecto

| Ruta | Descripción |
| :--- | :--- |
| `README.md` | Documentación principal del repositorio y resumen de cambios. |
| `datos/productos.txt` | Catálogo de productos disponibles con sus precios actualizados. |
| `datos/clientes.txt` | Registro de clientes y direcciones de entrega. |
| `datos/fiado.txt` | Control de cuentas por cobrar (fiado) de clientes. |
| `datos/descuentos.txt` | Listado de clientes frecuentes con porcentajes de descuento. |
| `datos/domicilios.txt` | Tarifas de envío por barrio. |

## Cambios realizados en el proyecto

1. **Catálogo y precios:** Se agregó el arroz al inventario, se actualizaron los precios de la leche y el pan, y se aplicó una oferta en el café tras resolver conflictos de ramas.
2. **Gestión de clientes:** Se incorporaron nuevos clientes, un registro de fiado y una lista de descuentos para clientes frecuentes.
3. **Logística de entregas:** Se creó el tarifario de domicilios por barrio en rama remota y se integró a `main`.
4. **Control de archivos:** Se creó y posteriormente eliminó el archivo temporal de pedidos mediante `git rm`.