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


