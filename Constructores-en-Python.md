Un constructor en python es el primer método que se llama en la creación de objetos. Siempre es parte de una clase (los métodos de un objeto se definen en una clase).

El constructor siempre se llama al crear un nuevo objeto. Se puede utilizar para inicializar variables de clase y rutinas de inicio.
El constructor en python te permite establecer variables para el objeto inmediatamente.

El constructor siempre se nombra def __init__(self):.

La siguiente imagen muestra dos clases, con un constructor cada una (resaltado).

Hay algunas reglas para los constructores en pyhon:

* Se debe definir un constructor con el nombre __init__.
* Un constructor debe definirse con la palabra clave self en sus parámetros.
* Un constructor no puede devolver ningún valor, excepto Ninguno.
* Solo se permite un constructor para una clase.
* Solo para la inicialización de objetos.

__Tipos de constructores:__

* __Constructor predeterminado:__ el constructor predeterminado es un constructor simple que no acepta ningún argumento. Su definición tiene un solo argumento que es una referencia a la instancia que se está construyendo.
* __constructor parametrizado:__ el constructor con parámetros se conoce como constructor parametrizado. El constructor parametrizado toma su primer argumento como una referencia a la instancia que se está construyendo conocida como self y el programador proporciona el resto de los argumentos.

class Mascota():
    nombre = ""
    edad = 0

    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad
        # Aquí pueden ir más cosas que se hacen en un constructor

    def saludar(self):
        print("¡Hola! Me llamo {} y mi edad es {}".format(
            self.nombre, self.edad))

__Ejemplo de constructor predeterminado:__

![image](https://github.com/ProOrientadaObjetos-P-D-AA2023/deber-2-alexsan11/assets/115738993/201c330f-fe6e-403d-b26c-03e91c21bd6c)

__Ejemplo del constructor parametrizado:__

![image](https://github.com/ProOrientadaObjetos-P-D-AA2023/deber-2-alexsan11/assets/115738993/38e23bbb-97e7-4fc5-a40c-7e8358b2ae07)
 
------------------------------

ElBlogPython.com. (2019). Programación orientada a objetos con Python. Recuperado el 11 de mayo de 2023, de: https://elblogpython.com/programacion-orientada-a-objetos-con-python/constructores-en-python/

BarcelonaGeeks.com. (2017). Constructores en Python. Recuperado el 11 de mayo de 2023, de: https://barcelonageeks.com/constructores-en-python/