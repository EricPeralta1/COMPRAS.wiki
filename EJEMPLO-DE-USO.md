Para poder observar el comportamiento de dichas clases, tenemos un bloque de código de ejemplo.  
***
### En este, creamos 2 productos, un Mouse y un Portátil, con su respectivo nombre, precio y cantidad.
const producto1 = new Producto("Laptop", 1200, 1);
const producto2 = new Producto("Mouse", 20, 2);

***

### Luego, creamos un Usuario, con nombre y email.
const usuario = new Usuario("Juan", "juan@example.com");

***

### Agregamos los 2 productos creados anteriormente al carrito del Usuario, y luego usamos finalizarCompra() para calcular el precio total del carrito, imprimir por pantalla el precio de la compra realizada por el Usuario, y vaciamos su Carrito.

usuario.agregarProductoAlCarrito(producto1);
usuario.agregarProductoAlCarrito(producto2);

usuario.finalizarCompra();
