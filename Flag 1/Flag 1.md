# Petshop Pro – Flag 1

## Objetivo

En este ejercicio se busca encontrar una forma de modificar la información que se envía al servidor desde el carrito de compras. Para hacerlo se utiliza Burp Suite y se revisa la petición que se genera al intentar finalizar la compra.

## Paso a paso

### 1. Entrar al ejercicio

Primero se abre **Petshop Pro** desde Hacker101 CTF. Desde la página del ejercicio se ingresa a la aplicación para empezar a probar sus funciones.

![Listado de ejercicios](imagenes/imagen-01.png)

### 2. Revisar la tienda

En la página principal aparecen los productos disponibles. Para esta prueba se selecciona el producto **Kitten** y se agrega al carrito.

![Página principal de Petshop Pro](imagenes/imagen-02.png)

### 3. Agregar el producto al carrito

Se confirma que el producto quedó seleccionado. Esto sirve para que la aplicación genere la información del carrito que después vamos a revisar.

![Producto seleccionado](imagenes/imagen-03.png)

### 4. Revisar el carrito

Al entrar al carrito se ve el producto y su precio original, que en este caso es **$8.95**. Después se continúa hacia el checkout para imagenr la petición.

![Carrito con el producto](imagens/imagen-04.png)

### 5. Interceptar la petición con Burp Suite

Con Burp Suite abierto, se activa la interceptación y se continúa con el checkout. En la petición `POST /checkout` se observa un parámetro llamado `cart` dentro del cuerpo de la solicitud.

![Petición interceptada](imagens/imagen-05.png)

### 6. Revisar el contenido del parámetro

El valor de `cart` está codificado, por eso a simple vista cuesta entenderlo. Se selecciona ese contenido para analizarlo con las herramientas de Burp.

![Parámetro seleccionado](imagenes/imagen-06.png)

### 7. Decodificar la información

Se envía el contenido al Decoder de Burp Suite. Primero se aplica **URL Decode** y luego se usa el formato JSON para ordenar el resultado. Así se puede leer la información del producto, incluyendo el campo `price`.

![Decoder con URL Decode y formato JSON](imagenes/imagen-07.png)

### 8. Preparar la modificación

Al revisar el contenido decodificado se identifica que los datos del producto, incluido el precio, están dentro del valor enviado por el navegador. Se vuelve a la petición para probar la modificación en el entorno del laboratorio.

![Configuración del Decoder](imagenes/imagen-08.png)

### 9. Enviar la petición modificada

En la petición de checkout se modifica el valor del precio dentro del parámetro `cart`, cambiándolo de **8.95** a **0.95**. Se mantiene el resto de la información del producto y se envía la solicitud.

![Petición con el parámetro cart](imagenes/imagen-09.png)

### 10. Comprobar el resultado

La página de checkout muestra el producto con el precio cambiado a **$0.95** y aparece la primera flag del ejercicio. Esto demuestra que la aplicación acepta un precio enviado por el cliente sin validarlo correctamente en el servidor.

![Checkout con el precio modificado y la flag](imagenes/imagen-10.png)

