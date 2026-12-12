# Bloque 2: Exploración y  Casos de Prueba

**Historia de Usuario:** HU-07: Encontrar productos y gestionar el carrito  
**Aplicación bajo prueba:** Toolshop (`https://with-bugs.practicesoftwaretesting.com`)  

---

## 1. Preguntas al Product Owner

Tras analizar los criterios de aceptación de la **HU-07**, se identifican las siguientes ambigüedades que requieren definición antes de finalizar las pruebas:

1. **Criterio 1**
   - No especifica que tipo de ordenamiento y filtro se espera en la aplicación, el filtro por precio no es claro y falta información.

2. **Criterio 3**
   - Especificar que tipo de alerta o confirmación realiza el sistema al agregar al carrito.

3. **Criterio 4**
   - Especificar si cuenta cada producto individual o cada artículo distinto. Por ejemplo, agregarmos 4 artículos de una sierra eléctrica y 1 articulo de un alicate, cuanto se reflejará en el ícono del carrito? 5 ó 2.

4. **Criterio 7**
   - No hay ningún indicio de cual es ese límite razonable, un articulo caro solo puede comprarse una vez?, los artículos mas baratos solo pueden comprarse 2 veces porque quien necesitaria más?. Es un criterio muy ambiguo que tiene muchas formas de entenderse

---

## 2. Diseño de Casos de Prueba (HU-07)

| ID | Título | Módulo | Precondiciones | Datos de prueba | Pasos | Resultado esperado | Resultado obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CP-CART-001** | Filtrar y ordenar catálogo de productos por precio ascendente | Catálogo | El usuario se encuentra en la página principal del catálogo de Toolshop con productos disponibles. | Orden: `Price (Low - High)`<br>Rango de precio: `$10` a `$50` | 1. Ingresar a la página principal del catálogo.<br>2. Ajustar el filtro de rango de precio entre `$10` y `$50`.<br>3. Seleccionar `Price (Low - High)` en el selector de ordenamiento. | El listado muestra únicamente productos cuyo precio está entre `$10.00` y `$50.00`, ordenados estrictamente de menor a mayor precio. | Los productos filtrados no se ordenan de forma ascendente (se muestran en orden invertido o desordenado). | Fallido |
| **CP-CART-002** | Filtrar catálogo por un rango de precio sin productos coincidentes  | Catálogo | El usuario se encuentra en la página principal del catálogo de Toolshop. | Rango de precio: `$1` a `$2` | 1. Ingresar al catálogo principal.<br>2. Mover los controles del filtro de precio a un rango donde no existan artículos (`$1` - `$2`). | El sistema no presenta errores visuales ni de consola y muestra un mensaje claro indicando que no existen productos para el filtro seleccionado. | El catálogo no se vacía, el filtro por precio no parece funcionar para nada. | Fallido |
| **CP-CART-003** | Agregar un producto al carrito desde su página de detalle  | Detalle de Producto / Carrito | Cliente registrado con sesión iniciada en Toolshop; producto con stock disponible. | Producto: `Combination Pliers`<br>Cantidad: `2` | 1. Seleccionar el producto `Combination Pliers` en el catálogo.<br>2. En la página de detalle, establecer la cantidad en `2`.<br>3. Hacer clic en el botón **Add to cart**. | Aparece una notificación confirmando que el producto fue agregado y el contador del ícono del carrito en la barra superior aumenta en `2`. | El botón para incrementar la cantidad no funciona, y al agregar al carrito muestra un mensaje de error "Oeps, something went wrong." | Fallido |
| **CP-CART-004** | Intentar agregar un producto agotado (*Out of stock*) al carrito  | Detalle de Producto | El usuario se encuentra en el catálogo de Toolshop y existe al menos un producto sin inventario. | Producto con etiqueta `Out of stock` (ej. `Long Nose Pliers`) | 1. Buscar un producto marcado como `Out of stock` en el catálogo.<br>2. Ingresar a su página de detalle.<br>3. Intentar modificar la cantidad y presionar **Add to cart**. | El botón **Add to cart** permanece deshabilitado y el sistema impide agregar el producto agotado al carrito. | El botón **Add to cart** aparece deshabilitado y no permite añadir el artículo. | Aprobado |
| **CP-CART-005** | Verificar cálculo de subtotales y total de compra con múltiples productos en el carrito  | Carrito | Cliente autenticado con al menos dos productos distintos agregados al carrito. | Producto A: `Combination Pliers` (`$14.15` x 1)<br>Producto B: `Pliers` (`$12.01` x 1) | 1. Hacer clic en el ícono del carrito en la barra de navegación.<br>2. Revisar el precio unitario, cantidad y subtotal de cada fila.<br>3. Revisar el monto total mostrado al pie del resumen. | El carrito muestra cada producto con su precio unitario, el subtotal individual correcto (`$28.30` y `$12.01`) y el total exacto de la compra (`$40.31`). | El monto de los subtotales no muestra nada, solo un valor en 0 | Fallido |
| **CP-CART-006** | Eliminar un producto del carrito y verificar actualización de total e ícono  | Carrito | El carrito contiene al menos dos productos distintos agregados. | Producto a eliminar: `Pliers` (1 unidad) | 1. Ingresar a la vista del carrito.<br>2. Hacer clic en el botón de eliminar (`X` rojo) correspondiente al producto `Pliers`.<br>3. Observar la tabla del carrito y el ícono superior. | El producto se elimina de la lista, se muestra una confirmación visual, el total de la compra se recalcula restando el ítem eliminado y el contador del ícono disminuye. | El producto no es borrado de la tabla y no sucede nada | Fallido |
| **CP-CART-007** | Intentar ingresar una cantidad igual a cero o negativa en el detalle o carrito  | Detalle de Producto / Carrito | El usuario se encuentra en la página de detalle de un producto con stock disponible o dentro del carrito. | Cantidad: `0` y `-3` | 1. Ir a la página de detalle de un producto disponible.<br>2. Borrar el valor del campo cantidad e ingresar `0`.<br>3. Intentar hacer clic en **Add to cart**.<br>4. Repetir ingresando `-3`. | El sistema rechaza valores menores a `1` (bloqueando el envío o restableciendo el valor mínimo a `1`) y no permite agregar cantidades nulas o negativas. | El campo impide confirmar cantidades menores a `1` o no registra unidades negativas en el carrito. | Aprobado |
| **CP-CART-008** | Intentar superar el límite máximo razonable de unidades de un producto  | Detalle de Producto / Carrito | Cliente autenticado en la página de detalle de un producto con stock disponible. | Cantidad: `1000` (valor excesivo fuera de rango razonable) | 1. Ingresar a la ficha de un producto disponible.<br>2. Ingresar `1000` en el campo numérico de cantidad.<br>3. Hacer clic en **Add to cart**. | El sistema impide agregar una cantidad desproporcionada, limitando el campo al máximo permitido o mostrando un mensaje de validación con el límite máximo. | El sistema permite un máximo de 99 unidades por producto | Fallido |
---

## 3. Reporte de Errores (Exploración en `with-bugs.practicesoftwaretesting.com`)

### BUG-01: El ordenamiento por precio no ordena correctamente los productos en el catálogo
- **Pasos para reproducir:**
  1. Ingresar a `https://with-bugs.practicesoftwaretesting.com`.
  2. Ubicar el panel lateral izquierdo en la sección **Sort**.
  3. Seleccionar la opción `Price (Low - High)` (o `Price (High - Low)`).
  4. Observar los precios de las tarjetas de productos mostradas en la primera página.
- **Resultado esperado:** Los productos deben listarse en orden estrictamente ascendente (del precio más bajo al más alto).
- **Resultado obtenido:** Los productos aparecen en un orden incorrecto o invertido respecto a la opción seleccionada, incumpliendo el Criterio de Aceptación 1.
- **Evidencia:** `evidencias/bug-01.png`

### BUG-02: El sistema no agrega más de un producto del mismo tipo al carrito
- **Pasos para reproducir:**
  1. Ingresar a `https://with-bugs.practicesoftwaretesting.com`.
  2. Seleccionar un producto
  3. Añadir al carrito 2 veces.
- **Resultado esperado:** Se agrega 2 veces el producto al carrito.
- **Resultado obtenido:** Muestra un mensaje de error y el total del carrito no aumenta ni se agrega un producto más a la lista.
- **Evidencia:** `evidencias/bug-02.png`

### BUG-03: Muestra de subtotal en carrito
- **Pasos para reproducir:**
  1. Ingresar a `https://with-bugs.practicesoftwaretesting.com`.
  2. Agregar cualquier producto al carrito
  3. Entrar al carrito de compras
- **Resultado esperado:** Muestra el subtotal segun la cantidad.
- **Resultado obtenido:** Muestra 0.00 como subtotal para cualquier producto.
- **Evidencia:** `evidencias/bug-03.png`