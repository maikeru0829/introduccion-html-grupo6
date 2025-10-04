¿Qué son las etiquetas?

Las etiquetas (tags) son instrucciones que indican al navegador cómo mostrar el contenido.

La mayoría tiene una etiqueta de apertura <etiqueta> y otra de cierre </etiqueta>, aunque algunas son autocontenidas.

Se escriben entre signos de menor < y mayor >.

Ejemplo:

<p>Este es un párrafo</p>


Aquí:

<p> → indica inicio de un párrafo

</p> → indica el final del párrafo

3️⃣ Etiquetas básicas en HTML
a) <html>

Indica que todo el documento es HTML. Es la etiqueta raíz de la página.

<html>
  <!-- Todo el contenido va dentro de esta etiqueta -->
</html>

b) <head>

Contiene información sobre la página, como título, estilos y meta información.

<head>
  <title>Mi primera página</title>
</head>


<title> → define el título que aparece en la pestaña del navegador.

c) <body>

Contiene todo el contenido visible en la página web: texto, imágenes, enlaces, etc.

<body>
  <h1>Hola Mundo</h1>
  <p>Este es un párrafo de ejemplo.</p>
</body>

4️⃣ Ejemplo completo de una página HTML básica
<!DOCTYPE html>
<html>
<head>
    <title>Mi Página de Ejemplo</title>
</head>
<body>
    <h1>Bienvenido a mi página</h1>
    <p>Esto es un párrafo de texto.</p>
    <p>HTML utiliza etiquetas para estructurar el contenido.</p>
</body>
</html>


<!DOCTYPE html> → indica al navegador que el documento es HTML5.

<h1> → título principal (hay <h1> a <h6> para títulos de menor importancia).