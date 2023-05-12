
Python viene con multitud de tipos de datos integrados como, dict, list, set.

__Clases:__

Una __clase__ es un tipo de dato definido por el usuario, y la crear instancias de una clase hace relación a la creación de objetos de ese tipo. Las clases y los objetos son considerados los principales bloques de desarrollo para Python.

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

Los __métodos estáticos__ pertenecen a la clase, aunque no dependen ni de la clase ni de una instancia de esta. Este tipo de métodos se utilizan normalmente cuando están ligados de alguna forma a la clase, por lo que no vale la pena tenerlos en un módulo separado de esta.

Para declarar un método estático, solo necesitamos usar el decorador @staticmethod y nuestro método estático.

Un ejemplo podría ser una clase que se encargase de realizar operaciones matemáticas sencillas:

class Math:

    @staticmethod
    def sumar(num1, num2):
        return num1 + num2

    @staticmethod
    def restar(num1, num2):
        return num1 - num2

    @staticmethod
    def multiplicar(num1, num2):
        return num1 * num2

    @staticmethod
    def dividir(num1, num2):
        return num1 / num2


Los __métodos de clase__ son métodos que se usan para realizar operaciones en el ámbito de clase y NO al generar una instancia. Para crear un método de clase, debemos usar el decorador @classmethod y en el método debemos añadir como primer parámetro cls.

Un ejemplo y te lo explico:

class Perro:
    peso = 30

    def __init__(self, peso):
        self.peso = peso

    @classmethod
    def get_peso_promedio(cls):
        return cls.peso

labrador = Perro(25)


Programación.net. (s. f.). Cómo funcionan las clases y objetos en Python. Recuperado el 11 de mayo de 2023, de: https://programacion.net/articulo/como_funcionan_las_clases_y_objetos_en_python_1505

CosasDeDevs.com. (2022). Métodos de clase y métodos estáticos en Python. Recuperado el 11 de mayo de 2023, de: https://cosasdedevs.com/posts/metodos-clase-metodos-estaticos-python/#:~:text=M%C3%A9todos%20de%20clase%20en%20Python,a%C3%B1adir%20como%20primer%20par%C3%A1metro%20cls.

