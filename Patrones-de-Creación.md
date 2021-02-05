## Patrones de Creacion Factory Method en Python.

El método de fábrica es un patrón de diseño de creación que permite que una interfaz o una clase cree un objeto, pero permite que las subclases decidan qué clase u objeto instanciar. Usando el método Factory, tenemos las mejores formas de crear un objeto. Aquí, los objetos se crean sin exponer la lógica al cliente y para crear el nuevo tipo de objeto, el cliente utiliza la misma interfaz común.

**EJEMPLO:**

Supongamos que hemos creado una aplicación cuyo objetivo principal es traducir un idioma a otro y actualmente nuestra aplicación solo funciona con 10 idiomas. Ahora nuestra aplicación se ha vuelto muy popular entre la gente, pero la demanda ha crecido repentinamente para incluir 5 idiomas más.
Por lo tanto los desarrolladores tienen que cambiar todo el código porque ahora la mayor parte del código está acoplado solo con los lenguajes existentes y es por eso que los desarrolladores tienen que hacer cambios en todo el código base, lo cual es realmente una tarea difícil de hacer.

class FrenchLocalizer: 
  
    """ simplemente devuelve la versión francesa """
  
    def __init__(self): 
  
        self.translations = {"car": "voiture", "bike": "bicyclette", 
                             "cycle":"cyclette"} 
  
    def localize(self, message): 
  
        """cambia el mensaje usando traducciones"""
        return self.translations.get(msg, msg) 
  
class SpanishLocalizer: 
    """it simply returns the spanish version"""
  
    def __init__(self): 
  
        self.translations = {"car": "coche", "bike": "bicicleta", 
                             "cycle":"ciclo"} 
  
    def localize(self, msg): 
  
        """change the message using translations"""
        return self.translations.get(msg, msg) 
  
class EnglishLocalizer: 
    """Simplemente devuelva el mismo mensaje"""
  
    def localize(self, msg): 
        return msg 
  
if __name__ == "__main__": 
  
    # método principal para llamar a otros 
    f = FrenchLocalizer() 
    e = EnglishLocalizer() 
    s = SpanishLocalizer() 
  
    # lista de cadenas
    message = ["car", "bike", "cycle"] 
  
    for msg in message: 
        print(f.localize(msg)) 
        print(e.localize(msg)) 
        print(s.localize(msg)) 


**SOLUCIÓN:**

La solución es reemplazar las llamadas directas de construcción de objetos con llamadas al método de fábrica especial. En realidad, no habrá diferencia en la creación de objetos, pero se llaman dentro del método de fábrica .

![](https://media.geeksforgeeks.org/wp-content/uploads/20200116152733/solution_factory-_diagram.png)

**CODIGO USANSO EL PATRON DE CREACIÓN FACTORY METHOD**


class FrenchLocalizer: 
  
    """ it simply returns the french version """
  
    def __init__(self): 
  
        self.translations = {"car": "voiture", "bike": "bicyclette", 
                             "cycle":"cyclette"} 
  
    def localize(self, message): 
  
        """change the message using translations"""
        return self.translations.get(msg, msg) 
  
class SpanishLocalizer: 
    """it simply returns the spanish version"""
  
    def __init__(self): 
        self.translations = {"car": "coche", "bike": "bicicleta", 
                             "cycle":"ciclo"} 
  
    def localize(self, msg): 
  
        """change the message using translations"""
        return self.translations.get(msg, msg) 
  
class EnglishLocalizer: 
    """Simply return the same message"""
  
    def localize(self, msg): 
        return msg 
  
def Factory(language ="English"): 
  
    """Factory Method"""
    localizers = { 
        "French": FrenchLocalizer, 
        "English": EnglishLocalizer, 
        "Spanish": SpanishLocalizer, 
    } 
  
    return localizers[language]() 
  
if __name__ == "__main__": 
  
    f = Factory("French") 
    e = Factory("English") 
    s = Factory("Spanish") 
  
    message = ["car", "bike", "cycle"] 
  
    for msg in message: 
        print(f.localize(msg)) 
        print(e.localize(msg)) 
        print(s.localize(msg)) 

**Ventajas de utilizar el método de fábrica:**

Se pueded agregar fácilmente los nuevos tipos de productos sin alterar el código de cliente existente.

Generalmente, se evita el acoplamiento estrecho entre los productos y las clases y objetos del creador.

**Desventajas de usar el método de fábrica:**

Para crear un objeto de producto concreto en particular, el cliente puede tener que subclasificar la clase de creador.

Termina con una gran cantidad de archivos pequeños, es decir, desorden de archivos.