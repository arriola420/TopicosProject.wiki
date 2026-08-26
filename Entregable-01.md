# Entrega 1: Núcleo de negocio y API

## 1. Cómo ejecutar el proyecto

```shell
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

La API queda disponible en `http://127.0.0.1:8000/api/`. Para las pruebas automatizadas:

```shell
python manage.py test
```

El proyecto usa autenticación de sesión de Django. Se puede crear un usuario desde `/admin/` y asociarlo a un `Cliente`.

## 2. Estructura de carpetas

- `core/models.py`: entidades persistentes del marketplace y sus relaciones.
- `core/domain/orden_builder.py`: Builder de la entidad compleja `Orden`.
- `core/services.py`: casos de uso; resuelve IDs, coordina el Builder, pagos, cancelaciones y consultas.
- `core/infra/notificador_factory.py`: Factory de notificaciones Mock/Email.
- `core/serializers.py`: contratos de entrada y salida JSON.
- `core/views.py`: APIViews; reciben HTTP, validan el serializer y traducen resultados a respuestas HTTP.
- `core/urls.py`: rutas de la API.
- `core/tests.py`: pruebas unitarias y de integración.

Esta separación permite cambiar Django REST Framework o el mecanismo de notificación sin reescribir el núcleo del caso de uso.

Los modelos se mantienen como representaciones persistentes: contienen campos,
relaciones, opciones y métodos `__str__`. Las reglas operativas fueron extraídas
a los servicios para cumplir la restricción de no colocar lógica de negocio en
`models.py`. `OrdenBuilder` concentra únicamente la construcción transaccional
de la orden y sus validaciones de dominio.

## 3. Flujo principal: creación de una orden

```mermaid
sequenceDiagram
    actor Cliente
    participant API as OrdenesView
    participant Serializer as CrearOrdenSerializer
    participant Service as OrdenService
    participant Builder as OrdenBuilder
    participant DB as SQLite/Django ORM
    participant Factory as NotificadorFactory

    Cliente->>API: POST /api/ordenes/
    API->>Serializer: valida JSON
    Serializer-->>API: datos estructurales válidos
    API->>Service: crear_desde_ids(cliente, items, cupón)
    Service->>DB: obtiene variantes y cupón
    Service->>Builder: para_cliente().con_items().con_cupon()
    Builder->>DB: bloquea stock y persiste Orden/SubOrden/Detalle
    Builder-->>Service: Orden creada
    Service->>Factory: notificador.enviar_confirmacion(orden)
    Factory-->>Service: confirmación enviada
    Service-->>API: Orden
    API-->>Cliente: 201 Created + JSON
```

## 4. Patrones creacionales

### Builder

`OrdenBuilder` construye paso a paso una orden que contiene cliente, cupón, subórdenes por vendedor y detalles. Antes de persistir valida cliente, items, cantidades, stock, vigencia y monto mínimo del cupón. Usa `transaction.atomic` y `select_for_update` para evitar que dos órdenes consuman simultáneamente el mismo inventario.

### Factory

`NotificadorFactory.crear()` selecciona la implementación según `NOTIFICADOR_TYPE`:

- `MOCK`: imprime confirmaciones en consola para desarrollo y pruebas.
- `REAL`: usa `send_mail` y el backend de correo configurado en Django.

El `OrdenService` acepta también un notificador inyectado, lo que permite pruebas sin depender de infraestructura externa.

### Servicios por responsabilidad

- `OrdenService`: creación, consulta, pago y cancelación de órdenes.
- `CatalogoService`: publicación de productos, variantes, disponibilidad, precios, direcciones y perfil.
- `CarritoService`: items, subtotal, vaciado y conversión a orden.
- `VendedorService`: liquidaciones y actualización de calificaciones.
- `PagoService`: procesamiento y reembolso.
- `CalificacionService`: validación del puntaje.

## 5. API

Todas las rutas requieren un usuario autenticado y operan únicamente sobre sus propias órdenes.

| Método | Ruta | Resultado |
|---|---|---|
| `GET` | `/api/ordenes/` | Lista de órdenes del cliente |
| `POST` | `/api/ordenes/` | Crea una orden (`201`) |
| `GET` | `/api/ordenes/<id>/` | Consulta detalle (`404` si no existe o no pertenece al cliente) |
| `POST` | `/api/ordenes/<id>/pagar/` | Procesa pago y cambia estado a `PAGADA` |
| `POST` | `/api/ordenes/<id>/cancelar/` | Cancela una orden pendiente |

### Crear orden

```json
{
  "items": [
    {"variante": 1, "cantidad": 2}
  ],
  "cupon_codigo": "BIENVENIDA"
}
```

Respuestas relevantes:

- `201`: orden creada.
- `400`: JSON incompleto o cantidades inválidas.
- `404`: variante u orden inexistente.
- `409`: stock insuficiente, cupón inválido o transición de estado no permitida.

### Pagar

```json
{"metodo": "TARJETA"}
```

Métodos válidos: `TARJETA`, `PSE`, `NEQUI` y `EFECTIVO`.

## 6. Preparación para API Gateway

El consumidor solo conoce el prefijo `/api/` y los contratos JSON. En producción, un API Gateway puede enrutar `/api/ordenes/*` hacia este servicio, terminar TLS, validar tokens, aplicar rate limiting y centralizar observabilidad. La aplicación mantiene su propia autorización y reglas de negocio, por lo que el gateway no necesita conocer el modelo de datos.

La evolución recomendada es añadir versionado (`/api/v1/`), autenticación JWT, documentación OpenAPI y separar notificaciones/pagos como adaptadores externos. El Service Layer mantiene estable el caso de uso mientras cambian esos componentes de infraestructura.

## 7. Evidencia de calidad

La suite cubre Builder, cupón, stock agregado, Factory, inyección del notificador, creación por API, conflicto por stock, aislamiento de órdenes y prevención del doble descuento de inventario al pagar.

## 8. Guía de ejecución

Desde la carpeta raíz del proyecto, ejecutar en PowerShell:

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

URLs disponibles:

- Aplicación principal: `http://127.0.0.1:8000/`
- Administración: `http://127.0.0.1:8000/admin/`
- API de órdenes: `http://127.0.0.1:8000/api/ordenes/`

Para probar los endpoints protegidos se debe iniciar sesión con un usuario
relacionado con un registro `Cliente`. Los datos de productos, variantes y
cupones se pueden crear desde el panel de administración.

## 9. Pruebas manuales de API

Con un cliente autenticado, crear una orden mediante:

```http
POST /api/ordenes/
Content-Type: application/json
```

```json
{
  "items": [
    {"variante": 1, "cantidad": 2}
  ],
  "cupon_codigo": "BIENVENIDA"
}
```

La respuesta esperada es `201 Created` e incluye `ok`, `orden_id` y la orden
serializada.

Para pagar la orden:

```http
POST /api/ordenes/1/pagar/
Content-Type: application/json
```

```json
{"metodo": "TARJETA"}
```

También se pueden probar los siguientes casos:

| Caso | Resultado esperado |
|---|---|
| Cantidad omitida o inválida | `400 Bad Request` |
| Variante inexistente | `404 Not Found` |
| Stock insuficiente | `409 Conflict` |
| Pago con método inválido | `409 Conflict` |
| Consulta de una orden inexistente | `404 Not Found` |

## 10. Evidencia de pruebas automatizadas

Ejecutar desde la carpeta raíz:

```powershell
python manage.py check
python manage.py test
```

Resultado verificado:

```text
System check identified no issues (0 silenced).
Ran 12 tests
OK
```

Las pruebas cubren creación de órdenes, cantidades inválidas, stock repetido,
cupones, Builder, Factory, inyección de dependencias, API REST, aislamiento de
órdenes y prevención del doble descuento de inventario.

## 11. Modelo de dominio

```mermaid
erDiagram
    USUARIO ||--o| CLIENTE : "puede ser"
    USUARIO ||--o| VENDEDOR : "puede ser"
    CLIENTE ||--o{ DIRECCION : tiene
    CLIENTE ||--o| CARRITO : posee
    CLIENTE ||--o{ ORDEN : realiza
    VENDEDOR ||--o{ PRODUCTO : publica
    CATEGORIA ||--o{ PRODUCTO : clasifica
    PRODUCTO ||--o{ VARIANTE : ofrece
    CARRITO ||--o{ ITEM_CARRITO : contiene
    VARIANTE ||--o{ ITEM_CARRITO : referencia
    ORDEN ||--o{ SUBORDEN : divide
    ORDEN ||--o| PAGO : recibe
    ORDEN }o--o| CUPON : aplica
    VENDEDOR ||--o{ SUBORDEN : atiende
    SUBORDEN ||--o{ DETALLE_ORDEN : contiene
    VARIANTE ||--o{ DETALLE_ORDEN : referencia
    VENDEDOR ||--o{ CALIFICACION : recibe
    CLIENTE ||--o{ CALIFICACION : realiza
```

Relaciones principales:

- Un cliente puede realizar múltiples órdenes y tener varias direcciones.
- Un vendedor publica múltiples productos.
- Un producto puede tener múltiples variantes por talla y color.
- Una orden se divide en subórdenes, una por vendedor.
- Cada suborden contiene los detalles de las variantes compradas.
- Una orden puede tener un cupón y un pago.
