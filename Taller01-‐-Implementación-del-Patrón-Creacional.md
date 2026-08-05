## Implementación del Patrón Creacional
## Módulo: Procesamiento de Órdenes

## Problema
 
La creación de una orden implica múltiples responsabilidades que, en un enfoque monolítico, terminarían mezcladas en la vista:
 
- Validar stock por variante (SKU)
- Agrupar items por vendedor
- Calcular subtotales y comisiones
- Aplicar descuentos de cupones
- Persistir Orden, SubOrden y DetalleOrden
- Notificar al cliente
Este tipo de vista con múltiples `if/else`, llamadas a base de datos y lógica de negocio viola el principio de **Responsabilidad Única (SRP)** y hace el código difícil de testear y mantener.
 
---
 
## Solución Arquitectónica
 
Se aplicó una arquitectura de tres capas desacopladas.
 
### 1. Capa de Interfaz — `ProcesarOrdenView` (CBV)
 
Ubicación: `core/views.py`
 
Su única responsabilidad es capturar los datos del `request` HTTP y delegar al Service. Tiene menos de 15 líneas de lógica real.
 
```python
def post(self, request):
    try:
        items = self._extraer_items(request.POST)
        cupon = self._extraer_cupon(request.POST.get("cupon_codigo"))
        orden = OrdenService().procesar_orden(request.user, items, cupon)
        return JsonResponse({"ok": True, "orden_id": orden.id}, status=201)
    except (ValueError, Exception) as e:
        return JsonResponse({"ok": False, "error": str(e)}, status=400)
```
 
### 2. Capa de Aplicación — `OrdenService` (Service Layer)
 
Ubicación: `core/services.py`
 
Orquesta el Builder y la Factory. Aplica **Inyección de Dependencias**: el notificador se puede inyectar desde afuera, lo que facilita el testing.
 
```python
def procesar_orden(self, cliente, items, cupon=None):
    orden = (
        OrdenBuilder()
        .para_cliente(cliente)
        .con_items(items)
        .con_cupon(cupon)
        .build()
    )
    self.notificador.enviar_confirmacion(orden)
    return orden
```
 
### 3. Capa de Dominio — Patrones Creacionales
 
#### Builder — `OrdenBuilder`
 
Ubicación: `core/domain/orden_builder.py`
 
Construye la `Orden` paso a paso usando **Fluent Interface**. Valida stock y cupón **antes** de llamar a `.save()`, garantizando que ningún objeto inválido llegue a la base de datos.
 
```python
OrdenBuilder()
    .para_cliente(cliente)
    .con_items(items)
    .con_cupon(cupon)
    .build()   # valida todo antes de persistir
```
 
Validaciones que realiza:
- Cliente presente
- Al menos un item en la orden
- Stock suficiente para cada variante
- Cupón vigente y con usos disponibles
#### Factory — `NotificadorFactory`
 
Ubicación: `core/infra/notificador_factory.py`
 
Decide en tiempo de ejecución qué implementación usar, basándose en la variable de entorno `NOTIFICADOR_TYPE`:
 
| Variable de entorno | Implementación | Comportamiento |
|---|---|---|
| `NOTIFICADOR_TYPE=MOCK` (default) | `NotificadorMock` | Imprime en consola |
| `NOTIFICADOR_TYPE=REAL` | `NotificadorEmail` | Envía email real |
 
```bash
# Cambiar comportamiento sin tocar el código:
NOTIFICADOR_TYPE=REAL python manage.py runserver
```
 
---
 
## Diagrama de Clases
 
<img width="563" height="634" alt="image" src="https://github.com/user-attachments/assets/b072aeb4-e2f3-415c-a01f-58522b6cd319" />
 
---
 
## Justificación de Decisiones de Diseño
 
**¿Por qué Builder para la Orden?**
La Orden es el objeto más complejo del sistema: requiere crear en cascada `SubOrden` y `DetalleOrden`, validar stock de múltiples variantes y aplicar descuentos. El Builder garantiza que este objeto nunca se persiste en un estado inválido.
 
**¿Por qué Factory para el Notificador?**
El canal de notificación es una dependencia externa que cambia entre entornos. La Factory desacopla el código de negocio de la implementación concreta, permitiendo usar un mock en desarrollo sin modificar el código fuente.
 
**¿Por qué Inyección de Dependencias en OrdenService?**
`OrdenService(notificador=MiNotificador())` permite testear el servicio sin efectos secundarios, cumpliendo el principio de **Inversión de Dependencias (DIP)** de SOLID.
 
---
 
## Estructura de Archivos
 
```
core/
├── domain/
│   └── orden_builder.py       # Patrón Builder
├── infra/
│   └── notificador_factory.py # Patrón Factory
├── services.py                # Service Layer
├── views.py                   # Capa de Interfaz (CBV)
├── urls.py                    # Rutas
└── models.py                  # Modelos de dominio
```