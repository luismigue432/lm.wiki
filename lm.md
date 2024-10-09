# Bienvenido a la Librería lm - Programación en Español para Principiantes y Niños

## ¿Qué es la librería lm?

La librería **lm** es una herramienta diseñada para que niños y principiantes puedan aprender a programar en Python utilizando el idioma español. Se enfoca en hacer el código más accesible y fácil de entender para aquellos que están dando sus primeros pasos en el mundo de la programación.

Con **lm**, los usuarios pueden usar comandos y funciones en español, facilitando el aprendizaje sin la barrera del idioma.

## Características de lm

- Permite la programación en español, ideal para niños y principiantes.
- Comandos simples y fáciles de entender como `imprimir()` y `entrada()`.
- Control de flujo con palabras clave como `si`, `sino`, `para` y `mientras`.
- Operaciones matemáticas básicas con funciones como `sumar()`, `restar()`, y más.
- Funciones adicionales para trabajar con archivos y manejar cadenas de texto.

## Ejemplo Básico

A continuación, un ejemplo simple de cómo utilizar la librería **lm** para crear un programa en español:

```python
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
# Hecho con amor por: Luis Miguel de los Santos Sanchez
