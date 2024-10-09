Welcome to the lm wiki!
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Librería lm - Programación en Español para Principiantes y Niños</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            color: #333;
            line-height: 1.6;
            margin: 0;
            padding: 20px;
        }
        header {
            background-color: #ff5733;
            color: white;
            padding: 10px 0;
            text-align: center;
        }
        header h1 {
            margin: 0;
        }
        section {
            background: white;
            padding: 20px;
            margin: 20px 0;
            border-radius: 8px;
            box-shadow: 0px 0px 10px rgba(0, 0, 0, 0.1);
        }
        h2 {
            color: #ff5733;
        }
        pre {
            background: #333;
            color: #f4f4f4;
            padding: 15px;
            border-radius: 5px;
        }
        footer {
            text-align: center;
            margin-top: 40px;
        }
    </style>
</head>
<body>
    <header>
        <h1>Librería lm - Programación en Español para Principiantes y Niños</h1>
    </header>

    <section>
        <h2>¿Qué es la librería <strong>lm</strong>?</h2>
        <p>
            La librería <strong>lm</strong> es una herramienta diseñada para que niños y principiantes puedan aprender a programar en Python utilizando el idioma español. 
            Se enfoca en hacer el código más accesible y fácil de entender para aquellos que están dando sus primeros pasos en el mundo de la programación.
        </p>
        <p>
            Con <strong>lm</strong>, los usuarios pueden usar comandos y funciones en español, facilitando el aprendizaje sin la barrera del idioma.
        </p>
    </section>

    <section>
        <h2>Características de <strong>lm</strong></h2>
        <ul>
            <li>Permite la programación en español, ideal para niños y principiantes.</li>
            <li>Comandos simples y fáciles de entender como <code>imprimir()</code> y <code>entrada()</code>.</li>
            <li>Control de flujo con palabras clave como <code>si</code>, <code>sino</code>, <code>para</code> y <code>mientras</code>.</li>
            <li>Operaciones matemáticas básicas con funciones como <code>sumar()</code>, <code>restar()</code>, y más.</li>
            <li>Funciones adicionales para trabajar con archivos y manejar cadenas de texto.</li>
        </ul>
    </section>

    <section>
        <h2>Ejemplo Básico</h2>
        <p>Aquí tienes un ejemplo simple de cómo utilizar la librería <strong>lm</strong> para crear un programa en español:</p>
        <pre>
import lm

# Entrada y salida en español
nombre = lm.entrada("¿Cómo te llamas? ")
lm.imprimir(f"¡Hola, {nombre}!")

# Condicionales en español
if lm.si(nombre == "Luis"):
    lm.imprimir("¡Bienvenido, Luis!")
else:
    lm.imprimir("Hola, visitante")

# Suma en español
resultado = lm.sumar(5, 3)
lm.imprimir(f"La suma es: {resultado}")
        </pre>
        <p>En este ejemplo, los niños pueden aprender conceptos como la entrada y salida de datos, condicionales, y operaciones matemáticas utilizando funciones en su idioma nativo.</p>
    </section>

    <section>
        <h2>¿Por qué es Ideal para Principiantes y Niños?</h2>
        <p>
            <strong>lm</strong> fue diseñada con la simplicidad en mente. Los niños pueden escribir programas básicos sin preocuparse por el idioma o la sintaxis compleja de otros lenguajes de programación.
            Además, al utilizar palabras clave y funciones en español, pueden concentrarse más en aprender lógica y resolución de problemas.
        </p>
        <p>
            ¡Perfecta para que los más pequeños se inicien en la programación mientras se divierten creando sus propios programas!
        </p>
    </section>

    <section>
        <h2>Instalación</h2>
        <p>Para instalar la librería, simplemente ejecuta el siguiente comando en tu terminal:</p>
        <pre>
pip install lm
        </pre>
        <p>Una vez instalada, podrás empezar a programar en español con Python utilizando las funciones que ofrece la librería <strong>lm</strong>.</p>
    </section>

    <footer>
        <p>Creado con amor por Luis Miguel de los santos Sanchez, para hacer el aprendizaje divertido y accesible para todos.</p>
    </footer>
</body>
</html>
