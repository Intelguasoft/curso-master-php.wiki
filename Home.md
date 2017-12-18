# Subida de archivo asíncrono con PHP

***
Este tutorial es para principiantes, que comenzan a trabajar en proyectos PHP, y desea agregar la función de carga de archivos asíncrona, para que esté en el lugar correcto.

## Descripción detallada:
¿Entonces podrías pensar qué es la carga de archivos? ¿Y cómo funciona?

La respuesta está aquí, cargar su archivo desde su máquina local al servidor (sitio web) se llama carga de archivo, funciona exactamente igual que la definición, cuando seleccionamos nuestro archivo desde el navegador y hacemos clic en enviar, el navegador toma el archivo de nuestra maquina local y lo envía al servidor y el servidor hace su trabajo para guardar el archivo en la ruta definida.

Aquí voy a explicar el proceso paso a paso para crear la función de carga de archivos junto con el código fuente de este tutorial para que puedas estudiarlo y probarlo fácilmente en su máquina local.

Las cosas que debes saber antes de seguir este tutorial:

1. PHP
1. HTML
1. jQuery
1. CSS
1. Bootstrap

## Comencemos con un poco de codificación:

### Mire el siguiente código, desde el archivo index.html:

    <!DOCTYPE html>
    <html lang="es">
        <head>
            <meta charset="UTF-8">
            <title>IT Space - Carga de archivos usando PHP y jQuery</title>

            <!-- Archivo CSS de Bootstrap -->
            <link rel="stylesheet" type="text/css" href="css/bootstrap.min.css" />

            <!-- Archivo CSS de Theme Bootstrap -->
            <link rel="stylesheet" type="text/css" href="css/bootstrap-theme.min.css" />
        </head>
        <body>

            <!-- Seccion de contenido -->
            <div class="container">
                <div class="row">
                    <div class="col-md-12">
                        <h2>Carga de archivos usando PHP y jQuery</h2>
                    </div>
                </div>
                <div class="row">
                    <div class="col-md-6 col-md-offset-0">
                        <div class="form-group">
                            <form enctype="multipart/form-data">
                                <label>Seleccione el archivo a subir: </label>
                                <input id="file_to_upload" type="file" class="form-control" />
                            </form>
                        </div>
                        <div class="form-group">
                            <button onclick="subirArchivo()" class="btn btn-primary">Subir archivo</button>
                        </div>
                    </div>
                </div>
            </div>
            <!-- /Seccion de contenido -->

            <!-- Archivo JS Jquery -->
            <script type="text/javascript" src="js/jquery.min.js"></script>

            <!-- Archivo JS Bootstrap -->
            <script type="text/javascript" src="js/bootstrap.min.js"></script>

            <!-- Archivo JS personalizado -->
            <script type="text/javascript" src="js/script.js"></script>
        </body>
    </html>

**Formulario y campo de entrada:** la necesidad básica de cargar el archivo es tener `<form>` con `enctype = "multipart/form-data"`, si observa el archivo anterior, he agregado el formulario con `enctype`, luego está el campo de entrada del tipo `file`, tenemos este campo con el ID `"file_to_upload"`.

Botón Subir archivo: Después de `</form>` tenemos el botón `Subir archivo` incluido con el evento `onClick` junto con la función llamada `subirArchivo()`, vamos a escribir esta función en el archivo `script.js`, que manejará la operación de carga de archivos.

### Crear el archivo script.js:

Vamos a crear el archivo script.js y agregarle el siguiente código fuente:

	/*
	// Version 1.0
	// IT Space - Carga de archivos usando PHP y jQuery
	*/
	function subirArchivo()
	{

		if($("#file_to_upload").val() != "")
		{

			var file_data = $('#file_to_upload').prop('files')[0];

			var form_data = new FormData();

			form_data.append('file', file_data);

			$.ajax({
				url: 'subirArchivo.php', // apuntamos a script PHP del lado del servidor
				dataType: 'text', // lo que esperamos del script PHP, si hay algo
				cache: false,
				contentType: false,
				processData: false,
				data: form_data,
				type: 'post',
				success: function(data){
					// obtener respuesta del servidor aquí
					alert(data);
					// limpiamos el campo de archivo
					$("#file_to_upload").val("");
				}
			});
		}
		else
		{
			alert("Por favor seleccione el archivo!");
		}
	}

Así que tenemos nuestro archivo `script.js` listo, aquí tenemos definida la función `subirArchivo()`, esta función es básicamente para verificar la validación y obtener el archivo seleccionado del campo de entrada y enviarlo a la página `subirArchivo.php` de forma asincrónica utilizando ajax.

Así que ahora tenemos que crear `subirArchivo.php`, así que adelante y crea este archivo en la raíz del directorio, y use el siguiente código fuente:

	<?php
		if ( 0 < $_FILES['file']['error'] ) 
		{
			echo 'Error: ' . $_FILES['file']['error'] . '<br>';
		}
		else
		{
			move_uploaded_file($_FILES['file']['tmp_name'], 'files/' . $_FILES['file']['name']);
			echo "¡¡El archivo se ha subido correctamente!!
";
		}
	?>

Sí, con tan solo 10 líneas 🙂, esta línea es para que nuestro archivo se cargue en la carpeta de archivos en el servidor, aquí estamos usando la función `move_uploaded_file()`, recuerda que enviamos el archivo seleccionado del campo de entrada "file_to_upload".

Hemos terminado con el código, descubramos la siguiente estructura de carpetas y completamos el código fuente a continuación:

------------------ a qui va la imagen de la estructura de capetas -------------------------------

Captura de pantalla de la demo:

------------------ a qui va la imagen de la demo -------------------------------

Si has terminado con todos los pasos anteriores, siga adelante y ejecute el código en su servidor. De lo contrario, también puede ponerse a llorar si no le sale, es parte del aprendizaje.