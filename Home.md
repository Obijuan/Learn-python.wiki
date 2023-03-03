# Log

## 2023-03-03 (Marzo)  

Documentación personal sobre temas relacionados con python: pruebas, trozos de código, experimentos, etc... Es un borrador, y la información está muy desorganizada

Voy a reciclarme en python, para aprender cosas nuevas. Este es uno de los tutoriales que voy a seguir, que es el oficial:

https://docs.python.org/3/tutorial/

Python lo voy a usar para hacer shell scripts en Linux. Los podría hacer directamente en bash, pero prefiro hacerlos en python. Al final, el bash siempre se me acaba olvidando... y me parece muy críptico y poco legible

También lo quiero para continuar con el desarrollo de APIO, que está en python, y para crear diferentes utilidades para usar con la FPGA

### Tutorial python

Comienzo con la lectura del tutorial de python: https://docs.python.org/3/tutorial/

La biblioteca estándar de python está documentada aquí:  https://docs.python.org/3/library/index.html#library-index

#### 1. Whetting Your Appetite

No comentan nada nuevo. Sólo hacen énfasis en que una de las aplicaciones estrellas de python es precisamente la de hacer scripts para la shell... que es una de las cosas para las que yo lo quiero

#### 2. Using the Python Interpreter

Como estoy trabajando en ubuntu 22.04, el python que hay instalado en el sistema es el 3.10. Se ejecuta con `python3`:

```
obijuan@Hoth:~
$ python3
Python 3.10.6 (main, Nov 14 2022, 16:10:14) [GCC 11.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

El ejecutable está instalado aquí: /usr/bin/python3

```
$ which python3
/usr/bin/python3
obijuan@Hoth:~
$
```

Del intérprese se sale con el comando `quit()`:

```
$ python3
Python 3.10.6 (main, Nov 14 2022, 16:10:14) [GCC 11.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> quit()
obijuan@Hoth:~
```

Es posible ejecutar directamente comandos de python con el parámetro `-c`:

```
obijuan@Hoth:~
$ python3 -c "print('hello')"
hello
obijuan@Hoth:~
```

Con el parámetro `-i` se entra en el modo interactivo tras la ejecución del comando/script:

```
obijuan@Hoth:~
$ python3 -i -c "print('hello')"
hello
>>>
```

Todo esto funciona, por supuesto, con el `ipython3` (mismos parámetros)

##### 2.2. The Interpreter and Its Environment

Por defecto los ficheros en python se tratan con condificacion UTF-8. Esto nos permite usar los caracteres extendidos en el código, así como emoticonos 🙂️

Los ejemplos que haga relacionados con este tutorial los voy a guardar en la carpeta `Examples/Python-tutorial`, organizados por capítulo. 

Este es el primer ejemplo, del capítulo 2:  `01-shebang.py`

```python
#!/usr/bin/env python3

print("Hola🙂️")
```

Es un hola mundo pero que incluye en la primera línea el intérprete de python. De esta forma podemos convertir directamente el archivo a ejecutable y lanzarlo desde la consola:

```
obijuan@Hoth:~/Develop/Learn-python/Examples/Python-tutorial/Capitulo-2
$ ./01-shebang.py 
Hola🙂️
obijuan@Hoth:~/Develop/Learn-python/Examples/Python-tutorial/Capitulo-2
$ 
```

Todos los ejemplos los voy a desarrollar con VS-code. Tengo instalada la extensión de python de `intellisense` (que es la oficial). Para poder depurar y ejecutar los programas hay que crear el fichero `launch.json` dentro de la carpeta `.vscode`. Esta es la pinta que tiene:

(Es un fichero JSON con comentarios)

```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Current File",
            "type": "python",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal",
            "justMyCode": true
        }
    ]
}
```

Esto hace que por defecto se ejecute el programa usando el terminal intergrado del visual. Al ejecutarlo desde el visual (desde la parte de `Run and Debug`), se abre el terminal interno y aparece esto:

```
obijuan@Hoth:~/Develop/Learn-python
$  /usr/bin/env /bin/python3 /home/obijuan/.vscode/extensions/ms-python.python-2023.4.0/pythonFiles/lib/python/debugpy/adapter/../../debugpy/launcher 45021 -- /home/obijuan/Develop/Learn-python/Examples/Python-tutorial/Capitulo-2/01-shebang.py 
Hola🙂️
obijuan@Hoth:~/Develop/Learn-python
$ 
```

Si se ejecuta de nuevo se reutiliza el terminal ya abierto (no se abre otro nuevo). También se puede hacer que se ejecute por defecto desde un terminal externo cambiando la propiedad `console` del fichero `launch.json`

```json
...
"console": "externalTerminal",
...
```

##### 3. An Informal Introduction to Python

Algunos tipos básicos con:

* `int`:  Número entero
* `float`: Número en coma flotante
* `bool`: Booleano
* `str`: Cadenas

La función `type` devuelve el tipo:

```python
In [11]: type(34)
Out[11]: int

In [12]: type(34.3)
Out[12]: float

In [13]: type(True)
Out[13]: bool

In [14]: type("hola")
Out[14]: str
```

En las cadenas se usa el carácter `\` como escape, por ejemplo para mostrar comillas. Pero también es posible utilizar cadenas crudas (raw) en las que este carácter no se interpreta:

```python
In [1]: print('C:\some\name')
C:\some
ame
In [2]: print(r'C:\some\name')
C:\some\name
```

Con las 3 comillas `"""` se meten cadenas de texto incluyendo los saltos de línea

```python
#!/usr/bin/env python3

BOX = """
+----------+
|          |
+----------+
"""

print(BOX)
print(BOX)
```

Esto es lo que se muestra al ejecutar:

```
$ ./01-string-menu.py 

+----------+
|          |
+----------+


+----------+
|          |
+----------+

obijuan@Hoth:~/Develop/Learn-python/Examples/Python-tutorial/Capitulo-03
$ 
```

Es posible eliminar los saltos de línea de alguna línea en particular (por ejemplo de la primera y de la última) usando el carácter '\' al final de la línea. Esto es muy útil, por ejemplo, para hacer que las dos cajas anteriores aparezcan unidas

```python
#!/usr/bin/env python3

BOX = """\
+----------+
|          |
+----------+\
"""

print(BOX)
print(BOX)
```
Ahora obtenemos esto:

```
$ ./01-string-menu.py 
+----------+
|          |
+----------+
+----------+
|          |
+----------+
obijuan@Hoth:~/Develop/Learn-python/Examples/Python-tutorial/Capitulo-03
$ 
```



