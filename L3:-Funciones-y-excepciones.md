

# Descripción

🚧 TODO 🚧

# Contenido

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

🚧 TODO 🚧


-----
🚧 TODO 🚧
# TODO
* Reutilización de código. Primero sin parámetros
* Reutilización de código. Con parámetros
* Tipos de parámetros
* Funciones anónimas


