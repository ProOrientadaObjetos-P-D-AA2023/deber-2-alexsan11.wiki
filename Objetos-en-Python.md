¿Qué es un objeto?
Un objeto es una estructura de datos personalizada que contiene datos y código:
<html>
<body>
<!--StartFragment-->

Elementos | ¿Qué son? | ¿Cómo se llaman? | ¿Cómo se identifican?
-- | -- | -- | --
Datos | Variables | Atributos | Mediante sustantivos
Código | Funciones | Métodos | Mediante verbos

<!--EndFragment-->
</body>
</html>

Un objeto representa una instancia única de alguna entidad (a través de los valores de sus atributos) e interactúa con otros objetos (o consigo mismo) a través de sus métodos.

Los objetos constan de:

__Estado:__ es el atributo o atributos de un objeto. También hace referencia a sus propiedades.

__Comportamiento:__ son los métodos de un objeto. El comportamiento también refleja la respuesta de un objeto a otros objetos.

__Identidad:__ es el nombre único de un objeto y permite que este interactúe con otros

eamos un ejemplo:


# Instanciando una clase
  
class Gato:
 
    # Creamos la clase y definimos los atributos
    attr1 = "Antonio"
    attr2 = "gato"
 
    # Definimos el método
    def div(self):
        print("Soy", self.attr1)
        print("Soy un", self.attr2)
 
# Instanciación del objeto
Rodger = Dog()
 
print(Rodger.attr1)
Rodger.fun()

---------------------------------------------------
KeepCoding.io. (2021). Cómo funcionan las clases y objetos en Python. Recuperado el 11 de mayo de 2023, de: https://keepcoding.io/blog/como-funcionan-las-clases-y-objetos-en-python/#Objetos

AprendePython.es. (2021). Programación Orientada a Objetos (POO) en Python. Recuperado el 11 de mayo de 2023, de: https://aprendepython.es/core/modularity/oop/
