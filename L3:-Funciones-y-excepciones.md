

# Descripción

🚧 TODO 🚧

# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Reutilizacion del código](#reutilizaci%C3%B3n-de-c%C3%B3digo)  
  * [Nuestra primera función](#nuestra-primera-funci%C3%B3n)  
🚧 TODO 🚧

# Introducción

🚧 TODO 🚧

# Reutilización de código

Nuestro objetivo es hacer programas más fáciles de entender, y más sencillos. Para lograrlo hay una serie de conceptos que tenemos que aprender. Uno de ellos es el de **función**

Para entenderlo bien, vamos a hacer algunos ejemplos. Partimos de este primer ejemplo, que ya conocemos de la sesión anterior, en el que hacemos una **barra de progreso**. Pero como ya sabemos utilizar los código ANSI para cambiar el color, haremos que esta barra de progreso sea más estética, usando el carácter `█` para indicar que se ha dado un paso en el progreso. Y también cambiamos a color azul

* **Fichero**: 01-print-progress.py

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────────────────
# ── Mini barra de progreso
# ── Código original
# ──────────────────────────────────────────────────────
import time
import ansi


# ── Inicializar la pantalla
print(ansi.CLS)
print(ansi.CURSOR_OFF)

print("Barra de progreso:")
time.sleep(1)

# ── Imprimir el caracter de la barra, en azul
print(f'{ansi.BLUE}█{ansi.DEFAULT}', end='', flush=True)

# ── Pausa
time.sleep(1)

# ── Lo mismo: Impresión + pausa
print(f'{ansi.BLUE}█{ansi.DEFAULT}', end='', flush=True)
time.sleep(1)

# ── Impresión + pausa
print(f'{ansi.BLUE}█{ansi.DEFAULT}', end='', flush=True)
time.sleep(1)

# ── Impresión + pausa
print(f'{ansi.BLUE}█{ansi.DEFAULT}', end='', flush=True)
time.sleep(1)

print()

# ── Llevar la pantalla al estado inicial
print(ansi.CURSOR_ON)
```

Al ejecutarlo, esto es lo que vemos:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L3/Images/func-01-barra-progreso.gif)  

## Nuestra primera función

El código anterior tiene algunos problemas. El principal es que **se repite el mismo código** en varios sitios. En concreto, estas líneas son las mismas, que se repiten 4 veces:

```python
print(f'{ansi.BLUE}█{ansi.DEFAULT}', end='', flush=True)
time.sleep(1)
```

Su misión es imprimir el siguiente carácter de la barra de progreso y hacer la espera de 1 segundo. El código es muy sencillo, pero... ¿Si fuese más largo? Estaríamos repitiendo ese mismo código muchas veces, y el programa sería más largo

Pero hay otro problema, ¿Y si queremos hacer algún cambio? Por ejemplo utilizar otro color, u otro carácter para la barra de progreso, habría que cambiarlo en muchos sitios.  Si el código es pequeño, como el del ejemplo, no hay problema. Pero si se repite muchísimas veces, la cosa se complica. El código se vuelve oscuro y muy difícil de mantener. Hay que buscar una solución

Esa solución es definir una **función** que agrupe las instrucciones que realizan la tarea que queremos. En nuestro caso vamos a definir la función **paso()**, que imprime el siguiente paso en la barra de progreso, y hace la espera

Esta función se define así:

```python
# ─────────────────────────────────────────────────────────────────
# ── Funcion que realiza un paso del progreso actual
# ── El paso consiste en imprimir un asterisco y esperar un segundo
# ──────────────────────────────────────────────────────────────────
def paso():
    # ── Imprimir un carácter átomo de la barra
    print(f'{ansi.BLUE}█{ansi.DEFAULT}', end='', flush=True)

    # ── Pausa
    time.sleep(1)
```

Ahora, cada vez que queremos avanzar un paso en el progreso, basta con llamar a la función `paso()`. ¡Es como si construyésemos nuestra propia instrucción!

Así es como queda el mismo ejemplo, pero usando la nueva función:

* **Fichero**: 02-print-progress-func.py

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────────────────
# ── Mini barra de progreso
# ── Código original
# ──────────────────────────────────────────────────────
import time
import ansi


# ─────────────────────────────────────────────────────────────────
# ── Funcion que realiza un paso del progreso actual
# ── El paso consiste en imprimir un asterisco y esperar un segundo
# ──────────────────────────────────────────────────────────────────
def paso():
    # ── Imprimir un carácter átomo de la barra
    print(f'{ansi.BLUE}█{ansi.DEFAULT}', end='', flush=True)

    # ── Pausa
    time.sleep(1)


# ─────────────────────────────────────────────────────────────────
# ── PROGRAMA PRINCIPAL
# ── MAIN
# ─────────────────────────────────────────────────────────────────
# ── Inicializar la pantalla
print(ansi.CLS, end='', flush=True)
print(ansi.CURSOR_OFF, end='', flush=True)

# ── Mensaje inicial
print("Barra de progreso:")
time.sleep(1)

# ── Dar 4 pasos en el progreso
paso()
paso()
paso()
paso()

print()

# ── Llevar la pantalla al estado inicial
print(ansi.CURSOR_ON)
```

El resultado es el mismo que el del ejemplo anterior: una barra de progreso avanzando cada segundo, pero ahora ¡estamos reutilizando el código!. Si queremos sustituir el carácter por otro, sólo hay que hacerlo en un sitio. No hay que modificar nada del resto del código.

También hemos mejorado en **legibilidad**. El código se entiende mejor, y es más fácil de leer y probar

## Funciones anidadas

🚧 TODO 🚧

* Función progreso() -> Crea la barra de progreso y la ejecuta. Es una función que llama a otra función. Mismo ejemplo anterior, refactorizado con la nueva función

* Funcion ansi.cls() --> Llevarla al módulo ansi
* Funcion ansi.cursor_on()
* Función ansi.curosr_off()

-----
🚧 TODO 🚧
# TODO
* Reutilización de código. Con parámetros
* Tipos de parámetros
* Funciones anónimas


