![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/Portada/portada.svg)  

# Descripción

Profundización en la **consola de salida** y en la forma de **imprimir mensajes** en ella. Aprenderemos a trabajar con **cadenas de texto** y a **controlar** la consola de salida para imprimir caracteres en **colores** y en cualquier parte de la pantalla. Utilización de los **módulos time** y **curses**

# Contenido

* [Introducción](#introducci%C3%B3n)  
  * [La consola](#la-consola)  
  * [Pantalla en modo texto](#pantalla-en-modo-texto)  
  * [Terminales gráficos](#terminales-gr%C3%A1ficos)  
  * [Consola de salida](#consola-de-salida)  
  * [El cursor](#el-cursor)  
* [Programa Hola Mundo](#programa-hola-mundo)  
  * [Ejecución desde el Terminal](#ejecuci%C3%B3n-desde-el-terminal)  
  * [Programa ejecutable en python](#programa-ejecutable-en-python)  
* [Cadenas de caracteres](#cadenas-de-caracteres)  
  * [Caracteres visibles](#caracteres-visibles)  
  * [Caracteres de control](#caracteres-de-control)  
  * [Concatenación de cadenas literales](#concatenaci%C3%B3n-de-cadenas-literales)  
  * [Cadenas multilíneas](#cadenas-multil%C3%ADneas)  
  * [Cadenas formateadas](#cadenas-formateadas)  
  * [Longitud de las cadenas, en caracteres](#longitud-de-las-cadenas-en-caracteres)  
  * [Tipo Str](#tipo-str)  
  * [El operador *](#el-operador-)  
* [El módulo time](#el-m%C3%B3dulo-time)  
  * [La función sleep](#la-funci%C3%B3n-sleep)  
* [La función PRINT](#la-funci%C3%B3n-print)  
  * [Parámetro sep: Separador de elementos](#parametro-sep-separador-de-elementos)  
  * [Parámetro end: Terminador de líneas](#parametro-end-terminador-de-l%C3%ADneas)  
  * [El buffer de salida](#el-buffer-de-salida)  
  * [El parámetro flush](#el-par%C3%A1metro-flush)  
* [Cadenas de caracteres II](#cadenas-de-caracteres-ii)  
  * [Carácter especial \\](#car%C3%A1cter-especial-)  
  * [Cadenas crudas (raw)](#cadenas-crudas-raw)  
  * [Cadenas de bytes](#cadenas-de-bytes)  
* [Codificación de caracteres](#codificaci%C3%B3n-de-caracteres)  
  * [Unicode](#unicode)  
  * [Código ASCII](#c%C3%B3digo-ascii)  
  * [Conversión a hexadecimal](#conversi%C3%B3n-a-hexadecimal)  
  * [La función chr()](#la-funcion-chr)  
  * [La función ord()](#la-funcion-ord)  
  * [Codificación UTF-8](#codificaci%C3%B3n-utf8)  
  * [Método encode()](#m%C3%A9todo-encode)  
  * [Método decode()](#m%C3%A9todo-decode)  
* [Métodos de cadena](#m%C3%A9todos-de-cadena)  
* [Slice: Extrayendo subcadenas a partir de las posiciones](#slice-extrayendo-subcadenas-a-partir-de-las-posiciones)  
  * [Acceso a caracteres individuales](#acceso-a-caracteres-individuales)  
  * [Acceso a caracteres fuera de rango](#acceso-a-caracteres-fuera-de-rango)  
  * [Acceso a subcadenas](#acceso-a-subcadenas)  
* [Códigos ANSI](#c%C3%B3digos-ansi)  
  * [Cursor a Home](#cursor-a-home)  
  * [Borrando la pantalla](#borrando-la-pantalla)  
  * [Cambiando el color del primer plano](#cambiando-el-color-del-primer-plano)  
  * [Cambiando el color del fondo](#cambiando-el-color-del-fondo)  
  * [Ocultando/mostrando el cursor](#ocultandomostrando-el-cursor)  
  * [Posicionando el cursor](#posicionando-el-cursor)  
  * [Desplazando el cursor](#desplazando-el-cursor)  
  * [Guardando/recuperando la posición del cursor](#guardandorecuperando-la-posici%C3%B3n-del-cursor)  
  * [Borrando una línea](#borrando-una-linea)  
  * [Borrado parcial de la pantalla](#borrando-parcial-de-la-pantalla)  
  * [Resumen de los códigos ANSI](#resumen-de-los-c%C3%B3digos-ansi)  
* [Mi módulo ANSI](#mi-m%C3%B3dulo-ansi)  
  * [Creando el módulo ansi.py](#creando-el-modulo-ansipy)  
  * [Usando el módulo ansi](#usando-el-m%C3%B3dulo-ansi)  
* [El módulo colorama](#m%C3%B3dulo-colorama)  
  * [Ejemplo de uso](#ejemplo-de-uso)  
  * [Importando con otro nombre](#importando-con-otro-nombre)  
  * [Atributos de estilo](#atributos-de-estilo)  
  * [Atributos del primer plano](#atributos-del-primer-plano)  
  * [Atributos del fondo](#atributos-del-fondo)  
  * [Uso de from ... import ...](#uso-de-from--import-)  
  * [Movimiento del cursor](#movimiento-del-cursor)  
* [El módulo curses](#el-m%C3%B3dulo-curses)  
  * [Puesta en marcha](#puesta-en-marcha)  
  * [Imprimiendo en colores](#imprimiendo-en-colores)  
  * [Ocultando/visualizando el cursor](#ocultandovisualizando-el-cursor)  
  * [Cambiando la posición del cursor](#cambiando-la-posicion-del-cursor)  
  * [Borrando la pantalla](#borrando-la-pantalla-1)  
  * [Cambiando el color del fondo](#cambiando-el-color-del-fondo-1)  
* [Otros módulos ANSI](#otros-m%C3%B3dulos-ansi)  
* [Conclusiones](#conclusiones)  
* [Autor](#autor)  
* [Licencia](#licencia)  
* [Enlaces](#enlaces)  

# Introducción

Una parte esencial de los ordenadores es su capacidad para **mostrar** los resultados de los programas. Si un ordenador no tuviese ninguna forma de mostrar resultados, o transmitirlos a cualquier otro dispositivo, sería un dispositivo inútil. En este sesión nos centraremos en cómo funciona este mecanismos de **mostrar información al usuario**, que denominamos **consola de salida**

Tras conocer sus fundamentos, empezaremos por lo más básico: mostrar mensajes en la pantalla. Profundizaremos en los conceptos implicados: cadenas de caracteres, caracteres, codificación, unicode...

Para hacer que los ejemplos sean más fáciles de entender, se introduce también el concepto de **módulo** y se presenta el **módulo time** que nos permite realizar esperas en segundos

En la última parte aprenderemos las bases de cómo se **cambian los colores** y cómo se **posiciona el cursor**. Lo haremos desde lo más básico: **códigos ANSI** y luego utilizaremos otros módulos de python que nos permiten generar salidas más complejas

Ahora que ya sabemos manejar el VSCode... ¡Empezamos nuestra aventura de **programar en python**!. Vamos primero a por los conceptos fundamentales

## La consola

Actualmente los **ordenadores** muestran la información de manera **gráfica**, y utilizamos ratones, pantallas táctiles y teclados virtuales para **interactuar con las aplicaciones**. Sin embargo, antes de la llegada de los escritorios gráficos, la comunicación entre el usuario y el ordenador se realizaba en **modo texto**, esto es, intercambiando **caracteres**

El usuario escribe **comandos** con el **teclado** y el ordenador responde imprimiendo mensajes en la **pantalla**. La **resolución típica** de las **pantallas de texto** era de **80x24**:  24 líneas de 80 caracteres cada una. Esa resolución se sigue manteniendo en los **terminales** gráficos actuales

El conjunto **teclado + pantalla** recibe el nombre de **Consola**. Es el dispositivo que usamos para comunicarnos con las **aplicaciones** en **modo texto**

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/Intro-01-consola.svg)   

## Pantalla en modo texto

Al **arrancar** los ordenadores retro, se inicia el **sistema operativo** y aparece una **pantalla en modo texto**. Tras introducir el nombre de usuario y el password, entramos en el sistema. Estamos en lo que se conoce como **la terminal** o **la línea de comandos**. Desde la terminal introducimos **comandos** para que los ejecute el sistema operativo. Es decir, la terminal es lo que nos permite **dialogar** con el sistema operativo

Aunque los ordenadores de ahora son gráficos, en las **máquinas Linux** todavía puedes acceder al modo texto. Por ejemplo, en **Ubuntu** puedes acceder a la terminal de texto pulsando las teclas **Ctrl+Alt+F3**

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/Intro-02-ubuntu-texto.png)  

Pulsando **Ctrl+Alt+F2** vuelves al entorno gráfico

## Terminales gráficos

Actualmente **los terminales son gráficos**. Son ventanas que se abren en el escritorio, y en su interior aparece la **línea de comandos**. Si tenemos la ventana seleccionada, el teclado sólo envía caracteres a ese terminal, y los mensajes devueltos por el sistema operativo se muestran sólo en esa ventana

En este pantallazo se muestra un terminal gráfico en mi ordenador con Ubuntu/Linux, donde se han escrito **varios comandos** para ver los ficheros y cambiar de directorios. Los comandos están señalados con una flecha en rojo

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/Intro-03-ubuntu-terminal.png)  

Los terminales gráficos imitan los antiguos terminales de texto. Y aunque podemos cambiar su resolución sin más que modificar el tamaño de la ventana, por defecto tienen una resolución de 80x24

Con el comando `tput lines cols` se muestra la resolución actual de la consola

```bash
obijuan@JANEL:~/Develop/Learn-python/wiki$ tput lines cols
24
80
```

## Consola de salida

La pantalla del terminal gráfico es nuestra **consola de salida**. Es el lugar por donde nuestros **programas en python** mostrarán los mensajes que se quieren enseñar al usuario

Cuando se **ejecutan** los programas en python **desde la terminal**, heredan esta consola de salida, que pasa a llamarse la **salida estándar**. Cuando se usa el comando `print` para generar un mensaje, se saca por su salida estándar. Todos los programas python tiene asociada esta salida estándar

Cuando se ejecutan los programas desde el entorno VSCode, la salida estándar está asociada a una **ventana del VSCode**. Pero desde el punto de vista del programa da igual. Simplemente se sacan mensajes por esta salida estándar

En esta sesión nos centraremos en el **manejo de la pantalla de texto** de nuestra consola de salida

Puedes encontrar **más información** sobre los terminales y su evolución en la [Sesión L1: Terminales: De la pluma al terminal](https://github.com/Obijuan/Learn-computers/wiki/Terminales)  

## El cursor

Cuando desde nuestros programas mandamos imprimir un mensaje en la consola de salida, ¿en qué posición de la pantalla sale?. Existe un elemento gráfico, llamado **cursor** que nos indica **la posición de pantalla activa**. Es la posición donde se va a imprmir el **siguiente carácte**r que se envíe. Esto es importante, porque la posición del cursor la podemos modificar, para así imprimir caracteres en diferentes lugares de la pantalla

Por defecto,  el cursor **avanza** una posición hacia la derecha cada vez que se imprime un carácter.  Una vez que alcanza el extremo derecho, pasa automáticamente al primer carácter de la **línea siguiente**. Si resulta que es la **linea inferior**, se hace un desplazamiento de la pantalla hacia arriba (scroll)

# Programa Hola Mundo

Llega el momento de programar. Empezamos por **el programa más sencillo posible**, que ya conocemos. Pero ahora utilizamos los conocimientos que tenemos para describirlo. La misión del programa "hola mundo" es **imprimir** la cadena `"Hola mundo"` en la **consola de salida**

* **Fichero**: 01-hola_mundo.py

```python
print("Hola mundo")
```

Ya sabemos utilizar el VSCode con python. Con esta herramienta **creamos** los ficheros python, los **editamos**, los **ejecutamos** y los **depuramos**. Todo esto ya lo vimos en la [sesión L1](https://github.com/Obijuan/Learn-python/wiki/L1:-Python-y-VScode)  

## Ejecución desde el terminal

En la [sesión L1](https://github.com/Obijuan/Learn-python/wiki/L1:-Python-y-VScode) también vimos cómo podemos configurar el VSCode para que el programa python se ejecute en una **terminal externo** (Configuración RUN File 2). Con externo nos referimos a uno que está fuera del VSCode

Para **ejecutarlo desde el terminal**, al margen del VSCode, lo que hacemos es abrir el terminal, situarnos en el directorio donde se encuentra el fichero `01-hola_mundo.py` y escribir este comando: `python 01-hola_mundo.py`

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/hello-world-01-terminal-externo.png)  

Desde el propio VSCode podemos llegar a este terminal sin tener que escribir en la línea de comandos. Hay que situarse sobre el fichero 01-hola_mundo.py, pulsar el botón derecho y seleccionar la opción **Open containing Folder**. Esto nos abre el explorador de ficheros local, que en mi caso es **Nautilus**. Dentro de nautilus pinchamos también el botón derecho y seleccionamos la opción **Open in Terminal**

En esta **animación** se muestra el proceso

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/hello-world-02-terminal-externo.gif)  

Los programas de python son **interpretados**. Por ello primero se ejecuta el intérprete de python y este a su vez ejecuta el programa en python

## Programa ejecutable en python

Hay una manera de crear un fichero **ejecutable** que se puede arrancar sin escribir primero `python3`. Este fichero ejecutable se comporta como cualquier otro

Este segundo ejemplo es el mismo "hola mundo" que el primero, pero ahora se puede convertir en ejecutable. Basta con añadir esta primera línea: `#!/usr/bin/env python3` 

* **Fichero**: 02-hola_mundo.py

```python
#!/usr/bin/env python3

print("Hola mundo 2")
```

Para convertirlo en ejecutable simplemente le damos permisos de ejecución con el comando `chmod +x 02-hola-mundo.py`  
Para ejecutarlo hay que escribir `./02-hola-mundo.py`

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/hello-world-03-ejecucion-directa.png)  

# Cadenas de caracteres

Los programas se comunican con el usuario mediante el envío de **mensajes** a la salida estándar, que se muestran en la consola de salida, en la posición del **cursor**. Estos mensajes de texto están compuestos por **caracteres**

Los caracteres se dividen en dos grandes grupos: **caracteres visibles** y **caracteres de control**

## Caracteres visibles

Los **caracteres visibles** son los que el usuario puede leer. Se trata de **Letras** (Mayúsculas y minúsculas), **Dígitos** (0-9), signos de puntuación (punto, punto y coma, dos puntos, paréntesis...), símbolos para operaciones (más, menos, asterisco...), etc. Los emoticonos también son caracteres válidos, así como el resto de caracteres gráficos

Agrupando los caracteres construimos los **mensajes de texto**. Cuando los delimitamos por comillas dobles (`"`) o simples (`''`) obtenemos las **cadenas de caracteres**

Hay un ejemplo de cadena que ya conocemos, la que hemos usado en el programa Hola mundo: `"Hola Mundo"`. Estas cadenas se denominan **literales** (porque son cadenas constantes)

Para mostrar cadenas de caracteres por la salida estándar utilizamos la intrucción **print()**, que ya conocemos

En este ejemplo se imprimen **2 cadenas de caracteres literales**: "Esto es una prueba...😀" y "✅PROBANDO!!!"

* **Fichero**: 03-cadena-literal.py

```python
#!/usr/bin/env python3

print("Esto es una prueba...😀")
print("✅PROBANDO!!!")
``` 

Esta es la **salida** en la **consola integrada** del Visual Code:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/cadenas-01-Ej-03.png)  

Observamos que cada cadena literal se ha impreso en la consola en **líneas diferentes**

## Caracteres de control

El otro grupo de caracteres son los de **control**, que NO están asociados a una representación gráfica, sino a una **acción de control** de la consola de salida. Estos caracteres, cuando se envían a la consola de salida, modifican su comportamiento

Un ejemplo es el carácter de control de **salto de línea**, que se representa con este símbolo: `\n`. Cuando la consola recibe este carácter provoca que el **cursor** se sitúe en el extremo izquierdo de la línea siguiente

Esto nos permite crear cadenas literales que contengan saltos de línea en su interior. Por ejemplo la cadena `"PRIMERA LINEA\nSEGUNDA LINEA"` provoca que se imprima el mensaje en dos líneas separadas

Otro ejemplo de carácter de control es el de **tabulación**, que se representa como `\t`. Cuando la consola recibe este carácter avanza el cursor hacia la derecha hasta alcanzar el comienzo de la siguiente región

En este ejemplo se usan los caracteres de control `\n` y `\t`

* **Fichero**: 04-caracteres-control.py

```python
#!/usr/bin/env python3

print("PRIMERA LINEA\nSEGUNDA LINEA")
print("Campo1\tCampo2")
print("1\t2")
print("10\t20")
``` 

Esta es la salida en la consola:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/cadenas-02-Ej-04.png)  

Observamos cómo los números se han distribuido en dos regiones. Ambas están separadas por un tab. Los números se alinean a la izquierda de cada región

## Concatenación de cadenas literales

Dos cadenas literales separadas por espacios se consideran como si fuesen la misma cadena única. Por ejemplo si tenemos estas dos cadenas `"Hola " "Mundo"`, es equivalente a tener sólo una cadena: `"Hola Mundo"`

Esto nos permite escribir mensajes multilínea con un único **print()**

Si queremos escribir un mensaje de varias líneas tendríamos estas posibilidades.

1. Utilizar un *print* por cada línea

```python
  print("LINEA 1")
  print("LINEA 2")
  print("LINEA 3")
```

2. Utilizar un único print con una única cadena

```python
  print("LINEA 1\nLINEA 2\n LINEA 3\n")
```
3. Dividir la cadena anterior en 3 subcadenas, para mejorar la legibilidad

```python
  print("LINEA 1\n"
        "LINEA 2\n"
        "LINEA 3\n")
```

En el ejemplo 5 lo vemos en funcionamiento

* **Fichero**: 05-cadenas-lit-concat.py

```python
#!/usr/bin/env python3

# -- Una cadena formada por dos subcadenas concatenadas
print()
print("Hola " "Mundo")
print("───────" "───────")
print()

# -- Multilineas con la opción 1
print("LINEA 1")
print("LINEA 2")
print("LINEA 3")
print()

# -- Multilineas con la opción 2
print("LINEA 1\nLINEA 2\nLINEA 3\n")

# -- Multilíneas con cadenas literales concatenadas
print("LINEA 1\n"
      "LINEA 2\n"
      "LINEA 3\n")
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/cadenas-03-Ej-05.png)  

## Cadenas multilíneas

Existe otra manera de imprimir mensajes multilinea, utilizando como delimitador 3 comillas simples (`"""`). Las cadenas delimitadas de esa forma pueden contener directamente varias líneas, sin tener que poner explícitamente el carácter `\n`

Este es un ejemplo de cadena multilínea

```python
"""LINEA 1
LINEA 2
LINEA 3
"""
```

Lo que se imprime son las 3 líneas del apartado anterior:

```
LINEA 1
LINEA 2
LINEA 3
```

Para hacerlo más legible podríamos definir la cadena de esta manera:

```python
"""
LINEA 1
LINEA 2
LINEA 3
"""
```

Sin embargo esto genera un salto de línea antes de la primera línea (El que está detrás de `"""`). El mensaje impreso sería ahora este:

```

LINEA 1
LINEA 2
LINEA 3
```

Se puede ignorar ese salto de línea colocando el carácter `\` tras las tres comillas:

```python
"""\
LINEA 1
LINEA 2
LINEA 3
"""
```

Todo esto se resumen en el ejemplo 6

* **Fichero**: 06-cadenas-multilinea.py

```python
#!/usr/bin/env python3

# -- Todas estas impresiones en consola producen
# -- el mismo resultado
print("""LINEA 1
LINEA 2
LINEA 3
""")

print("""\
LINEA 1
LINEA 2
LINEA 3
""")

print(
    """\
LINEA 1
LINEA 2
LINEA 3
""")

# -- Si no se pone \, se añade el \n tras """"
print("""
LINEA 1
LINEA 2
LINEA 3
""")
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/cadenas-04-Ej-06.png)  

## Cadenas formateadas

Las cadenas formateadas nos permiten crear una cadena a partir de **variables**. Estas variables se meten dentro de la propia cadena como **parámetros**. Las cadenas formateadas comienzan por `f"` o `f'`

En el ejemplo 7 vemos estas cadenas en funcionamiento. Primero se definen las variables, y luego se construye una cadena formateada con todas ellas. Esta cadena se imprime en la consola

* **Fichero**: 07-cadenas-format.py

```python
#!/usr/bin/env python3

# ----------------------------------
# -- Ejemplo de cadena formateada
# ----------------------------------

# -- Definimos las variables
v1 = 1
v2 = 1
suma = v1 + v2
resta = v1 - v2

# -- Cadena formateada
cad = f"La suma de {v1} + {v2} es {suma}"

# -- Imprimimos la cadena
print(cad)

# -- La cadena formateada se puede poner dentro de
# -- la instruccion de print
print(f"La resta de {v1} menos {v2} es {resta}")
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/cadenas-05-Ej-07-format.png)  

## Longitud de las cadenas, en caracteres

Las cadenas están formadas por caracteres, visibles o de control. La función `len()` devuelve **la longitud en caracteres** de una cadena. Da igual el tipo de caracteres que tenga la cadena: emojis, letras acentuadas, letras normales, números... Cada carácter cuenta como 1

* **Fichero**: 08-len-car.py

```python
#!/usr/bin/env python3

# -- Cadenas de pruebas
cad1 = "1234"
cad2 = "1234" "5678"
cad3 = "😀😎😉"
cad4 = "ñoño"
cad5 = "áéíóú"
cad6 = "Hola\n"

# -- Obtener las longitudes
len1 = len(cad1)
len2 = len(cad2)
len3 = len(cad3)
len4 = len(cad4)
len5 = len(cad5)
len6 = len(cad6)

# -- Mostrar resultados
print()
print(f"Cadena {cad1} --> Longitud: {len1}")
print(f"Cadena {cad2} --> Longitud: {len2}")
print(f"Cadena {cad3} --> Longitud: {len3}")
print(f"Cadena {cad4} --> Longitud: {len4}")
print(f"Cadena {cad5} --> Longitud: {len5}")
print(f"Cadena {cad6} --> Longitud: {len6}")
print()
```
Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/cadenas-06-Ej-08-len.png)  

En el último ejemplo nos fijamos que la longitud de "Hola" es de 5, porque se está contando también el carácter de salto de línea

## Tipo str

Las **cadenas** son uno de los tipos básicos de python. Para conocer de qué tipo es una constante o una variable utilizamos la palabra reservada `type()`

Si lo que le pasamos como argumento a type es una cadena, responde con `<class 'str'>`. Nos indica que el elemento pertenece a la clase str (que es la que define el tipo str)

Esto lo podemos probar directamente desde dentro del intérprete de python, que se ejecuta en el terminal de VSCode. Ejecutamos el comando `type("Hola")`, al que le estamos pasando como parámetro una cadena literal

```python
(.venv) obijuan@JANEL:~/Develop/Learn-python$ python
Python 3.12.3 (main, Feb  4 2025, 14:48:35) [GCC 13.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> type("Hola")
<class 'str'>
>>>
```
## El operador *

El operador `*` se usa para construir una nueva cadena formada por la **repetición** de la cadena original. Así por ejemplo, la cadena `"H" * 3` se transforma en una cadena que tiene 3 caracteres `H`: "HHH"

* **Fichero**: 09-operador-asterisco.py

```python
#!/usr/bin/env python3


print()
# -- Imprimir la cadena "Hola" 3 veces
print("Hola " * 3)

# -- Subrayado de 40 caracteres
print("─" * 40)

cad = "El operador * mola mucho!!"

# -- Imprimir un mensaje y subrayarlo
print(f"{cad}")
print('─' * len(cad))
```

Este es e resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/cadenas-07-Ej-09-asterisco.png)  

# El módulo time

Aunque esta sesión es sobre la **consola de salida**, vamos a introducir el **módulo time**, que lo necesitaremos en los ejemplos de la siguiente sección

La función **print** que hemos estado usando hasta ahora forma parte del **núcleo** del lenguaje python, y por eso la podemos utilizar directamente. Es una **función primitiva**

Sin embargo, hay muchas otras funciones que se encuentran en **módulos** separados. Para utilizar estas funciones tenemos primero que **importar** el módulo. Lo hacemos con la palabra reservada `import`

## La función sleep

En el módulo `time` hay varias funciones definidas. Una de ellas es `sleep(n)` que nos permite **hacer una pausa** de `n` segundos. Para utilizarla importamos el módulo `time` con `import time`. Para acceder a **sleep** utilizamos la notación `time.sleep()`

En este ejemplo se imprimen 4 cadenas "Hola", a razón de una por segundo

* **Fichero**: test-time.py

```python
#!/usr/bin/env python3

# -- Importar el módulo time
import time


# -- Imprimir primer mensaje
print()
print("hola")

# -- Esperar un segundo
time.sleep(1)

# -- Imprimir el segundo mensaje
print("hola")

# -- Esperar otro segundo
time.sleep(1)

# -- Imprimir tercer mensaje
print("hola")

# -- Hacer la última pausa
time.sleep(1)

# -- Imprimir el cuarto mensaje
print("hola")
print()
```
En esta **animación** se muestra el resultado

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/time-01-ej.gif)  


# La función PRINT


La función **print** ya la conocemos y la hemos estado usando en los ejemplos anteriores. Vamos a analizar qué otros parámetros tiene

## Parametro sep: separador de elementos

Podemos imprimir todos los elementos que queramos, pasándolos como argumentos separados por una coma (`,`). Estos elementos no sólo pueden ser cadenas (con o sin formato), sino cualquier otra variable, de cualquier tipo. Por defecto, los diferentes elementos se imprimen usando como separador un espacio

Sin embargo esto lo podemos modificar cambiando el valor del parámetro `sep`, que por defecto vale `" "` (Un espacio en blanco)

En este ejemplo se muestra 4 elementos, primero usando el separador por defecto (espacio) y luego usando como separador una coma (`,`)

* **Fichero**: 10-operador-sep.py

```python
#!/usr/bin/env python3

cad1 = "Cadena1"
cad2 = "Cadena2"
num = 5

# -- Imprimir diferentes objetos usando el separador
# -- por defecto (un espacio)
print("Probando", cad1, num, cad2)

# -- Imprimir los mismos objetos pero usando como
# -- separador una coma (,)
print("Probando", cad1, num, cad2, sep=",")
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/print-01-Ej-10-sep.png)  

## Parametro end: terminador de líneas

Cuando la instrucción print ha terminado de imprimir todos los elementos pasados como parámetros, añade un **carácter final de terminación**, que por defecto es `\n` (Salto de línea). Es decir, que por defecto, print imprime un mensaje y realiza un **salto de línea**, para que el siguiente print se produzca en la siguiente línea

Sin embargo, con el parámetro `end` podemos indicar que se escriba otro carácter diferente al final, o incluso que no se escriba ninguno

* **Fichero**: 11-print-end.py

```python
#!/usr/bin/env python3

print()
print("Terminador de línea por defecto:")
print("Hola")
print("Mundo")

print()
print("Impresiones sin terminador")
print("Hola", end='')
print("Mundo")

print()
print("Impresiones con Otro terminador")
print("Hola", end='*')
print("Mundo")
print()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/print-02-Ej-11-end.png)  

## El buffer de salida

La impresiones de mensajes en la pantalla se realizan a través del **sistema operativo**. La instrucción `print` envía la cadena de caracteres al sistema operativo, y éste la procesa **carácter a carácter**. Pero en vez de imprimir carácter a carácter, el sistema operativo los almacena en un **buffer**

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/print-03-buffer.svg)   

Cuando se recibe el carácter `\n` (salto de línea) el sistema operativo vuelca el buffer en la pantalla, imprimendo toda la cadena "de golpe". Esto se hace así para que sea más eficiente

En esta **animación** se muestra el funcionamiento. Los caracteres se almacenan en el buffer según llegan, y sólo cuando se recibe `\n` se envían a la pantalla

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/print-04-buffer-anim.gif)   

Así, el **carácter de control** `\n` tiene 2 funciones. Por un lado provoca que se **vacíe el buffer**, mostrando todos los caracteres en la pantalla. Por otro hace que el **cursor avance** a la siquiente línea y se sitúe en su comienzo

El buffer también se vacía, y se vuelca en la pantalla, cuando recibe la orden **flush**

## El parámetro flush

En cualquier momento, sin necesidad de que llegue un carácter `\n`, si se hace un **print** con el parámetro `flush` a `True`, se vuelca el buffer en la pantalla (y se vacía)

Esto resulta útil para crear barras de progreso o **animaciones**

Para entender el funcionamiento de print, su buffer y el efecto de **flush** vamos a hacer un experimento. Queremos crear una barra de progreso formada por 4 caracteres `*`. Cada segundo se imprime uno. De esta forma deberíamos ver cómo van apareciendo asteriscos de izquierda a derecha, uno por segundo

Como los queremos imprimir todos en la misma línea, eliminamos el final de línea con el parámetro `end=''`. Este es el programa:

* **Fichero**: 12-print-progress-no-flush.py

```python
#!/usr/bin/env python3

import time

# -- Imprimir un carácter, sin salto de línea
print('*', end='')

# -- Pausa
time.sleep(1)

# -- Lo mismo: Impresión + pausa
print('*', end='')
time.sleep(1)

# -- Impresión + pausa
print('*', end='')
time.sleep(1)

# -- Impresión + pausa
print('*', end='')
time.sleep(1)

print()
```

En esta **animación** vemos el funcionamiento:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/print-05-progess-bar-anim.gif)  

¿Qué está pasando? ¡¡No vemos la barra de progreso!!  

El problema está en el **buffer**. Según se imprimen los caracteres, como no llega el carácter `\n` porque lo hemos eliminado, los caracteres se están guardando en el buffer a razón de 1 por segundo, PERO NO SE MUESTRAN EN PANTALLA

¿Cómo lo solucionamos?. En cada impresión de carácter hay que añadir el parámetro `flush=True` para que el buffer se vuelque en la pantalla, y se vea el carácter. Este es el nuevo programa

* **Fichero**: 13-print-progress.py

```python
#!/usr/bin/env python3

import time

# -- Imprimir un carácter, sin salto de línea
print('*', end='', flush=True)

# -- Pausa
time.sleep(1)

# -- Lo mismo: Impresión + pausa
print('*', end='', flush=True)
time.sleep(1)

# -- Impresión + pausa
print('*', end='', flush=True)
time.sleep(1)

# -- Impresión + pausa
print('*', end='', flush=True)
time.sleep(1)

print()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/print-06-progess-bar-anim.gif)  

¡Ahora si! Cada vez que se imprime un asterisco se visualiza en la pantalla, y hasta que no pasa un segundo no se muestra el siguiente. Ya sabemos cómo utilizar el parámetro `flush`. Nos resultará muy útil de ahora en adelante

# Cadenas de caracteres II

Ya conocemos las cadenas de caracteres **normales** y las **formateadas**. Por ejemplo `"Hola"` es una cadena de texto normal, formada por 4 caracteres, mientras que `f'valor: {a}'` es una **cadena de texto formateada**. A priori no sabemos su valor concreto, sino que depende de la variable `a`, que puede ser otra cadena, un número o cualquier otro objeto

Veremos dos nuevos tipos de cadenas: las **cadenas tipo raw** (crudas) y las **cadenas tipo byte**

## Carácter especial \

El carácter `\` es **especial**. Se denomina **carácter de escape** (no confundir con la secuencia de escape que veremos más adelante). Es el carácter que usamos para definir otros **caracteres especiales**, como por ejemplo el **salto de línea** `\n` o la **tabulación** `\t`

¿Qué ocurre si intentamos imprimir únicamente este carácter?. Vamos a probarlo. Abrimos el intérprete de python. Esto es lo que ocurre

```python
(.venv) obijuan@JANEL:~/Develop/Learn-python$ python
Python 3.12.3 (main, Feb  4 2025, 14:48:35) [GCC 13.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> print("\")
  File "<stdin>", line 1
    print("\")
          ^
SyntaxError: unterminated string literal (detected at line 1)
>>> 
```

Se produce un error. Esto es debido a que `\` es especial. Tras este carácter se espera que venga otro, que define el carácter final a mostrar. ¿Cómo podemos entonces imprimir sólo el carácter `\`? Hay que utilizar esta secuencia especial: `\\`:

```python
Python 3.12.3 (main, Feb  4 2025, 14:48:35) [GCC 13.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> print("\\")
\
>>>
```

En la siguiente **tabla** se definen algunos de los **caracteres especiales**:

| Secuencia | Carácter que representa | Descripción |
|-----------|-------------------------| ------------|
| `\\`        |  `\`                    | Barra invertida |
| `\"`        |  `"`                    | Comillas dobles |
| `\n`        |  `\n`                   | Salto de liena  |
| `\r`        |  `\r`                   | Retorno de carro |
| `\t`        |  `\t`                   | Tabulación horizontal |
| `\b`        |  `\b`                   | Backspace: Retroceso del cursor |


Utilizando el carácter `\` también podemos definir cualquier otro carácter por su **código**. Por ejemplo, el carácter `A` tiene asignado el código 0x41. También lo podemos especificar como `\x41`. Así, el comando `print('\x41')` imprime el carácter `A` en la consola:

```python
(.venv) obijuan@JANEL:~/Develop/Learn-python$ python
Python 3.12.3 (main, Feb  4 2025, 14:48:35) [GCC 13.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> print("\x41")
A
>>>
```

En este ejemplo utilizamos el carácter especial `\b` para generar una animación de una cuenta atrás desde 3 hasta 0. Antes de imprimir un dígito se imprime el carácter de retroceso `\b` para que el cursor retroceda un carácter y el siguiente número se sobreescriba sobre el anterior

* **Fichero**: 14-print-countdown.py 

```python
#!/usr/bin/env python3

import time

# -- Imprimir primer digito de la cuenta atrás
# -- Y retroceder el cursor una posición
print('3', end='', flush=True)

# -- Pausa
time.sleep(1)

# -- Imprimir segundo dígito de la cuenta atrás
print('\b2', end='', flush=True)
time.sleep(1)

# -- Impresión tercer dígito de la cuenta atrás
print('\b1', end='', flush=True)
time.sleep(1)

# -- Impresión + pausa
print('\b0', end='', flush=True)
time.sleep(1)

print()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/print-07-countdown-anim.gif)  

## Cadenas crudas (raw)

Las **cadenas crudas** (raw) ignoran el carácter de espape `\` y lo tratan como un carácter normal. Se identifican mediante el prefijo `r` al comienzo de la cadena. Por ejemplo, vamos a imprimir la cadena cruda `r'\n'`:

```python
>>> print(r'\n')
\n
>>>
```

Observamos que NO SE IMPRIME UN SALTO DE LÍNEA, sino los caracteres `\` y `n`

Vamos a probar más ejemplos:

```python
>>> print(r'Comandos especiales: \x41 \n \r \t \b')
Comandos especiales: \x41 \n \r \t \b
```

## Cadenas de bytes

Para comunicarnos con el usuario utilizamos las **cadenas normales** que ya conocemos. Están formadas por **caracteres**. Sin embargo, cuando estamos trabajando con **sistemas empotrados** o a **bajo nivel** nos interesa conocer el **tamaño real en bytes** de las cadenas. También, la mayoría de periféricos a bajo nivel, como el puerto serie, trabajan a nivel de bytes. Lo que se recibe desde estos dispositivos son **cadenas de bytes**. En realidad no son más que bytes concatenados, uno detrás de otro

En python las cadenas de bytes empiezan por el prefijo `b'`. Por ejemplo, tras la lectura de datos de un periférico, podemos obtener una cadena de bytes como esta: `b'\x00\x40\x5A'`. Si calculamos su longitud nos devolverá 3:

```python
(.venv) obijuan@JANEL:~/Develop/Learn-python$ python
Python 3.12.3 (main, Feb  4 2025, 14:48:35) [GCC 13.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> cad = b'\x00\x40\x5A'
>>> len(cad)
3
>>> 
```

# Codificación de caracteres

Los humanos usamos los **caracteres** para construir palabras y frases. Para nosotros son **símbolos gráficos**, que podemos escribir sobre superficies como papel, pizarra, etc... Sin embargo, los ordenadores sólo trabajan internamente con **números**. Todo, absolutamente todo, se tiene que convertir a números para que los ordenadores lo procesen. Las imágenes son números. Los sonidos son números. Las aplicaciones son números... **¡los caracteres son números!**

Esta representación de caracteres mediante números la llamamamos **codificación**. ¿Qué número le corresponde a cada carácter? Depende del **sistema de codificación** empleado. Se han creado muchos a lo largo de la historia de la informática, pero actualmente hay un estándard internacional adoptado por todos: [el unicode](https://es.wikipedia.org/wiki/Unicode)  

## Unicode

El estándard [unicode](https://es.wikipedia.org/wiki/Unicode) define más de **medio millón de símbolos**. Incluye los caracteres de todas las lenguas, números, símbolos matemáticos, emoticonos, símbolos para dibujar recuadros...

Unicode asigna un **nombre** a cada carácter y un **código**, denominado **punto de código** (code point). Los puntos de código se denotan mediante el prefijo `U+` seguido del código en hexadecimal

Estos son algunos ejemplos de caracteres y sus **puntos de código** correspondientes

| Caracter | Punto de código | Descripción |
|----------|-----------------|-------------|
|  \n      |    U+000A       | Salto de línea (No visible)  |    
|  A       |    U+0041       | Letra A mayúscula            |
|  a       |    U+0061       | Letra a minúscula            |
|  Ñ       |    U+00D1       | Letra Ñ mayúscula            |
|  á       |    U+00E1       | Letra a acentuada            |
|  ñ       |    U+00F1       | Letra ñ minúscula            |
|  ─       |    U+2500       | Línea horizontal. Dibujo de recuadros |
|  ░       |    U+2591       | Carácter de relleno          |
| 🙂       |    U+1F642      | Emijo: carita sonriente      |

En este enlace se puede encontrar la **tabla completa** con TODOS los caracteres unicode: https://symbl.cc/es/unicode-table/

## Código ASCII

El **código ASCII** fue el primer estándar para la representación de los caracteres. Es un código de **7 bits** (que permite representar 128 caracteres). Los 32 primeros caracteres (del 0 al 31) son **caracteres de control** (no visibles). Incluye las letras  minúsuculas, mayúsculas, números, operaciones matemáticas y símbolos de puntuación. NO INCLUYE la ñ ni los caracteres con acento

El código ASCII **está integrado en Unicode**, en los primeros 128 puntos de código (U+0000 hasta U-007F). Se ha hecho así para que sean compatibles

Puedes encontrar más información sobre el código ASCII en el apartado [Código ascii](https://github.com/Obijuan/Learn-computers/wiki/Terminales#c%C3%B3digo-ascii) del Cuaderno Técnico sobre terminales: De la pluma al terminal

## Conversión a hexadecimal

La función **print**, por defecto, imprime los números en **formato decimal**. Así por ejemplo, si inicializamos la variable con el valor `0xFF` (que es 255 en decimal), y luego la imprimimos con print, se obtiene el valor `255`

```python
(.venv) obijuan@JANEL:~/Develop/Learn-python$ python
Python 3.12.3 (main, Feb  4 2025, 14:48:35) [GCC 13.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> var = 0xFF
>>> print(var)
255
>>>
```

En los ejemplos de las siguientes secciones necesitamos **mostrar números en hexadecimal**. Esto se puede hacer de dos formas

* Por un lado podemos utilizar la función `hex()`. Devuelve una cadena con el número convertido a hexadecimal. Como parte de la cadena se añade el prefijo `0x`

```python
>>> hex(255)
'0xff'
>>> hex(10)
'0xa'
>>>
```

* Por otro lado se pueden utilizar **cadenas f**. Tras el nombre de la variable a imprimir, se coloca el sufijo `:x`, que significa que se imprima el valor en hexadecimal. Si se utiliza el sufijo `:X` (x en mayúsculas) se imprime el número en hexadecimal pero utilizando caracteres en mayúsculas. Con este método no se imprime el prefijo `0x`

```python
>>> var1 = 255
>>> var2 = 28
>>> print(f"{var1:X}, {var1:x}")
FF, ff
>>> print(f"{var2:X}, {var2:x}")
1C, 1c
>>>
```

## La funcion chr()

La función `chr()` forma parte del núcleo de python, por lo que no es necesario importar ningún módulo para utilizarla. Esta función toma como entrada un **punto de código unicode** y devuelve una **cadena** con el carácter unicode correspondiente

En este ejemplo se parte de los códigos 0x41, 0xD1, 0x2591, 0x1F642, que se corresponden con los caracteres `A`, `Ñ`, `░` y `🙂` respectivamente. Estos códigos se convierten al carácter correspondiente mediante `chr()` y se imprimen en la consola

* **Fichero**: 15-unicode-chr.py

```python
#!/usr/bin/env python3

# -- Código UNICODE
cod1 = 0x41
cod2 = 0xD1
cod3 = 0x2591
cod4 = 0x1F642

# -- Obtener una cadena con el carácter correspondinete
# -- a ese punto de código unicode
str1 = chr(cod1)
str2 = chr(cod2)
str3 = chr(cod3)
str4 = chr(cod4)

print("\nCodigos UNICODE")
print(f"• U+{cod1:X} ➜ {str1}")
print(f"• U+{cod2:X} ➜ {str2}")
print(f"• U+{cod3:X} ➜ {str3}")
print(f"• U+{cod4:X} ➜ {str4}")
print()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/unicode-01-Ej-15-chr.png)  

## La funcion ord()

La **función ord()** es la inversa de `chr()`. Es también una función del núcleo de python, que se puede usar sin tener que importar ningún módulo adicional. Se le pasa como argumento una cadena con un carácter y devuelve el punto de código unicode

En este ejemplo se parte de los mismos caracteres anteriores, y se calculan sus códigos, que se imprimen en hexadecimal

* **Fichero**: 16-unicode-ord.py 

```python
#!/usr/bin/env python3

# -- Caracteres
car1 = 'A'
car2 = 'Ñ'
car3 = '░'
car4 = '🙂'

# -- Calcular su código unicode
cod1 = ord(car1)
cod2 = ord(car2)
cod3 = ord(car3)
cod4 = ord(car4)

print("\nCodigos UNICODE")
print(f"• {car1} ➜ U+{cod1:X}")
print(f"• {car2} ➜ U+{cod2:X}")
print(f"• {car3} ➜ U+{cod3:X}")
print(f"• {car4} ➜ U+{cod4:X}")
print()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/unicode-02-Ej-16-ord.png)  

## Codificación UTF8

El código UNICODE es **Abstracto**. Asigna un número a cada carácter. Sin embargo, este número **NO SE USA** directamente para representar los caracteres. Se transforma a otro código más adecuado. Uno de los más extendidos y utilizados es lo que se conoce como [codificación UTF-8](https://es.wikipedia.org/wiki/UTF-8)  

La mayoría de los caracteres se pueden representar con el código ASCII, es decir, que sólo se necesita 1 byte para su prepresentación. Por eso, en UTF-8 los caracteres del código ascii se codifican con sus correspondientes código ASCII. El resto de caracteres se codifican con más de 1 byte. Veamos un ejemplo:

| Caracter | Código Unicode | UTF8                | Tamaño UTF8 |
|----------|----------------|---------------------|-------------|
|   A      |  U+0041        | 0x41                | 1 byte      |
|   Ñ      |  U+00D1        | 0xc3 0x91           | 2 bytes     |
|   ░      |  U+2591        | 0xe2 0x96 0x91      | 3 bytes     |
|   🙂     |  U+1F642       | 0xf0 0x9f 0x99 0x82 | 4 bytes     |

Como vemos, hay caracteres que ocupan 1 byte, 2 bytes, 3 bytes ó 4 bytes

## Método encode()

Las cadenas tienen un **método** llamado `encode()` que genera una **cadena nueva de bytes** con la codificación indicada. Si no se indica nada, por defecto se codifica en UTF8

En este ejemplo almacenamos la cadena `"Hola🙂"` en la variable `cad`, la convertimos a cadena de bytes y calculamos su **Longitud en bytes**

```python
>>> cad = "Hola🙂"
>>> cad.encode()
b'Hola\xf0\x9f\x99\x82'
>>> len(cad.encode())
8
>>> 
``` 

Cuando estamos trabajando a bajo nivel, y queremos por ejemplo enviar una cadena a un dispositivo externo por el puerto serie, hay que convertir la cadena primero a bytes, y luego enviar los bytes uno a uno. Esa es la principal utilidad del método **encode()**

## Método decode()

El método **decode()** es el contrario a **encode()**. Convierte una cadena de bytes a su equivalente cadena normal. Su principal utilidad es para obtener cadenas recibidas de un dispositivo externo por puerto serie. Lo que se reciben son los bytes, y con el método **decode()** se convierten en su cadena correspondiente

```python
>>> cad = b'Hola\xf0\x9f\x99\x82'
>>> cad.decode()
'Hola🙂'
>>>
```

# Métodos de cadena

Cuando definimos una cadena, bien literal o bien mediante una variable de tipo `str`, disponemos de una serie de **métodos** para crear cadenas nuevas a partir de ellas

Por ejemplo, si tenemos la cadena "hola", podemos obtener su correspondiente cadena en mayúsculas aplicando directamente el método `upper()`. Desde el intérprete de python lo probamos fácilmente:

```python
(.venv) obijuan@JANEL:~/Develop/Learn-python$ python
Python 3.12.3 (main, May 26 2025, 18:50:19) [GCC 13.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> "hola".upper()
'HOLA'
>>>
```
En esta tabla se han resumido algunos de los métodos más importantes, aunque hay muchos más:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/string-methods-01.svg)  

Los métodoso `upper()` y `lower()` permiten pasar la cadena a mayúsculas o minúsculas respectivamente.  Mediante `strip()` eliminamos los caracteres en blanco sobrantes que rodean a una cadena: espacios, tabuladores, saltos de línea...

Los métodos `starswith()` y `endswith()` nos permiten comprobar si una cadena empieza o termina por una subcadena dada. El resultado es de tipo **booleano**: True o False. Aunque todavía no hemos usados los tipos booleanos 

El método `split()` divide una cadena en subcadenas, utilizando como separador por defecto los espacios, pero podemos especificar otra subcadena como separador. Nos devuelve una lista con las subcadenas. Las listas no las hemos visto todavía, las veremos más adelante

Con `join()` hacemos lo contrario. Definimos la cadena que queremos utilizar como **unión** de otras subcadenas. Como argumento hay que pasar una lista con las subcadenas que queremos unir

Si necesitamos sustituir una subcadena por otra, usamos el método `replace()`. Por último, con el método `find()` podemos encontrar subcadenas dentro de cadenas. Lo que nos devuelve la posición de la subcadena dentro de la cadena, siendo `0` la posición del primer carácter. Devuelve el valor `-1` si la subcadena NO se ha encontrado. 

Las posiciones de los caracteres dentro de las cadenas las veremos en el siguiente apartado

* **Fichero**: 17-string-methods.py

```python
#!/usr/bin/env python3

# -- Definir cadenas para hacer pruebas
cad1 = "hola"
cad2 = "HOLA"
cad3 = "   Hola   "
cad4 = "hola mundo"
cad5 = "meta-circuito"

# -- Probar los métodos y mostrar los resultados
# -- en la consola
print()
print(f"'{cad1}'.upper() = '{cad1.upper()}'")
print(f"'{cad2}'.lower() = '{cad2.lower()}'")
print(f"'{cad3}'.strip() = '{cad3.strip()}'")
print(f"'{cad1}'.startwith('ho') = {cad1.startswith('ho')}")
print(f"'{cad1}'.startwith('ca') = {cad1.startswith('ca')}")
print(f"'{cad1}'.endswith('la') = {cad1.endswith('la')}")
print(f"'{cad1}'.endswith('hi') = {cad1.endswith('hi')}")
print(f"'{cad4}'.split() = {cad4.split()}")
print(f"'{cad5}'.split() = {cad5.split()}")
print(f"'{cad5}'.split('-') = {cad5.split('-')}")
print(f"'*'.join(['uno', 'dos']) = {'*'.join(['uno', 'dos'])}")
print(f"'{cad4}'.replace('mundo', 'py') = '{cad4.replace('mundo', 'py')}'")
print(f"'{cad4}'.find('xx') = {cad4.find('xx')}")
print(f"'{cad4}'.find('mun') = {cad4.find('mun')}")
print()
```
Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/string-methods-02.png)  

# Slice: Extrayendo subcadenas a partir de las posiciones

Cuando definimos cadenas, podemos acceder a fragmentos de ellas, con caracteres contiguos. El fragmento más pequeño posible es un único carácter

## Acceso a caracteres individuales

Los caracteres, dentro de una cadena, están numerados **comenzando por 0**. Así por ejemplo, si escribimos la cadena "HOLA🙂", la 'H' está en la posición 0, la 'O' en la 1 y así sucesivamente hasta el carácter '🙂' que está en la 4

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/slice-01-hola.svg)  

Lo probamos directamente en el intérprete de python:

```python
obijuan@JANEL:~$ python
Python 3.12.3 (main, Aug 14 2025, 17:47:21) [GCC 13.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> cad = "HOLA🙂"
>>> cad[0]
'H'
>>> cad[1]
'O'
>>> cad[2]
'L'
>>> cad[3]
'A'
>>> cad[4]
'🙂'
>>>
```

En este ejemplo lo mostramos en una animación. Se imprime un caracter cada vez

* **Fichero**: 18-slice-one-char.py

```python
#!/usr/bin/env python3
import time

# -- Definir cadenas para hacer pruebas
cad = "HOLA🙂"

# -- Imprimir el primer carácter
print(cad[0], end='', flush=True)

# -- Pausa
time.sleep(1)

# -- Imprimir segundo carácter, borrando el anterior
print(f'\b{cad[1]}', end='', flush=True)
time.sleep(1)

# -- Impresión tercer caracter
print(f'\b{cad[2]}', end='', flush=True)
time.sleep(1)

# -- Impresión cuarto caracter
print(f'\b{cad[3]}', end='', flush=True)
time.sleep(1)

# -- Imprimir el último carácter
print(f'\b{cad[4]}', end='', flush=True)
time.sleep(1)

print()
```

En esta **animación** se muestra en funcionamiento:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/slice-02-hola-anim.gif)  

También es posible acceder a los caracteres **en orden inverso**. El índice -1 se refiere al último carácter, el -2 al penúltimo y así sucesivamente

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/slice-03-hola.svg)  

Lo comprobamos en la consola de python, con este ejemplo:

```python
>>> cad = "HOLA🙂"
>>> cad[-1]
'🙂'
>>> cad[-2]
'A'
>>> cad[-3]
'L'
>>> cad[-4]
'O'
>>> cad[-5]
'H'
>>>
```
## Acceso a caracteres fuera de rango

Si se accede a una posición que está fuera de rango se produce la excepción `IndexError`

```python
>>> cad[4]
'🙂'
>>> cad[5]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: string index out of range
>>> cad[-5]
'H'
>>> cad[-6]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: string index out of range
>>>
```

Por ello, siempre que se accede a la lectura de un carácter, hay que asegurarse que el índice está dentro del rango

## Acceso a subcadenas

Dada una cadena podemos obtener una subcadena dentro de ella aportando los índices del carácter inicial (`i`) y final (`f`) usando la notación `cadena[i:f]`. La subcadena extraida se denomina `slice` (rodaja). En este ejemplo partimos de la cadena `HOLA🙂` y obtenemos la subcadena `HO`, que contiene solo los dos primeros caracteres

```python
>>> cad = "HOLA🙂"
>>> cad[0:2]
'HO'
```

>[!NOTE]
> El carácter final indicado en la rodaja NO forma parte de la subcadena

Observamos que NO se incluye el carácter indicado por el índice derecho. Estos son otros ejemplos de subcadenas:

```python
>>> cad = "HOLA🙂"
>>> cad[1:3]
'OL'
>>> cad[3:4]
'A'
>>> cad[-2:-1]
'A'
>>> cad[-3:-1]
'LA'
>>> cad[2:4]
'LA'
>>>
```

Si no se incluye el índice izquierdo, pero sí el derecho, se obtiene la subcadena que comienza en `0`. Si no se especifica el índice derecho pero sí el izquierdo, se obtiene la subcadena que llega hasta el final, como vemos en este ejemplo

```python
>>> cad = "HOLA🙂"
>>> cad[:3]
'HOL'
>>> cad[3:]
'A🙂'
>>> cad[:2]+cad[2:]
'HOLA🙂'
>>> 
```

En este ejemplo se utilizan las subcadenas para mostrar cómo el mensaje `HOLA` aparece por la derecha mostrándose los caracteres de izquierda a derecha. Se genera la **animación** de una cadena que se desplaza hacia la izquierda

* **Fichero**: 19-slice-moving-chars.py

```python
#!/usr/bin/env python3
import time

# -- Definir cadenas para hacer pruebas
cad = "    HOLA"

# -- Imprimir primer tramo
i = 0
print(cad[i:i+4], end='', flush=True)

# -- Pausa
time.sleep(1)

# -- Imprimir segundo tramo
i = 1
print('\b' * 4 + cad[i:i+4], end='', flush=True)

# -- Pausa
time.sleep(1)

# -- Imprimir tercer tramo
i = 2
print('\b' * 4 + cad[i:i+4], end='', flush=True)

# -- Pausa
time.sleep(1)

# -- Imprimir cuarto tramo
i = 3
print('\b' * 4 + cad[i:i+4], end='', flush=True)

# -- Pausa
time.sleep(1)

# -- Imprimir quinto tramo
i = 4
print('\b' * 4 + cad[i:i+4], end='', flush=True)

# -- Pausa
time.sleep(1)

print()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/slice-04-hola-anim.gif)  

## Subcadenas fuera de rango

A diferencia del acceso a los caracteres individuales usando un índice, en el caso de las slices NO SE PRODUCE UN ERROR. Si se lee una subcadena que cae fuera de la cadena, se devuelve la cadena nula ''

```python
>>> cad = "HOLA🙂"
>>> cad[3:8]
'A🙂'
>>> cad[8:12]
''
>>> 
```

NO se produce NINGUNA excepción

# Códigos ANSI

Los códigos ansi son cadenas de caracteres que al imprimirse en la consola permiten controlar su funcionamiento. Son como los **caracteres de control**, pero con formato de cadena. Con estos códigos podemos cambiar el color del texto que se imprime en la consola, mover el cursor a cualquier posición, borrar la pantalla...

Estos códigos tienen la característica de que empiezan por el carácter `\x1b` (Código de control ESC) seguido por `[`.  Esto indica el **comienzo de un commando**. A continuación se envía el **comando** en sí, que suelen ser números y letras con un formato determinado

Las pantallas de texto tienen típicamente un tamaño de 80 x 24: 24 líneas de 80 caracteres. El origen de la pantalla está en la parte superior izquierda, en las coordenadas (1,1):  Columna=1, fila=1

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/ansi-01-size.svg)  

## Cursor a Home


El cursor se lleva a la posición de origen (1,1) mediante el comando `ESC[H`. En este ejemplo se imprime el carácter '🙂' en la posición (1,1). Previamente se imprime la cadena "HOLA...". Antes de ejecutar el programa se presiona varias veces la tecla enter para que salgan unos cuantos prompts del sistema operativo y comprobar que efectivamente se imprime en home

Tras la impresión, el programa termina, el cursor pasa a la siguiente linea y el sistema operativo imprime otro prompt en la posición actual del cursor

* **Fichero**: 20-ansi-home.py

```python
#!/usr/bin/env python3

# -- Imprimir en la posicion actual actual del cursor
print()
print("HOLA......")

# -- Cursor a Home
print("\x1b[H", end='', flush=True)

# -- Imprimir mensaje en origen de la pantalla
print("🙂")
```
Este es el resultado

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/ansi-02-home.png)  

El cursor está en la línea 2

Para que el programa sea más legible, definimos la constante **HOME** a la que le asignamos el código ANSI de home:

```python
# --------- Codigos ANSI
# -- Llevar el cursor a la posicion (1,1)
HOME = "\x1b[H"
```

Para llevar el cursor a Home ejecutamos esto:

```python
# -- Cursor a Home
print(HOME, end='', flush=True)
```

## Borrando la pantalla

Para borrar la pantalla hay que usar 2 comandos ANSI. Con el primero se borra lo que hay desde el cursor hacia abajo, y desde el cursor hacia arriba. Pero la posición del cursor se queda donde está. Por ello aplicamos luego un HOME. Así logramos que se borre la pantalla y el cursor se posicione en el origen (1,1)

* **Fichero**: 22-ansi-cls.py

```python
#!/usr/bin/env python3

# --------- Codigos ANSI
# -- Llevar el cursor a la posicion (1,1)
HOME = "\x1b[H"

# -- Borrar la pantalla
CLEAR = "\x1b[2J"

# -- CLS: Borrar la pantalla y llevar cursor a home
CLS = CLEAR + HOME

# ------------------
# -- MAIN
# ------------------

# -- Borrar la pantalla
print(CLS, end='', flush=True)

# -- Impresion de prueba
print("🙂")
```

Cada vez que ejecutamos este programa se borra la pantalla y el cursor se sitúa en el origen

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/ansi-03-cls.png)  

## Cambiando el color del primer plano

El color de los mensajes impresos también se puede cambiar. Es lo que se denomina color del primer plano o **tinta**. En el siguiente programa de ejemplo se imprimen mensaje en los diferentes colores

Con el código ansi **DEFAULT** se vuelve a los atributos originales, los que trae el terminal al arrancar

* **Fichero**: 23-ansi-color-tinta.py

```python
#!/usr/bin/env python3

# ───────────────────────────────────────
#            CODIGOS ANSI
# ───────────────────────────────────────

# ── Llevar el cursor a la posicion (1,1)
HOME = "\x1b[H"

# ── Borrar la pantalla
CLEAR = "\x1b[2J"

# ── CLS: Borrar la pantalla y llevar cursor a home
CLS = CLEAR + HOME

# ─────────── COLORES ───────────
# ── Colores normales
GREY = "\x1B[30m"
RED = "\x1B[31m"
GREEN = "\x1B[32m"
YELLOW = "\x1B[33m"
BLUE = "\x1B[34m"
MAGENTA = "\x1B[35m"
CYAN = "\x1B[36m"
WHITE = "\x1B[37m"

# ── Colores brillantes
LGRAY = "\x1B[90m"
LRED = "\x1B[91m"
LGREEN = "\x1B[92m"
LYELLOW = "\x1B[93m"
LBLUE = "\x1B[94m"
LMAGENTA = "\x1B[95m"
LCYAN = "\x1B[96m"
LWHITE = "\x1B[97m"

# ──── Otros caracteres especiales
# ── Volver al color por defecto
DEFAULT = "\x1B[0m"


# ──────────────────────
# MAIN
# ──────────────────────
# ── Borrar pantalla
print(CLS, end='', flush=True)

# ── Imprimir mensajes en diferentes colores
print(GREY + "Mensaje en Gris")
print(LGRAY + "Mensaje en gris claro")

print(RED + "Mensaje en color rojo")
print(LRED + "Mensaje en Rojo claro")

print(GREEN + "Mensaje en color verde")
print(LGREEN + "Mensaje en color verde claro")

print(YELLOW + "Mensaje en color amarillo")
print(LYELLOW + "Mensaje en color amarillo claro")

print(BLUE + "Mensaje en azul")
print(LBLUE + "Mensaje en azul claro")

print(MAGENTA + "Mensaje en magenta")
print(LMAGENTA + "Mensaje en magenta claro")

print(CYAN + "Mensaje en Cyan")
print(LCYAN + "Mensaje en Cyan claro")

print(WHITE + "Mensaje en blanco")
print(LWHITE + "Mensaje en blanco claro")


# ── Imprimir mensaje normal
print(DEFAULT + "Este es un mensaje normal...")
print()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/ansi-04-color-tinta.png)  

## Cambiando el color del fondo

En este ejemplo se cambia el color del fondo. Los códigos ANSI se van acumulando, por eso los programas cada vez son más grandes

* **Fichero**: 24-ansi-color-fondo.py

```python
#!/usr/bin/env python3

# ───────────────────────────────────────
#            CODIGOS ANSI
# ───────────────────────────────────────

# ── Llevar el cursor a la posicion (1,1)
HOME = "\x1b[H"

# ── Borrar la pantalla
CLEAR = "\x1b[2J"

# ── CLS: Borrar la pantalla y llevar cursor a home
CLS = CLEAR + HOME

# ─────────── COLORES DE LA TINTA ───────────
# ── Colores normales
GREY = "\x1B[30m"
RED = "\x1B[31m"
GREEN = "\x1B[32m"
YELLOW = "\x1B[33m"
BLUE = "\x1B[34m"
MAGENTA = "\x1B[35m"
CYAN = "\x1B[36m"
WHITE = "\x1B[37m"

# ── Colores brillantes
LGRAY = "\x1B[90m"
LRED = "\x1B[91m"
LGREEN = "\x1B[92m"
LYELLOW = "\x1B[93m"
LBLUE = "\x1B[94m"
LMAGENTA = "\x1B[95m"
LCYAN = "\x1B[96m"
LWHITE = "\x1B[97m"

# ─────────── COLORES DEL FONDO ───────────
BACK_BLACK = "\x1B[40m"
BACK_RED = "\x1B[41m"
BACK_GREEN = "\x1B[42m"
BACK_YELLOW = "\x1B[43m"
BACK_BLUE = "\x1B[44m"
BACK_MAGENTA = "\x1B[45m"
BACK_CYAN = "\x1B[46m"
BACK_WHITE = "\x1B[47m"


# ──── Otros caracteres especiales
# ── Volver al color por defecto
DEFAULT = "\x1B[0m"


# ──────────────────────
# MAIN
# ──────────────────────
# ── Borrar pantalla
print(CLS, end='', flush=True)

# ── Imprimir mensajes en diferentes fondos
print(BACK_BLACK + "Mensaje en fondo negro")
print(BACK_RED + "Mensaje en fondo rojo")
print(BACK_GREEN + "Mensaje en fondo verde")
print(BACK_YELLOW + "Mensaje en fondo amarillo")
print(BACK_BLUE + "Mensaje fondo azul")
print(BACK_MAGENTA + "Mensaje fondo magenta")
print(BACK_CYAN + "Mensaje en fondo Cyan")
print(BACK_WHITE + "Mensaje en fondo blanco")


# ── Imprimir mensaje normal
print(DEFAULT + "Este es un mensaje normal...")
print()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/ansi-05-color-fondo.png)  

Al hacer un CLS, la pantalla se rellena con los atributos actuales. Así, por ejemplo, si queremos que la pantalla tenga fondo azul y tinta blanca, establecemos estos atributos y borramos

* **Fichero**: 25-ansi-color-fondo-azul.py

```python
#!/usr/bin/env python3

# ───────────────────────────────────────
#            CODIGOS ANSI
# ───────────────────────────────────────

# ── Llevar el cursor a la posicion (1,1)
HOME = "\x1b[H"

# ── Borrar la pantalla
CLEAR = "\x1b[2J"

# ── CLS: Borrar la pantalla y llevar cursor a home
CLS = CLEAR + HOME

# ─────────── COLORES DE LA TINTA ───────────
# ── Colores normales
GREY = "\x1B[30m"
RED = "\x1B[31m"
GREEN = "\x1B[32m"
YELLOW = "\x1B[33m"
BLUE = "\x1B[34m"
MAGENTA = "\x1B[35m"
CYAN = "\x1B[36m"
WHITE = "\x1B[37m"

# ── Colores brillantes
LGRAY = "\x1B[90m"
LRED = "\x1B[91m"
LGREEN = "\x1B[92m"
LYELLOW = "\x1B[93m"
LBLUE = "\x1B[94m"
LMAGENTA = "\x1B[95m"
LCYAN = "\x1B[96m"
LWHITE = "\x1B[97m"

# ─────────── COLORES DEL FONDO ───────────
BACK_BLACK = "\x1B[40m"
BACK_RED = "\x1B[41m"
BACK_GREEN = "\x1B[42m"
BACK_YELLOW = "\x1B[43m"
BACK_BLUE = "\x1B[44m"
BACK_MAGENTA = "\x1B[45m"
BACK_CYAN = "\x1B[46m"
BACK_WHITE = "\x1B[47m"


# ──── Otros caracteres especiales
# ── Volver al color por defecto
DEFAULT = "\x1B[0m"


# ──────────────────────
# MAIN
# ──────────────────────
# ── Establecer el fondo azul y tinta blanca
print(BACK_BLUE + LWHITE, end='', flush=True)

# ── Borrar pantalla
print(CLS, end='', flush=True)

# ── Imprimir mensajes
print("Hola, probando...")

# ── Volver a los atributos normales
print()
```

* Resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/ansi-06-color-fondo-azul.png)  

## Ocultando/Mostrando el cursor

Normalmente el cursor se muestra en la consola. Esto es interesante para la introducción de datos. Moviendo el cursor podemos editar la información que introducimos, borrarla, actualizarla... Sabemos en todo momento dónde se escribirá el siguiente carácter

Sin embargo en aplicaciones donde se muestra información en la pantalla el cursor puede estorbar. Esto ya lo hemos padecido al probar las animaciones. El cursor aparece, y es bastante molesto

Existe un código ANSI para **ocultar** el cursor, y otro para **visualizarlo** de nuevo

En este ejemplo se borra la pantalla, se imprime un mensaje mostrando el cursor y se espera unos segundos. Después se oculta el cursor y se muestra otro mensaje. Por último se muestra el cursor  y se termina

* **Fichero**: 26-ansi-cursor-on-off.py 

```python
#!/usr/bin/env python3
import time

# ───────────────────────────────────────
#            CODIGOS ANSI
# ───────────────────────────────────────

# ── Llevar el cursor a la posicion (1,1)
HOME = "\x1b[H"

# ── Borrar la pantalla
CLEAR = "\x1b[2J"

# ── CLS: Borrar la pantalla y llevar cursor a home
CLS = CLEAR + HOME

# ── Ocultar el cursor
CURSOR_OFF = "\x1b[?25l"

# ── Mostrar el cursor
CURSOR_ON = "\x1b[?25h"

# ─────────── COLORES DE LA TINTA ───────────
# ── Colores normales
GREY = "\x1B[30m"
RED = "\x1B[31m"
GREEN = "\x1B[32m"
YELLOW = "\x1B[33m"
BLUE = "\x1B[34m"
MAGENTA = "\x1B[35m"
CYAN = "\x1B[36m"
WHITE = "\x1B[37m"

# ── Colores brillantes
LGRAY = "\x1B[90m"
LRED = "\x1B[91m"
LGREEN = "\x1B[92m"
LYELLOW = "\x1B[93m"
LBLUE = "\x1B[94m"
LMAGENTA = "\x1B[95m"
LCYAN = "\x1B[96m"
LWHITE = "\x1B[97m"

# ─────────── COLORES DEL FONDO ───────────
BACK_BLACK = "\x1B[40m"
BACK_RED = "\x1B[41m"
BACK_GREEN = "\x1B[42m"
BACK_YELLOW = "\x1B[43m"
BACK_BLUE = "\x1B[44m"
BACK_MAGENTA = "\x1B[45m"
BACK_CYAN = "\x1B[46m"
BACK_WHITE = "\x1B[47m"


# ──── Otros caracteres especiales
# ── Volver al color por defecto
DEFAULT = "\x1B[0m"


# ──────────────────────
# MAIN
# ──────────────────────

# ── Borrar pantalla
print(CLS, end='', flush=True)

# ── Imprimir mensaje
print("El cursor está visible: ", end='', flush=True)
time.sleep(3)

# ── Ocultar el cursor
print(CURSOR_OFF)
print("El cursor está oculto...", end='', flush=True)
time.sleep(3)

# ── Enseñar el cursor antes de terminar
print(CURSOR_ON)
```

En esta animación se muestra el funcionamiento:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/ansi-07-cursor-on-off.gif)  

## Posicionando el cursor

El cursor lo podemos colocar en **cualquier posición de la pantalla**. Esto es muy útil para hacer interfaces bonitas, y crear animaciones de elementos que se mueven por la pantalla

Supongamos que queremos llevar el cursor al punto (x,y) de la pantalla. Recordemos que el origen está en el punto (1,1), situado en la parte superior izquierda de la pantalla. Para hacerlo tenemos que usar el siguiente código ANSI: `\x1b[y;xf`. Observa que primero se especifica la **línea** (y) y luego la **columna** (x)

Para hacer los comandos ANSI **más legibles**, a partir de ahora definimos primero el carácter de escape como:
 
```python
ESC = '\x1b'
```

Y luego el resto del comando. Así, por ejemplo, el comando HOME quera ahora así:

```python
HOME = ESC + '[H'
```

Para **posicionar el cursor** en el punto (x=10, y=5) usamos este comando:

```python
ESC + '[5;10f'
```

En este ejemplo imprimimos 4 puntos verdes en diferentes posiciones de la pantalla. Cada vez que se imprime un punto se espera un segundo. Así podemos ver cómo los puntos van apareciendo en la pantalla

* **Fichero**: 27-ansi-cursor-locate.py

```python
#!/usr/bin/env python3
import time

# ───────────────────────────────────────
#            CODIGOS ANSI
# ───────────────────────────────────────

# ── Secuencia de ESCAPE
ESC = '\x1b'

# ── Llevar el cursor a la posicion (1,1)
HOME = ESC + '[H'

# ── Borrar la pantalla
CLEAR = ESC + '[2J'

# ── CLS: Borrar la pantalla y llevar cursor a home
CLS = CLEAR + HOME

# ── Ocultar el cursor
CURSOR_OFF = ESC + '[?25l'

# ── Mostrar el cursor
CURSOR_ON = ESC + '[?25h'

# ─────────── COLORES DE LA TINTA ───────────
# ── Colores normales
GREY = ESC + '[30m'
RED = ESC + '[31m'
GREEN = ESC + '[32m'
YELLOW = ESC + '[33m'
BLUE = ESC + '[34m'
MAGENTA = ESC + '[35m'
CYAN = ESC + '[36m'
WHITE = ESC + '[37m'

# ── Colores brillantes
LGRAY = ESC + '[90m'
LRED = ESC + '[91m'
LGREEN = ESC + '[92m'
LYELLOW = ESC + '[93m'
LBLUE = ESC + '[94m'
LMAGENTA = ESC + '[95m'
LCYAN = ESC + '[96m'
LWHITE = ESC + '[97m'

# ─────────── COLORES DEL FONDO ───────────
BACK_BLACK = ESC + '[40m'
BACK_RED = ESC + '[41m'
BACK_GREEN = ESC + '[42m'
BACK_YELLOW = ESC + '[43m'
BACK_BLUE = ESC + '[44m'
BACK_MAGENTA = ESC + '[45m'
BACK_CYAN = ESC + '[46m'
BACK_WHITE = ESC + '[47m'


# ──── Otros caracteres especiales
# ── Volver al color por defecto
DEFAULT = ESC + '[0m'


# ──────────────────────
# MAIN
# ──────────────────────

# -- Ocultar el cursor
print(CURSOR_OFF)

# ── Borrar pantalla
print(CLS, end='', flush=True)

# ── Cambiar color a VERDE
print(GREEN)

# ── Tiempo a esperar tras imprimir cada punto
# ── En segundos
WAIT = 1

time.sleep(WAIT)

# ──────────── Imprimir 4 puntos en la pantalla

# ── Ir a la primera posicion (x=15, y=8)
# ── Primero se escribe la fila, luego la columna
print(ESC + '[8;15f', end='', flush=True)

# ── Imprimir primer punto
print('●')
time.sleep(WAIT)

# ── Ir a la segunda posicion (x=12, y=9)
print(ESC + '[9;12f', end='', flush=True)

# ── Imprimir segundo punto
print('●')
time.sleep(WAIT)

# ── Ir a la tercera posicion (x=15, y=9)
print(ESC + '[9;18f', end='', flush=True)

# ── Imprimir tercer punto
print('●')
time.sleep(WAIT)

# ── Ir a la cuarta posicion (x=15, y=9)
print(ESC + '[10;15f', end='', flush=True)

# ── Imprimir cuarto punto
print('●')
time.sleep(WAIT)

# ── Establecer atributos iniciales
print(DEFAULT)

# ── Enseñar el cursor antes de terminar
print(CURSOR_ON)
```

Este es el **resultado**: 

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/ansi-08-cursor-locate.gif)  

## Desplazando el cursor

El cursor, además de llevarlo a **POSICIONES ABSOLUTAS** con el comando anterior, lo podemos mover relativamente en las cuatro direcciones: Arriba, Abajo, derecha e izquierda.  Los comandos para estos movimientos son los mostrados en la tabla:

| Código ANSI | Descripción                        |
| ------------|------------------------------------|
|  `ESC [nA`    | Cursor arriba n posiciones         |
|  `ESC [nB`    | Cursor abajo n posiciones          |
|  `ESC [nC`    | Cursor a la derecha n posiciones   |
|  `ESC [nD`    | Cursor a la izquierda n posiciones |

En este programa de ejemplo se imprimen 5 puntos azules, pero utilizando cordenadas relativas. Se imprime el primer punto en una posición absoluta. Luego el siguiente punto 5 posiciones a la derecha. El tercero 5 posiciones abajo. El cuarto 8 posiciones a la izquierda y el último 2 posiciones hacia arriba

* **Fichero**: 28-ansi-cursor-desplaz.py

```python
#!/usr/bin/env python3
import time

# ───────────────────────────────────────
#            CODIGOS ANSI
# ───────────────────────────────────────

# ── Secuencia de ESCAPE
ESC = '\x1b'

# ── Llevar el cursor a la posicion (1,1)
HOME = ESC + '[H'

# ── Borrar la pantalla
CLEAR = ESC + '[2J'

# ── CLS: Borrar la pantalla y llevar cursor a home
CLS = CLEAR + HOME

# ── Ocultar el cursor
CURSOR_OFF = ESC + '[?25l'

# ── Mostrar el cursor
CURSOR_ON = ESC + '[?25h'

# ─────────── COLORES DE LA TINTA ───────────
# ── Colores normales
GREY = ESC + '[30m'
RED = ESC + '[31m'
GREEN = ESC + '[32m'
YELLOW = ESC + '[33m'
BLUE = ESC + '[34m'
MAGENTA = ESC + '[35m'
CYAN = ESC + '[36m'
WHITE = ESC + '[37m'

# ── Colores brillantes
LGRAY = ESC + '[90m'
LRED = ESC + '[91m'
LGREEN = ESC + '[92m'
LYELLOW = ESC + '[93m'
LBLUE = ESC + '[94m'
LMAGENTA = ESC + '[95m'
LCYAN = ESC + '[96m'
LWHITE = ESC + '[97m'

# ─────────── COLORES DEL FONDO ───────────
BACK_BLACK = ESC + '[40m'
BACK_RED = ESC + '[41m'
BACK_GREEN = ESC + '[42m'
BACK_YELLOW = ESC + '[43m'
BACK_BLUE = ESC + '[44m'
BACK_MAGENTA = ESC + '[45m'
BACK_CYAN = ESC + '[46m'
BACK_WHITE = ESC + '[47m'


# ──── Otros caracteres especiales
# ── Volver al color por defecto
DEFAULT = ESC + '[0m'


# ──────────────────────
# MAIN
# ──────────────────────

# ── Borrar pantalla
print(CLS, end='', flush=True)

# ── Cambiar color a AZUL
print(BLUE)

# ── Tiempo a esperar tras imprimir cada punto
# ── En segundos
WAIT = 1

time.sleep(WAIT)

# ──────────── Imprimir 5 puntos en la pantalla

# ── Ir a la primera posicion (x=12, y=6)
print(ESC + '[6;12f', end='', flush=True)

# ── Imprimir primer punto
print('●', end='', flush=True)
time.sleep(WAIT)

# ── Moverse hacia la derecha
print(ESC + '[5C', end='', flush=True)

# ── Imprimir segundo punto
print('●', end='', flush=True)
time.sleep(WAIT)

# ── Moverse hacia abajo
print(ESC + '[5B', end='', flush=True)

# ── Imprimir tercer punto
print('●', end='', flush=True)
time.sleep(WAIT)

# ── Moverse hacia la izquierda
print(ESC + '[8D', end='', flush=True)

# ── Imprimir cuarto punto
print('●', end='', flush=True)
time.sleep(WAIT)

# ── Moverse hacia arriba
print(ESC + '[2A', end='', flush=True)

# ── Imprimir quinto punto
print('●', end='', flush=True)
time.sleep(WAIT)

# ── Ir a la posicion final (x=1, y=14)
print(ESC + '[14;1f', end='', flush=True)

# ── Establecer atributos iniciales
print(DEFAULT)

# ── Enseñar el cursor antes de terminar
print(CURSOR_ON)
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/ansi-09-cursor%20desplaz.gif)  

## Guardando/recuperando la posición del cursor

La posición en la que está el cursor se puede **guardar** para recuperarla en cualquier momento con la operación de **restaurar**

En la siguiente tabla se muestran los dos códigos para estas operaciones

| Código ANSI | Descripción                      |
|-------------|----------------------------------|
| `ESC [s`      | Guardar la posición del cursor   |
| `ESC [u`      | Recuperar la posición del cursor |

En este ejemplo se imprimen 4 fotogramas (de 4 caracteres cada uno) para realizar la animación de la bola. Para cada fotograma se recupera la posición del cursor donde imprimir el fotograma. Esta posición se ha grabado al comienzo

* **Fichero**: 29-ansi-cursor-save-load.py

```python
#!/usr/bin/env python3
import time

# ───────────────────────────────────────
#            CODIGOS ANSI
# ───────────────────────────────────────

# ── Secuencia de ESCAPE
ESC = '\x1b'

# ── Llevar el cursor a la posicion (1,1)
HOME = ESC + '[H'

# ── Borrar la pantalla
CLEAR = ESC + '[2J'

# ── CLS: Borrar la pantalla y llevar cursor a home
CLS = CLEAR + HOME

# ── Ocultar el cursor
CURSOR_OFF = ESC + '[?25l'

# ── Mostrar el cursor
CURSOR_ON = ESC + '[?25h'

# ── Guardar la posicion del cursor
CURSOR_SAVE = ESC + '[s'

# ── Guardar la posicion del cursor
CURSOR_RESTORE = ESC + '[u'

# ─────────── COLORES DE LA TINTA ───────────
# ── Colores normales
GREY = ESC + '[30m'
RED = ESC + '[31m'
GREEN = ESC + '[32m'
YELLOW = ESC + '[33m'
BLUE = ESC + '[34m'
MAGENTA = ESC + '[35m'
CYAN = ESC + '[36m'
WHITE = ESC + '[37m'

# ── Colores brillantes
LGRAY = ESC + '[90m'
LRED = ESC + '[91m'
LGREEN = ESC + '[92m'
LYELLOW = ESC + '[93m'
LBLUE = ESC + '[94m'
LMAGENTA = ESC + '[95m'
LCYAN = ESC + '[96m'
LWHITE = ESC + '[97m'

# ─────────── COLORES DEL FONDO ───────────
BACK_BLACK = ESC + '[40m'
BACK_RED = ESC + '[41m'
BACK_GREEN = ESC + '[42m'
BACK_YELLOW = ESC + '[43m'
BACK_BLUE = ESC + '[44m'
BACK_MAGENTA = ESC + '[45m'
BACK_CYAN = ESC + '[46m'
BACK_WHITE = ESC + '[47m'


# ──── Otros caracteres especiales
# ── Volver al color por defecto
DEFAULT = ESC + '[0m'


# ──────────────────────
# MAIN
# ──────────────────────

# ── Ocultar cursor
print(CURSOR_OFF)

# ── Borrar pantalla
print(CLS, end='', flush=True)

# ── Cambiar color a amarillo
print(YELLOW)

print("Animación...")

# ── Posición inicial de la animacion
print(ESC + '[4;1f', end='', flush=True)

# ── Guardar la posicion del cursor
print(CURSOR_SAVE)

# ── Tiempo a esperar tras imprimir cada punto
# ── En segundos
WAIT = 1

time.sleep(WAIT)

# ── Imprimir primer fotograma
print('● ')
print('  ')
time.sleep(WAIT)

# ── Recuperar posicion del cursor
print(CURSOR_RESTORE)

# ── Imprimir segundo fotograma
print(' ● ')
print('  ')
time.sleep(WAIT)

# ── Recuperar posicion del cursor
print(CURSOR_RESTORE)

# ── Imprimir tercer fotograma
print('  ')
print(' ●')
time.sleep(WAIT)

# ── Recuperar posicion del cursor
print(CURSOR_RESTORE)

# ── Imprimir tercer fotograma
print('  ')
print('● ')
time.sleep(WAIT)

# ── Ir a la posicion final (x=1, y=14)
print(ESC + '[9;1f', end='', flush=True)

# ── Establecer atributos iniciales
print(DEFAULT)

# ── Enseñar el cursor antes de terminar
print(CURSOR_ON)
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/ansi-10-cursor-save-load.gif)  

## Borrando una linea

Para borrar una línea se utiliza el comando `ESC[nK`, donde `n` es un parámetro que puede valer `0`, `1` ó `2`. En esta tabla se resume lo que hace cada código:

| Código ANSI  | Descripción |
|--------------|-------------|
| `ESC[0K`     | Borrar la línea actual desde la posición del cursor hacia la derecha |
| `ESC[1K`     | Borrar la línea actual desde la posición del cursor hacia la izquierda |
| `ESC[2K`     | Borrado completo de la línea actual |

En este ejemplo se muestra una animación del funcionamiento de este comando. Se imprime el mismo texto en tres líneas diferentes. Se posiciona el cursor en mitad de la primera línea y se borra hasta el final. Se baja el cursor a la siguiente línea y se borra desde el cursor hacia la derecha. Por último se baja el cursor a la última línea y se borra completamente

* ```Fichero```: 30-ansi-clear-line.py

```python
#!/usr/bin/env python3
import time

# ───────────────────────────────────────
#            CODIGOS ANSI
# ───────────────────────────────────────

# ── Secuencia de ESCAPE
ESC = '\x1b'

# ── Llevar el cursor a la posicion (1,1)
HOME = ESC + '[H'

# ── Borrar la pantalla
CLEAR = ESC + '[2J'

# ── CLS: Borrar la pantalla y llevar cursor a home
CLS = CLEAR + HOME

# ── Borrar linea: Desde el cursor a la derecha
CLEAR_LINE_RIGHT = ESC + '[0K'

# ── Borrar linea: Desde el cursor a la izquierda
CLEAR_LINE_LEFT = ESC + '[1K'

# ── Borrar linea completa
CLEAR_LINE = ESC + '[2K'

# ── Ocultar el cursor
CURSOR_OFF = ESC + '[?25l'

# ── Mostrar el cursor
CURSOR_ON = ESC + '[?25h'

# ── Guardar la posicion del cursor
CURSOR_SAVE = ESC + '[s'

# ── Guardar la posicion del cursor
CURSOR_RESTORE = ESC + '[u'


# ─────────── COLORES DE LA TINTA ───────────
# ── Colores normales
GREY = ESC + '[30m'
RED = ESC + '[31m'
GREEN = ESC + '[32m'
YELLOW = ESC + '[33m'
BLUE = ESC + '[34m'
MAGENTA = ESC + '[35m'
CYAN = ESC + '[36m'
WHITE = ESC + '[37m'

# ── Colores brillantes
LGRAY = ESC + '[90m'
LRED = ESC + '[91m'
LGREEN = ESC + '[92m'
LYELLOW = ESC + '[93m'
LBLUE = ESC + '[94m'
LMAGENTA = ESC + '[95m'
LCYAN = ESC + '[96m'
LWHITE = ESC + '[97m'

# ─────────── COLORES DEL FONDO ───────────
BACK_BLACK = ESC + '[40m'
BACK_RED = ESC + '[41m'
BACK_GREEN = ESC + '[42m'
BACK_YELLOW = ESC + '[43m'
BACK_BLUE = ESC + '[44m'
BACK_MAGENTA = ESC + '[45m'
BACK_CYAN = ESC + '[46m'
BACK_WHITE = ESC + '[47m'


# ──── Otros caracteres especiales
# ── Volver al color por defecto
DEFAULT = ESC + '[0m'


# ──────────────────────
# MAIN
# ──────────────────────

# ── Tiempo a esperar tras cada operacion de borrado
# ── En segundos
WAIT = 1

# ── Borrar pantalla
print(CLS, end='', flush=True)

print("Esta es una linea de texto")
print("Esta es una linea de texto")
print("Esta es una linea de texto")

# ── Posicionar cursor en mitad de la primera linea
print(ESC + '[1;13f', end='', flush=True)

time.sleep(WAIT)

# ── Borrar desde el cursor hacia la derecha
print(CLEAR_LINE_RIGHT, end='', flush=True)
time.sleep(WAIT)

# ── Bajar el cursor a la siguiente linea
print(ESC + '[1B', end='', flush=True)
time.sleep(WAIT)

# ── Borrar desde el cursor hacia la izquierda
print(CLEAR_LINE_LEFT, end='', flush=True)
time.sleep(WAIT)

# ── Bajar el cursor a la siguiente linea
print(ESC + '[1B', end='', flush=True)
time.sleep(WAIT)

# ── Borrar la línea completa
print(CLEAR_LINE, end='', flush=True)
time.sleep(WAIT)

print()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/ansi-11-clear-line.gif)  

## Borrando parcial de la pantalla

La pantalla también se puede borrar total o parcialmente. El comando es `ESC[nJ`, donde `n` puede valer `0`, `1` ó `2`. Cuando vale `2` se borra la pantalla completamente (CLEAR) aunque la posición del cursor no se modifica (por eso no lo llamamos CLS)

En esta tabla se resumen los comandos de borrado de pantalla:

| Código ANSI |  Descripción |
|-------------|--------------|
|  `ESC[0J`   | Borrado parcial de la pantalla, desde el cursor hasta abajo |
|  `ESC[1J`   | Borrado parcial de la pantalla, desde el cursor hasta arriba |
|  `ESC[2J`   | Borrado completo de la pantalla. El cursor se mantiene en su posición |

En este ejemplo se pinta la pantalla con asteriscos `*`, se sitúa el cursor en la línea central, primero se borra la parte superior de la pantalla, desde el cursor hacia arriba, y luego la inferior, desde el cursor hasta abajo

* **Fichero**: 31-ansi-clear-screen.py

```python
#!/usr/bin/env python3
import time

# ───────────────────────────────────────
#            CODIGOS ANSI
# ───────────────────────────────────────

# ── Secuencia de ESCAPE
ESC = '\x1b'

# ── Llevar el cursor a la posicion (1,1)
HOME = ESC + '[H'

# ── Borrar la pantalla
CLEAR = ESC + '[2J'

# ── CLS: Borrar la pantalla y llevar cursor a home
CLS = CLEAR + HOME

# ── Borrar pantalla desde el cursor hacia abajo
CLEAR_DOWN = ESC + '[0J'

# ── Borrar pantalla desde el cursor hacia arriba
CLEAR_UP = ESC + '[1J'

# ── Borrar linea: Desde el cursor a la derecha
CLEAR_LINE_RIGHT = ESC + '[0K'

# ── Borrar linea: Desde el cursor a la izquierda
CLEAR_LINE_LEFT = ESC + '[1K'

# ── Borrar linea completa
CLEAR_LINE = ESC + '[2K'

# ── Ocultar el cursor
CURSOR_OFF = ESC + '[?25l'

# ── Mostrar el cursor
CURSOR_ON = ESC + '[?25h'

# ── Guardar la posicion del cursor
CURSOR_SAVE = ESC + '[s'

# ── Guardar la posicion del cursor
CURSOR_RESTORE = ESC + '[u'


# ─────────── COLORES DE LA TINTA ───────────
# ── Colores normales
GREY = ESC + '[30m'
RED = ESC + '[31m'
GREEN = ESC + '[32m'
YELLOW = ESC + '[33m'
BLUE = ESC + '[34m'
MAGENTA = ESC + '[35m'
CYAN = ESC + '[36m'
WHITE = ESC + '[37m'

# ── Colores brillantes
LGRAY = ESC + '[90m'
LRED = ESC + '[91m'
LGREEN = ESC + '[92m'
LYELLOW = ESC + '[93m'
LBLUE = ESC + '[94m'
LMAGENTA = ESC + '[95m'
LCYAN = ESC + '[96m'
LWHITE = ESC + '[97m'

# ─────────── COLORES DEL FONDO ───────────
BACK_BLACK = ESC + '[40m'
BACK_RED = ESC + '[41m'
BACK_GREEN = ESC + '[42m'
BACK_YELLOW = ESC + '[43m'
BACK_BLUE = ESC + '[44m'
BACK_MAGENTA = ESC + '[45m'
BACK_CYAN = ESC + '[46m'
BACK_WHITE = ESC + '[47m'


# ──── Otros caracteres especiales
# ── Volver al color por defecto
DEFAULT = ESC + '[0m'


# ──────────────────────
# MAIN
# ──────────────────────

# ── Tiempo a esperar tras cada operacion de borrado
# ── En segundos
WAIT = 2

# ── Borrar pantalla
print(CLS, end='', flush=True)

# ── Imprimir varias líneas con asteriscos
# ── Más a delante veremos cómo automatizar esto. De momento
# ── las imprimimos a saco
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)
print("*" * 60)

# ── Posicionar cursor en la fila intermedia
print(ESC + '[10;1f', end='', flush=True)
time.sleep(WAIT)

# ── Borrar desde el cursor hacia arriba
print(CLEAR_UP, end='', flush=True)
time.sleep(WAIT)

# ── Borrar desde el cursor hacia abajo
print(CLEAR_DOWN, end='', flush=True)
time.sleep(WAIT)

print()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/ansi-12-clear-screen.gif)  

## Resumen de los códigos ANSI

En esta tabla se resumen todos los códigos ANSI que hemos visto

| Código ANSI  | Nombre     | Descripción |
|--------------|------------|-------------|
| `\x1b`       | ESC        | Secuencia de escape |
| `ESC[H`      | HOME       | Llevar el cursor a la posicion (1,1), en la esquina superior izquierda de la pantalla |
| `ESC[0J`     | CLEAR_DOWN | Borrar la pantalla parcialmente, desde el cursor hacia abajo |
| `ESC[1J`     | CLEAR_UP   | Borrar la pantalla parcialmente, desde el cursor hacia arriba |
| `ESC[2J`     | CLEAR_DOWN | Borrar la pantalla totalmente. La posición del cursor NO se modifica |
| `ESC[2JESC[H`| CLS        | Borrar la pantalla y lleva el cursor a HOME |
| `ESC[0K`     | CLEAR_LINE_RIGHT | Borrar línea. Desde el cursor hacia la derecha |
| `ESC[1K`     | CLEAR_LINE_LEFT  | Borrar línea. Desde el cursor hacia la izquierda |
| `ESC[2K`     | CLEAR_LINEA      | Borrar la línea completamente. No se modifica la posición del cursor |
| `ESC[?25l`   | CURSOR_OFF     | Ocultar el cursor |
| `ESC[?25h`   | CURSOR_ON      | Mostrar el cursor |
| `ESC[s`      | CURSOR_SAVE    | Guardar la posición del cursor |
| `ESC[u`      | CURSOR_RESTORE | Restaurar la posición del cursor |
| `ESC[y;xf`   | CURSOR_LOCATE  | Posicionar el cursor en la posicion (x,y) |
| `ESC[nA`     | CURSOR_UP      | Mover el cursor n caracteres hacia ARRIBA |
| `ESC[nB`     | CURSOR_DOWN    | Mover el cursor n posiciones hacia ABAJO  |
| `ESC[nC`     | CURSOR_RIGHT   | Mover el cursor n posiciones hacia la DERECHA |
| `ESC[nD`     | CURSOR_LEFT    | Mover el cursor n posiciones hacia la IZQUIERDA |
| `ESC[30m`     | GREY           | Establecer **TINTA** gris       |
| `ESC[31m`     | RED            | Establecer TINTA roja       |
| `ESC[32m`     | GREEN          | Establecer TINTA verde      |
| `ESC[33m`     | YELLOW         | Establecer TINTA amarilla   |
| `ESC[34m`     | BLUE           | Establecer TINTA azul       |
| `ESC[35m`     | MAGENTA        | Establecer TINTA violeta    |
| `ESC[36m`     | CYAN           | Establecer TINTA azul claro |
| `ESC[37m`     | WHITE          | Establecer TINTA blanca     |
| `ESC[40m`     | BLACK          | Establecer **FONDO** Negro      |
| `ESC[41m`     | RED            | Establecer FONDO roja       |
| `ESC[42m`     | GREEN          | Establecer FONDO verde      |
| `ESC[43m`     | YELLOW         | Establecer FONDO amarilla   |
| `ESC[44m`     | BLUE           | Establecer FONDO azul       |
| `ESC[45m`     | MAGENTA        | Establecer FONDO violeta    |
| `ESC[46m`     | CYAN           | Establecer FONDO azul claro |
| `ESC[47m`     | WHITE          | Establecer FONDO blanca     |
| `ESC[90m`     | GREY           | Establecer **TINTA** gris brillante  |
| `ESC[91m`     | RED            | Establecer TINTA roja brillante      |
| `ESC[92m`     | GREEN          | Establecer TINTA verde brillante     |
| `ESC[93m`     | YELLOW         | Establecer TINTA amarilla brillante  |
| `ESC[94m`     | BLUE           | Establecer TINTA azul brillante       |
| `ESC[95m`     | MAGENTA        | Establecer TINTA violeta brillante   |
| `ESC[96m`     | CYAN           | Establecer TINTA azul claro brillante|
| `ESC[97m`     | WHITE          | Establecer TINTA blanca brillante    |
| `ESC[0m`      | DEFAULT        | Establecer los atributos por defecto |


# Mi módulo ANSI


En los ejemplos que hemos visto en la sección anterior, se definen los **comandos ANSI** y luego se **usan**. El problema está en que hay que definirlos para cada uno de los programas que tenemos. Es decir, que hay que estar haciendo un "copy" y "paste" todo el rato

Lo ideal sería agrupar todas esas definiciones en **un módulo** que se puediese **reutilizar** para todos los ejemplos

Esa es precisamente la idea de **Módulo**: Un conjunto de herramientas de programación (funciones, constantes...) que se pueden utilizar dentro de nuestros programas. Lo que se quiere es **reutilizar** el código. Así es todo más fácil de mantener, y mucho más legible

En esta sección vamos a crear **nuestro propio módulo ansi.py**, y lo vamos a utilizar desde otros ejemplos

## Creando el modulo ansi.py

Para construir el **módulo ansi** sólo hay que crear el **fichero ansi.py** en nuestro directorio de trabajo y colocar en él las constantes a utilizar

* **Fichero ansi.py**

```python
# ─────────────────────────────────────────────────
#    MODULO ANSI
# ─────────────────────────────────────────────────

# ────────────────────────────────────
#  Definicion de los códigos ANSI
# ────────────────────────────────────

# ── Secuencia de ESCAPE
ESC = '\x1b'

# ── Llevar el cursor a la posicion (1,1)
HOME = ESC + '[H'

# ── Borrar la pantalla
CLEAR = ESC + '[2J'

# ── CLS: Borrar la pantalla y llevar cursor a home
CLS = CLEAR + HOME

# ── Borrar pantalla desde el cursor hacia abajo
CLEAR_DOWN = ESC + '[0J'

# ── Borrar pantalla desde el cursor hacia arriba
CLEAR_UP = ESC + '[1J'

# ── Borrar linea: Desde el cursor a la derecha
CLEAR_LINE_RIGHT = ESC + '[0K'

# ── Borrar linea: Desde el cursor a la izquierda
CLEAR_LINE_LEFT = ESC + '[1K'

# ── Borrar linea completa
CLEAR_LINE = ESC + '[2K'

# ── Ocultar el cursor
CURSOR_OFF = ESC + '[?25l'

# ── Mostrar el cursor
CURSOR_ON = ESC + '[?25h'

# ── Guardar la posicion del cursor
CURSOR_SAVE = ESC + '[s'

# ── Guardar la posicion del cursor
CURSOR_RESTORE = ESC + '[u'


# ─────────── COLORES DE LA TINTA ───────────
# ── Colores normales
GREY = ESC + '[30m'
RED = ESC + '[31m'
GREEN = ESC + '[32m'
YELLOW = ESC + '[33m'
BLUE = ESC + '[34m'
MAGENTA = ESC + '[35m'
CYAN = ESC + '[36m'
WHITE = ESC + '[37m'

# ── Colores brillantes
LGRAY = ESC + '[90m'
LRED = ESC + '[91m'
LGREEN = ESC + '[92m'
LYELLOW = ESC + '[93m'
LBLUE = ESC + '[94m'
LMAGENTA = ESC + '[95m'
LCYAN = ESC + '[96m'
LWHITE = ESC + '[97m'

# ─────────── COLORES DEL FONDO ───────────
BACK_BLACK = ESC + '[40m'
BACK_RED = ESC + '[41m'
BACK_GREEN = ESC + '[42m'
BACK_YELLOW = ESC + '[43m'
BACK_BLUE = ESC + '[44m'
BACK_MAGENTA = ESC + '[45m'
BACK_CYAN = ESC + '[46m'
BACK_WHITE = ESC + '[47m'

# ──── Otros caracteres especiales
# ── Volver al color por defecto
DEFAULT = ESC + '[0m'
```

¡Y ya está!

## Usando el módulo ansi

Para utilizar un módulo basta con emplear la instrucción `import` que ya conocemos, y escribir el nombre del módulo. Los módulos siempre estarán en un fichero python, con extensión .py. Pero al utilizar `import` no hace falta poner la extensión

Así, para utilizar nuestro módulo desde un programa bastará con incluir la instrucción 

```python
import ansi
```

Es importante que el fichero **ansi.py** se encuentre en el **mismo directorio** que el programa python que se quiere ejecutar

Ahora, para acceder a cualquiera de las constantes definidas en ansi.py bastará con escribir el nombre del módulo (ansi), un punto `.` y el nombre de la constante a usar. Por ejemplo, para acceder al código ANSI de borrado de pantalla (cls) utilizamos `ansi.CLS`

Veamos un ejemplo sencillo, en el que se borra la pantalla y se imprime un mensaje en verde

* **Fichero**: 32-miansi-test.py

```python
#!/usr/bin/env python3

# ── Hacer accesible el fichero ansi.py
import ansi

# ── Borrar pantalla
print(ansi.CLS, end='', flush=True)

# ── Imprimir mensaje en color verde
print(ansi.GREEN + "Probando el modulo ansy.py...")
print()

# ── Establecer colores por defecto
print(ansi.DEFAULT, end='', flush=True)
```

El resultado es el esperado. Si el fichero `ansi.py` está en el mismo directorio que el ejemplo, lo ejecutamos normalmente como ya sabemos. Y obtenemos el resultado esperado

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/miansi-01.png)  

Si el fichero ansi.py NO está en el mismo directorio, en el VSCode veremos que se nos **subraya** el nombre del módulo, indicando que no lo encuentra. Si en esas condiciones lo ejecutamos obtendremos el error: `ModuleNotFoundError: No module named 'ansi'`

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/miansi-02.png)  

# Módulo Colorama

El módulo [Colorama](https://pypi.org/project/colorama/) contiene las definiciones de algunos códigos ANSI, y funciones para su utilización. Es similar al módulo ansi que hemos creado, pero de utilización más sencilla para el posicionamiento del cursor. Al estar disponible en [pypi](https://pypi.org/) se puede instalar fácilmente como paquete

Ya sabemos cómo se instalan los paquetes de python. De hecho, en esta sección [L1: Python-y-VSCode: Instalación de paquetes](https://github.com/Obijuan/Learn-python/wiki/L1:-Python-y-VScode#instalaci%C3%B3n-de-paquetes) se utilizó el paquete colorama como ejemplo

## Ejemplo de uso

Una vez que está instalado el paquete lo usamos como un módulo normal. Primero lo importamos con `import colorama`, y luego lo usamos colocando la palabra `colorama` como prefijo, seguido de un punto `.` y el nombre del objeto a utilizar

En este ejemplo se imprimen mensajes en diferentes colores, y luego se vuelve al atributo por defecto

* **Fichero**: 33-colorama-test.py

```python
# ──────────────────────────────────────────────────────
# ── Imprimir mensajes en colores
# ── usando el modulo colorama
# ──────────────────────────────────────────────────────
import colorama

print("══════════════════════════════")
print("Mensaje con atributos normales")
print(f"{colorama.Fore.RED}Mensaje en rojo")
print(f"{colorama.Fore.GREEN}Mensaje en verde")

# ── Establecer colores por defecto
print(colorama.Style.RESET_ALL, end="")
print("──────────────────────────────")
```

Si el módulo está bien instalado, el VSCode no nos mostrará ningún error y podemos ejecutar el programa con normalidad:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/colorama-01-test.png)  

## Importando con otro nombre

El nombre del módulo que se importa a veces es muy largo (como `colorama`), o tiene un nombre raro. La instrucción `import` nos permite modificar el nombre de lo que se importa utilizando el comando `as`

Así, por ejemplo, nos puede interesar denotar el módulo `colorama` simplemente como `col`, que es más rápido de escribir. Tendríamos que hacer esto:

```python
import colorama as col
```

Este es el mismo ejemplo anterior pero utilizando el nuevo nombre `col` para `colorama`

* **Fichero**: 34-colorama-test2.py

```python
# ──────────────────────────────────────────────────────
# ── Imprimir mensajes en colores
# ── usando el modulo colorama
# ──────────────────────────────────────────────────────

# ── Renombrar el módulo como 'col'
import colorama as col

print("══════════════════════════════")
print("Mensaje con atributos normales")

# ── Usamos el nuevo nombre 'col' como prefijo
print(f"{col.Fore.RED}Mensaje en rojo")
print(f"{col.Fore.GREEN}Mensaje en verde")

# ── Establecer colores por defecto
print(col.Style.RESET_ALL, end="")
print("──────────────────────────────")
```

## Atributos de estilo

El texto puede tener 3 tipos de atributos: Normal, Brillante y apagado. Se accede a ellos a través del objeto `Style`. Estos son los valores que puede tener:

| Estilo            | Descripción         |
|-------------------|---------------------|
| `Style.NORMAL`    | Estilo por defecto  |
| `Style.BRIGHT`    | Estilo resaltado    |
| `Style.DIM`       | Estilo apagado      |
| `Style.RESET_ALL` | Reiniciar todos los atributos |

En este ejemplo se muestra la diferencia de los estilos

* **Fichero**: 35-colorama-style.py

```python
# ──────────────────────────────────────────────────────
# ── Pruebas de estilo
# ──────────────────────────────────────────────────────
import colorama as col

print()

# ── Impresión en diferentes estilos
print("══════════════════════════════")
print(f"{col.Style.NORMAL}Mensaje con estilo normal...")
print(f"{col.Style.BRIGHT}Mensaje con estilo resaltado...")
print(f"{col.Style.DIM}Mensaje con estilo apagado....")

# ── Establecer colores por defecto
print(col.Style.RESET_ALL, end="")
print("──────────────────────────────")
print()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/colorama-02-style.png)  

## Atributos del primer plano

Para cambiar el color del **primer plano** (Tinta) se utiliza el objeto `Fore`, que puede tener estos valores:

| Tinta   | Descripción |
|---------|-------------|
| BLACK   | Color negro |
| RED     | Color rojo  |
| GREEN   | Color verde |
| YELLOW  | Color amarillo |
| BLUE    | Color azul  |
| MAGENTA | Color violeta |
| CYAN    | Color cyan   |
| WHITE   | Color blanco |
| RESET   | Color de la tinta por defecto |
| LIGHTBLACK_EX | Color negro claro |
| LIGHTRED_EX   | Color rojo claro  |
| LIGHTGREEN_EX | Color verde claro |
| LIGHTYELLOW_EX | Color amarillo claro |
| LIGHTBLUE_EX  | Color azul claro |
| LIGHTMAGENTA_EX | Color violeta claro |
| LIGHTCYAN_EX  | Color cyan claro |
| LIGHTWHITE_EX | Color blanco claro |

En este ejemplo se prueba todos los valores de la tinta

* **Fichero**: 36-colorama-fore.py

```python
# ──────────────────────────────────────────────────────
# ── Pruebas del color del primer plano
# ──────────────────────────────────────────────────────
import colorama as col

print()

# ── Impresión en diferentes colores
print("══════════════════════════════")
print(f"{col.Fore.BLACK}[BLACK] Mensaje de prueba")
print(f"{col.Fore.LIGHTBLACK_EX}[LIGHTBLACK_EX] Mensaje de prueba")

print(f"{col.Fore.RED}[RED] Mensaje de prueba")
print(f"{col.Fore.LIGHTRED_EX}[LIGHTRED_EX] Mensaje de prueba")

print(f"{col.Fore.GREEN}[GREEN] Mensaje de prueba")
print(f"{col.Fore.LIGHTGREEN_EX}[LIGHTGREEN_EX] Mensaje de prueba")

print(f"{col.Fore.YELLOW}[YELLOW] Mensaje de prueba")
print(f"{col.Fore.LIGHTYELLOW_EX}[LIGHTYELLOW_EX] Mensaje de prueba")

print(f"{col.Fore.BLUE}[BLUE] Mensaje de prueba")
print(f"{col.Fore.LIGHTBLUE_EX}[LIGHTBLUE_EX] Mensaje de prueba")

print(f"{col.Fore.MAGENTA}[MAGENTA] Mensaje de prueba")
print(f"{col.Fore.LIGHTMAGENTA_EX}[LIGHTMAGENTA_EX] Mensaje de prueba")

print(f"{col.Fore.CYAN}[CYAN] Mensaje de prueba")
print(f"{col.Fore.LIGHTCYAN_EX}[LIGHTCYAN_EX] Mensaje de prueba")

print(f"{col.Fore.WHITE}[WHITE] Mensaje de prueba")
print(f"{col.Fore.LIGHTWHITE_EX}[LIGHTWHITE_EX] Mensaje de prueba")

# ── Establecer colores por defecto
print(col.Style.RESET_ALL, end="")
print("──────────────────────────────")
print()
```

Este es el **resultado**

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/colorama-03-fore-back.png)  

## Atributos del fondo

El **color de fondo** se cambia con el objeto `Back`, que puede tener estos valores:

| Fondo   | Descripción |
|---------|-------------|
| BLACK   | Fondo negro |
| RED     | Fondo rojo  | 
| GREEN   | Fondo verde |
| YELLOW  | Fondo Amarillo |
| BLUE    | Fondo violeta  |
| MAGENTA | Fondo CYAN     |
| WHITE   | Fondo blanco   |
| RESET   | Color del fondo por defecto |
| LIGHTBLACK_EX  | Fondo negro claro |
| LIGHTRED_EX    | Fondo rojo claro  |
| LIGHTGREEN_EX  | Fondo verde claro |
| LIGHTYELLOW_EX | Fondo amarillo claro |
| LIGHTBLUE_EX   | Fondo azul claro     |
| LIGHTMAGENTA_EX | Fondo violeta claro |
| LIGHTCYAN_EX    | Fondo azul claro    |
| LIGHTWHITE_EX   | Fondo blanco claro  |

En este ejemplo se prueban todos los valores del color de fondo

* **Fichero**: 37-colorama-back.py

```python
# ──────────────────────────────────────────────────────
# ── Pruebas del color del fondo
# ──────────────────────────────────────────────────────
import colorama as col

print()

# ── Impresión en diferentes colores
print("══════════════════════════════")
print(f"{col.Back.BLACK}[BLACK] Mensaje de prueba")
print(f"{col.Back.LIGHTBLACK_EX}[LIGHTBLACK_EX] Mensaje de prueba")

print(f"{col.Back.RED}[RED] Mensaje de prueba")
print(f"{col.Back.LIGHTRED_EX}[LIGHTRED_EX] Mensaje de prueba")

print(f"{col.Back.GREEN}[GREEN] Mensaje de prueba")
print(f"{col.Back.LIGHTGREEN_EX}[LIGHTGREEN_EX] Mensaje de prueba")

print(f"{col.Back.YELLOW}[YELLOW] Mensaje de prueba")
print(f"{col.Back.LIGHTYELLOW_EX}[LIGHTYELLOW_EX] Mensaje de prueba")

print(f"{col.Back.BLUE}[BLUE] Mensaje de prueba")
print(f"{col.Back.LIGHTBLUE_EX}[LIGHTBLUE_EX] Mensaje de prueba")

print(f"{col.Back.MAGENTA}[MAGENTA] Mensaje de prueba")
print(f"{col.Back.LIGHTMAGENTA_EX}[LIGHTMAGENTA_EX] Mensaje de prueba")

print(f"{col.Back.CYAN}[CYAN] Mensaje de prueba")
print(f"{col.Back.LIGHTCYAN_EX}[LIGHTCYAN_EX] Mensaje de prueba")

print(f"{col.Back.WHITE}[WHITE] Mensaje de prueba")
print(f"{col.Back.LIGHTWHITE_EX}[LIGHTWHITE_EX] Mensaje de prueba")

# ── Establecer colores por defecto
print(col.Style.RESET_ALL, end="")
print("──────────────────────────────")
print()
```

Este es el **resultado**:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/colorama-04-back.png)  

## Uso de from ... import ...

En los ejemplos anteriores de colorama hemos usado el prefijo `col` para acceder a todos los objetos de esta biblioteca. Es posible **importarlos directamente** sin tener que usar este prefijo. Esto lo conseguimos indicando **explícitamente** los nombres de los objetos de colorama que queremos usar

Los objetos que normalmente usamos son `Fore`, `Back` y `Style`. Para acceder directamente basta con importarlos de esta forma:

```python
from colorama import Fore, Back, Style
```

En este ejemplo se muestra su uso para imprimir mensajes con diferentes atributos:

* **Fichero**:  38-colorama-from-import.py

```python
# ──────────────────────────────────────────────────────
# ── Pruebas de from ... import
# ──────────────────────────────────────────────────────
from colorama import Fore, Back, Style

print()

# ── Impresión en diferentes colores
print("══════════════════════════════")
print(f"{Fore.GREEN}[GREEN] Mensaje de prueba")
print(f"{Back.GREEN}[GREEN] Mensaje de prueba")

# ── Establecer colores por defecto
print(Style.RESET_ALL, end='')
print("──────────────────────────────")
print()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/colorama-05-from.png)  

## Movimiento del cursor

Para actuar sobre el cursor se dispone del objeto `Cursor` que puede tener los siguientes valores

| Cursor            |  Descripción |
|-------------------|--------------|
| Cursor.UP(n)      | Mover el cursor n posiciones hacia arriba |
| Cursor.DOWN(n)    | Mover el cursor n posiciones hacia abajo |
| Cursor.FORWARD(n) | Mover el cursor n posiciones hacia la derecha |
| Cursor.BACK(n)    | Mover el cursor n posiciones hacia al izquierda | 
| Cursor.POS(x,y)   | Llevar el cursor a la posicion (x,y)   |

El módulo **colorama** NO TIENE TODAS LAS SECUENCIAS ANSI. Por ello, las que nos faltan las tomamos de nuestro módulo ansi, que ya sabemos cómo importar

En este ejemplo imprimimos 4 puntos en diferentes posiciones, esperando un tiempo entre impresiones. Para borrar la pantalla así como esconder el cursor y volver a mostrarlo utilizamos el módulo ansi

* **Fichero**:  39-colorama-locate.py

```python
# ──────────────────────────────────────────────────────
# ── Pruebas de posicionamiento del cursor
# ──────────────────────────────────────────────────────
import time
import ansi
from colorama import Fore, Style, Cursor


# ── Ocultar el cursor
print(ansi.CURSOR_OFF)

# ── Borrar pantalla
print(ansi.CLS, end='', flush=True)

# ── Cambiar color a VERDE
print(Fore.GREEN)

# ── Tiempo a esperar tras imprimir cada punto
# ── En segundos
WAIT = 1
time.sleep(WAIT)

# ──────────── Imprimir 4 puntos en la pantalla
print(Cursor.POS(x=15, y=8), end='', flush=True)
print('●')
time.sleep(WAIT)

print(Cursor.POS(x=12, y=9), end='', flush=True)
print('●')
time.sleep(WAIT)

print(Cursor.POS(x=18, y=9), end='', flush=True)
print('●')
time.sleep(WAIT)

print(Cursor.POS(x=15, y=10), end='', flush=True)
print('●')
time.sleep(WAIT)

# ── Establecer colores por defecto
print(Style.RESET_ALL, end='')

# ── Enseñar el cursor antes de terminar
print(ansi.CURSOR_ON)

print("──────────────────────────────")
print()
```

Este es el **resultado**:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/colorama-06-localte.gif)  

# El módulo Curses

El módulo [Curses](https://docs.python.org/es/3/howto/curses.html#curses-howto) forma parte de las bibliotecas estándares de python, y por tanto NO tiene que ser instalado de manera independiente (como Colorama, por ejemplo, que se instala a través de Pypi)

Nos permite crear ventanas, imprimir en diferentes posiciones, borrar la pantalla, imprimir con colores... sin necesidad de saber nada de los códigos ANSI

## Puesta en marcha

Este módulo trabaja con **ventanas virtuales**, que se dibujan en la terminal actual. Cada ventana tiene sus propias operaciones de borrado, impresión, etc...

En este primer ejemplo vamos a crear una ventana nueva que ocupe el terminal completo, imprimimos un mensaje con los atributos actuales y terminanos. Para poder ver lo que ocurre en la nueva ventana creada, esperamos a que el usuario apriete una tecla

* **Fichero**: 40-curses-hello-world.py

```python
#!/usr/bin/env python3
import curses

# ── Crear una ventana nueva, encima del terminal actual
stdscr = curses.initscr()

# ── Imprimir un mensaje
stdscr.addstr("Holi...")

# ── Esperar a que el usuario apriete una tecla
stdscr.getch()

# ── Terminar. Volver a la pantalla original del terminal
curses.endwin()
```

Este es el resultado al ejecutamos. Observamos que inicialmente en el terminal hay información (se ha ejecutado previamente el comando `ls`). Al arrancar el programa aparece una ventana nueva encima del terminal. Esta ventana no tiene bordes y tiene el fondo negro. En ella se realiza la impresión de la cadena

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/curses-01-hello-world.gif)  

Al pulsar un botón la ventana se cierra y se puede ver el terminal que hay debajo de ella. No se ha perdido información   

## Imprimiendo en colores

Para imprimir mensajes **en color** lo primero que hay que hacer es **inicializar** las funciones de colores, llamando a `start_color()`. Luego hay que crear un **atributo especial** que contiene el color del fondo y de la tinta. En la biblioteca curses se llaman "pares", y a cada uno de estos "pares" se le asigna un número

Al llamar a la función `addstr()` de la ventana para imprimir el mensaje, hay que incluir el "par". El mensaje se imprimirá con esos atributos

* **Fichero**: 41-curses-hello-color.py

```python
#!/usr/bin/env python3
import curses

# ────── Inicializacion
stdscr = curses.initscr()

# ── Inicializar los colores
curses.start_color()

# ── Definir el color '1' mediante su tinta y fondo
curses.init_pair(1, curses.COLOR_WHITE, curses.COLOR_RED)

# ── Imprimir un mensaje con el color definido ('1')
stdscr.addstr("Holi...", curses.color_pair(1))

# ── Esperar a que el usuario apriete una tecla
stdscr.getch()

# ── Terminar. Volver a la pantalla original del terminal
curses.endwin()
```

Este es el resultado. Se muestra en un terminal externo

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/curses-02-colores.png)  

## Ocultando/visualizando el cursor

El estado del cursor (visible/no visible) se modifica con la función `curses.curs_set(n)`, donde `n` determina el estado. Si vale 0 el cursor está **oculto**. Si vale `2` el cursor se muestra totalmente (como un bloque cuadrado)

En este programa de ejemplo se muestran dos mensajes que indican el estado del cursor. Primero se imprime uno, se espera un poco y luego se imprime otro. La impresión en la ventana NO aparece inmediatamente en la ventana, sino que se almacena en un buffer interno. Cuando se llama a la función `curses.refres()` es cuando se produce el volcado y se muestra el mensaje

La biblioteca curses lo hace así por temas de eficiencia. En los ejemplos anteriores no lo hemos tenido que hacer porque se refresca automáticamente si se invoca la función `getch()`

* **Fichero**: 42-curses-cursor-on-off.py

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────────────────
# ── Pruebas del modulo CURSES
# ── Ejemplo de ocultar/mostrar el cursor
# ──────────────────────────────────────────────────────
import curses
import time

# ────── Inicializacion
stdscr = curses.initscr()

# ── Inicializar los colores
curses.start_color()

# ── Definir el color '1' mediante su tinta y fondo
curses.init_pair(1, curses.COLOR_GREEN, curses.COLOR_BLACK)

# ── Variable con el identificador del par a usar
color_texto = curses.color_pair(1)

# ── Enseñar el cursor
curses.curs_set(2)

# ── Imprimir un mensaje con el color definido ('1')
stdscr.addstr('El cursor está visible: ', color_texto)

# ── Hay que referescar la pantalla para que se imprima
# ── el texto
stdscr.refresh()
time.sleep(3)

# ── Ocultar el cursor
curses.curs_set(0)
stdscr.addstr('\nEl cursor está oculto: ', color_texto)
stdscr.refresh()
time.sleep(3)

# ── Volver a enseñar el cursor antes de terminar
curses.curs_set(2)

# ── Terminar. Volver a la pantalla original del terminal
curses.endwin()
```

Este es el resultado, en un terminal externo:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/curses-03-cursor-on-off.gif)  

## Cambiando la posicion del cursor

La posición del cursor se cambia con la propia instrucción `addstr()` pasando como primeros dos argumentos las coordenadas y,x (en ese orcen)

En este ejemplo imprimen 4 puntos en diferentes posiciones:

* **Fichero**: 43-curses-locate.py

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────────────────
# ── Pruebas del modulo CURSES
# ── Ejemplo de posicionamiento del cursor
# ──────────────────────────────────────────────────────
import curses
import time

# ────── Constantes para determinar la visibilidad del cursor
ON = 2
OFF = 0
# ── Tiempo a esperar tras imprimir cada punto
# ── En segundos
WAIT = 1

# ────── Inicializacion
stdscr = curses.initscr()

# ── Inicializar los colores
curses.start_color()

# ── Definir el color '1' mediante su tinta y fondo
curses.init_pair(1, curses.COLOR_GREEN, curses.COLOR_BLACK)

# ── Variable con el identificador del par a usar
col_verde = curses.color_pair(1)

# ── Ocultar el cursor
curses.curs_set(OFF)

# ──────────── Imprimir 4 puntos en la pantalla

# ── Punto 1
stdscr.addstr(8, 15, '●', col_verde)
stdscr.refresh()
time.sleep(WAIT)

# ── Punto 2
stdscr.addstr(9, 12, '●', col_verde)
stdscr.refresh()
time.sleep(WAIT)

# ── Punto 3
stdscr.addstr(9, 18, '●', col_verde)
stdscr.refresh()
time.sleep(WAIT)

# ── Punto 4
stdscr.addstr(10, 15, '●', col_verde)
stdscr.refresh()
time.sleep(WAIT)

# ── Esperar a que el usuario apriete una tecla
stdscr.addstr(12, 1, "\nPulsa una tecla", col_verde)
stdscr.getch()

# ── Volver a enseñar el cursor antes de terminar
curses.curs_set(ON)

# ── Terminar. Volver a la pantalla original del terminal
curses.endwin()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/curses-04-locate.gif)  

## Borrando la pantalla

El borrado de la pantalla se realiza con la función `clear()`

En este ejemplo se dibuja líneas de asteriscos, se espera un tiempo para que se vean bien, y se borra la pantalla

* **Fichero**: 44-curses-cls.py

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────────────────
# ── Pruebas del modulo CURSES
# ── Ejemplo de borrado de la pantalla
# ──────────────────────────────────────────────────────
import curses
import time

# ────── Constantes para determinar la visibilidad del cursor
ON = 2
OFF = 0
# ── Tiempo a esperar
# ── En segundos
WAIT = 3

# ────── Inicializacion
stdscr = curses.initscr()

# ── Inicializar los colores
curses.start_color()

# ── Definir el color '1' mediante su tinta y fondo
curses.init_pair(1, curses.COLOR_GREEN, curses.COLOR_BLACK)

# ── Variable con el identificador del par a usar
col_verde = curses.color_pair(1)

# ── Ocultar el cursor
curses.curs_set(OFF)

# ── Imprimir lineas de asteriscos
stdscr.addstr(5, 0, "*" * 30, col_verde)
stdscr.addstr("\n" + ("*" * 30), col_verde)
stdscr.addstr("\n" + ("*" * 30), col_verde)
stdscr.addstr("\n" + ("*" * 30), col_verde)
stdscr.addstr("\n" + ("*" * 30), col_verde)
stdscr.refresh()
time.sleep(WAIT)

# ── Borrar la pantalla
stdscr.clear()

# ── Esperar a que el usuario apriete una tecla
stdscr.addstr(12, 0, "\nPulsa una tecla", col_verde)
stdscr.getch()

# ── Volver a enseñar el cursor antes de terminar
curses.curs_set(ON)

# ── Terminar. Volver a la pantalla original del terminal
curses.endwin()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/curses-05-cls.gif)  

## Cambiando el color del fondo

El color del fondo de la ventana actual se cambia con la función `bkgd()`, a la que se le pasa como argumento el `par` creado con los atributos. La función establece esos atributos para todas las posiciones de la pantalla

En este ejemplo se cambia el fondo de la pantalla para pasar por 8 colores

* **Fichero**: 45-curses-background.py

```python
#!/usr/bin/env python3
# ──────────────────────────────────────────────────────
# ── Pruebas del modulo CURSES
# ── Ejemplo de borrado de la pantalla
# ──────────────────────────────────────────────────────
import curses
import time

# ────── Constantes para determinar la visibilidad del cursor
ON = 2
OFF = 0
# ── Tiempo a esperar
# ── En segundos
WAIT = 1

# ────── Inicializacion
stdscr = curses.initscr()

# ── Inicializar los colores
curses.start_color()

# ── Definir colores a usar
curses.init_pair(1, curses.COLOR_WHITE, curses.COLOR_BLUE)
curses.init_pair(2, curses.COLOR_WHITE, curses.COLOR_GREEN)
curses.init_pair(3, curses.COLOR_WHITE, curses.COLOR_YELLOW)
curses.init_pair(4, curses.COLOR_WHITE, curses.COLOR_RED)
curses.init_pair(5, curses.COLOR_WHITE, curses.COLOR_MAGENTA)
curses.init_pair(6, curses.COLOR_WHITE, curses.COLOR_CYAN)
curses.init_pair(7, curses.COLOR_WHITE, curses.COLOR_WHITE)
curses.init_pair(8, curses.COLOR_WHITE, curses.COLOR_BLACK)

# ── Variable con el identificador del par a usar
col1 = curses.color_pair(1)
col2 = curses.color_pair(2)
col3 = curses.color_pair(3)
col4 = curses.color_pair(4)
col5 = curses.color_pair(5)
col6 = curses.color_pair(6)
col7 = curses.color_pair(7)
col8 = curses.color_pair(8)

# ── Ocultar el cursor
curses.curs_set(OFF)

# ── Cambiar color del fondo
stdscr.bkgd(col1)

# ── Imprimir mensaje
stdscr.addstr(5, 0, "Mensaje de prueba")
stdscr.refresh()
time.sleep(WAIT)

# ── Cambiar color del fondo
stdscr.bkgd(col2)
stdscr.refresh()
time.sleep(WAIT)

# ── Cambiar color del fondo
stdscr.bkgd(col3)
stdscr.refresh()
time.sleep(WAIT)

# ── Cambiar color del fondo
stdscr.bkgd(col4)
stdscr.refresh()
time.sleep(WAIT)

# ── Cambiar color del fondo
stdscr.bkgd(col5)
stdscr.refresh()
time.sleep(WAIT)

# ── Cambiar color del fondo
stdscr.bkgd(col6)
stdscr.refresh()
time.sleep(WAIT)

# ── Cambiar color del fondo
stdscr.bkgd(col7)
stdscr.refresh()
time.sleep(WAIT)

# ── Cambiar color del fondo
stdscr.bkgd(col8)
stdscr.refresh()
time.sleep(WAIT)

# ── Volver a enseñar el cursor antes de terminar
curses.curs_set(ON)

# ── Terminar. Volver a la pantalla original del terminal
curses.endwin()
```

Este es el resultado

![](https://github.com/Obijuan/Learn-python/blob/main/wiki/L2/curses-06-background.gif)  

# Otros módulos ANSI

Existe muchos módulos python, instalables como paquetes a través de PyPi, que nos permiten trabajar con códigos ANSI para hacer ventanas de texto, diálogos de entrada, animaciones, menús...

Aquí se resumen algunos:

* [Termcolor](https://pypi.org/project/termcolor/). Módulo básico para Imprimir texto con colores y estilos. Similar a Colorama
* [Blessed](https://pypi.org/project/blessed/). Módulo avanzado que permite manejar colores, estilos de texto, posicionamiento del cursor, detección de teclas y redimensionamiento de ventana de forma portátil y sencilla
* [Urwid](https://urwid.org/index.html). Crear interfaces de usuario completas, con widgets, manejo de eventos y layouts complejos  
* [Prompt_toolkit](https://github.com/prompt-toolkit/python-prompt-toolkit). Construcción de aplicaciones avanzadas e interactivas en la línea de comandos
* [Textual](https://textual.textualize.io): Entorno para el desarrollo rápido de aplicaciones visuales en modo texto
* [npyscren](https://npyscreen.readthedocs.io/introduction.html): Creación rápida de interfaces gráfcas en modo texto
* [ascimatics](https://asciimatics.readthedocs.io/en/stable/): Creación de animaciones ASCII    

# Conclusiones

Ya sabemos cómo **mostrar información en la consola**, y controlarla para establecer **colores** y la **posición** donde imprimir. Por el caminos hemos aprendido también a utilizar **cadenas** y **variables de tipo string**. También hemos adquirido la capacidad de construir nuestros propios **módulos**, y cómo usarlos desde nuestros programas. Esta capacidad es muy importante. Nos permite **modularizar** y **simplificar** nuestros programas

Lo siguiente que necesitamos aprender, para seguir simplificando los programas, es agrupar trozos de código en **funciones**, para así fomentar la **reutilización**, y poder llevarnosla a otros módulos. Esto es lo que veremos en la siguiente sesión

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

[![](https://github.com/Obijuan/Learn-python/raw/refs/heads/main/wiki/Common/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en)  

# Enlaces
* [Sesión L1: Terminales: De la pluma al terminal](https://github.com/Obijuan/Learn-computers/wiki/Terminales)   
* [Código ascii](https://github.com/Obijuan/Learn-computers/wiki/Terminales#c%C3%B3digo-ascii). Apartado dentro del cuaderno técnico sobre Terminales: De la pluma al terminal  
* [Tabla completa de caracteres unicode](https://symbl.cc/es/unicode-table/)  
* [Otra web con los caracteres y conceptos definidos en UNICODE](https://www.compart.com/en/unicode/)  
* [Códigos ANSI](https://en.wikipedia.org/wiki/ANSI_escape_code)  
* [Paquete Colorama](https://pypi.org/project/colorama/)
* [Colorama en Github](https://github.com/tartley/colorama/tree/master)    

