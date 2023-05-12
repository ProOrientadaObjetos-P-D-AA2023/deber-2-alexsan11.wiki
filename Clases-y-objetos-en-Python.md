
Python viene con multitud de tipos de datos integrados como, dict, list, set.

__Clases y Objetos:__

Una __clase__ es un tipo de dato definido por el usuario, y la crear instancias de una clase hace relación a la creación de objetos de ese tipo. Las clases y los objetos son considerados los principales bloques de desarrollo para Python.

Los __objetos__ tienen individualidad, y múltiples nombres (en muchos ámbitos) pueden vincularse al mismo objeto. Esto se conoce como aliasing en otros lenguajes. Normalmente no se aprecia esto a primera vista en Python, y puede ignorarse sin problemas cuando se maneja tipos básicos inmutables (números, cadenas, tuplas).
Tipos de objetos: Objetos clase, Objetos instancia, Objetos método:

* La estructura de clase más simple en Python luciría de la siguiente manera:

class ClassName:

    statements

* La sentencia pass no hace nada. Puede ser utilizada cuando se requiere una sentencia sintácticamente pero programa no requiere acción alguna.

class Person:

    pass

Para crear una instancia (objeto) de esta clase, simplemente haremos lo siguiente:

jorge =  Person()

* Hemos creado un nuevo objeto jorge del tipo Person. Para crear un objeto debemos escribir el nombre de la clase, seguido de unos paréntesis.
* Podemos identificar de qué clase es jorge, y qué espacio ocupa en la memoria escribiendo: print jorge. En ese caso, obtendrás algo similar a:
< __main__.Person instance at 0x109a1cb48 >

__Métodos:__

se definen con la palabra clave def y cuentan con el mismo formato que las funciones.

class Person:

    name = ''

    school = ''
     
    def print_name(self):
        print self.name
         
    def print_school(self):
        print self.school
     
jorge = Person()

jorge.name = 'Jorge'

jorge.school = 'Universidad de la vida'

jorge.print_name()

jorge.print_school()

Con las clases serás capaz de crear tus propios tipos de datos, y con los objetos serás capaz de crear instancias de estos tipos de datos.

Programación.net. (s. f.). Cómo funcionan las clases y objetos en Python. Recuperado el 11 de mayo de 2023, de: https://programacion.net/articulo/como_funcionan_las_clases_y_objetos_en_python_1505

Python Software Foundation. (2023). Tutorial de Python 3.9.7: 9. Clases. Recuperado el 11 de mayo de 2023, de:
https://docs.python.org/es/3/tutorial/classes.html
