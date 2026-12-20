# Petshop Pro – Flag 3

## Objetivo

Encontrar la tercera flag del ejercicio de Petshop Pro, revisando cómo se comporta la página al modificar un producto y después agregarlo al carrito.

## Paso a paso

### 1. Revisar la página principal

Primero entramos a Petshop Pro y miramos los productos que aparecen. En este caso, hay un gatito y un cachorro. También se puede ver el enlace para entrar al carrito.

![Página principal de Petshop Pro](imagenes/01-inicio.png)

### 2. Entrar a la edición del producto

Después abrimos la página de edición del producto usando el identificador que aparece en la URL (`edit?id=1`). Ahí se muestran los datos del cachorro y los campos que se pueden modificar.

![Edición del producto](imagenes/02-edicion-payload.png)

### 3. Probar el campo del nombre

En el campo **Name** probamos ingresar el texto `<script>alert(1)</script>`. La idea es comprobar cómo trata la aplicación el contenido que se escribe en ese campo.

![Formulario del producto](imagenes/03-formulario.png)

### 4. Guardar los cambios

Luego guardamos el formulario. En las imagenes se ve el valor utilizado en el campo Name y el botón **Save**. Si se repite la prueba, hay que observar qué valor queda guardado y cómo aparece después en la tienda.

![Campo Name con el texto de prueba](imagenes/04-payload.png)

### 5. Volver a la tienda

Al volver a la página principal, se observa que el nombre del producto aparece modificado y muestra `alert(1)`. Esto indica que el contenido ingresado se está mostrando en la página.

![Producto modificado en la tienda](imagenes/05-producto-en-tienda.png)

### 6. Revisar el carrito

Por último, entramos al carrito. Allí aparece el contenido de la flag dentro de la información del producto. La copiamos respetando el texto completo, incluyendo `^FLAG^` y `$FLAGS`.

![Flag encontrada en el carrito](imagenes/06-carrito-flag.png)

## Resultado

La tercera flag aparece en el carrito de compras, dentro del nombre del producto:

`^FLAG^6ffa507b4beafd77d1d461c9fda5ad176d35fc8498880de152b653705708b2d$FLAGS`

