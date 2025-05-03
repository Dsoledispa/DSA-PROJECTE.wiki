### RUTAS
# partidas
```
GET /partidas Obtener las partidas del usuario
POST /partidas Crear una nueva partida 
DELETE /partidas/{id_partida} Eliminar partida
```
# partidasdebug
```
DELETE /partidas/debug/eliminarPartida/{id_partida} Eliminar partida del usuario de prueba
GET /partidas/debug/obtenerPartidas Obtener partidas del usuario de prueba
POST /partidas/debug/crearPartida Crear una nueva partida (usuario de prueba)
```
# tienda
```
GET /tienda/productos/{id} Buscar producto por ID 
DELETE /tienda/productos/{id} Eliminar producto de una sección
GET /tienda/productos/buscar Buscar productos por nombre 
POST /tienda/productos/seccion/{seccion} Añadir producto a una sección 
GET /tienda/productos/seccion/{nombre} Listar productos de una sección
GET /tienda/secciones Listar todas las seccionesPOST/tienda/productos/comprar Comprar un producto
GET /tienda/productos Listar todos los productos
```
# usuarios
```
POST /usuarios/register Crea al usuario
POST /usuarios/login Login usuario
```