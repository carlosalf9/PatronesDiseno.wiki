# Investigación de 6 Patrones de Diseño
 Por: Carlos Alfredo Caraguay.
## Patrones Estructurales "Adapter" en Python

El patrón de adaptador funciona como un puente entre dos interfaces incompatibles. Este tipo de patrón de diseño viene bajo patrón estructural ya que este patrón combina la capacidad de dos interfaces independientes.

Este patrón involucra una sola clase, que se encarga de unir funcionalidades de interfaces independientes o incompatibles. 

**PROBLEMA**

Imagina que estás creando una aplicación que muestra los datos sobre todos los diferentes tipos de vehículos presentes. Toma los datos de las API de diferentes organizaciones de vehículos en formato XML y luego muestra la información.
Pero suponga que en algún momento desea actualizar su aplicación con algoritmos de aprendizaje automático que funcionan a la perfección con los datos y solo obtienen los datos importantes. Pero hay un problema, solo toma datos en formato JSON.
Será un enfoque realmente deficiente realizar cambios en el algoritmo de aprendizaje automático para que tome datos en formato XML.++


![](https://media.geeksforgeeks.org/wp-content/uploads/20200127100202/Problem-Adapter-Method.png)

SOLUCCION:

Para resolver el problema que definimos anteriormente, podemos usar el Método Adaptador que ayuda al crear un objeto Adaptador.
Para usar un adaptador en nuestro código:

1.El cliente debe realizar una solicitud al adaptador llamando a un método utilizando la interfaz de destino.
2.Usando la interfaz Adaptee, el Adaptador debe traducir esa solicitud en el adaptado.
3. Resultado de la llamada se recibe el cliente y éste desconoce la presencia del Adaptador.


Dog - Cycle 

human - Truck 

car - Car 
  
class MotorCycle: 
  
    """Class for MotorCycle"""
  
    def __init__(self): 
        self.name = "MotorCycle"
  
    def TwoWheeler(self): 
        return "TwoWheeler"
  
  
class Truck: 
  
    """Class for Truck"""
  
    def __init__(self): 
        self.name = "Truck"
  
    def EightWheeler(self): 
        return "EightWheeler"
  
  
class Car: 
  
    """Class for Car"""
  
    def __init__(self): 
        self.name = "Car"
  
    def FourWheeler(self): 
        return "FourWheeler"
  
class Adapter: 
    """ 
    Adapts an object by replacing methods. 
    Usage: 
    motorCycle = MotorCycle() 
    motorCycle = Adapter(motorCycle, wheels = motorCycle.TwoWheeler) 
    """
  
    def __init__(self, obj, **adapted_methods): 
        """We set the adapted methods in the object's dict"""
        self.obj = obj 
        self.__dict__.update(adapted_methods) 
  
    def __getattr__(self, attr): 
        """All non-adapted calls are passed to the object"""
        return getattr(self.obj, attr) 
  
    def original_dict(self): 
        """Print original object dict"""
        return self.obj.__dict__ 
  
  
""" main method """
if __name__ == "__main__": 
  
    """list to store objects"""
    objects = [] 
  
    motorCycle = MotorCycle() 
    objects.append(Adapter(motorCycle, wheels = motorCycle.TwoWheeler)) 
  
    truck = Truck() 
    objects.append(Adapter(truck, wheels = truck.EightWheeler)) 
  
    car = Car() 
    objects.append(Adapter(car, wheels = car.FourWheeler)) 
  
    for obj in objects: 
       print("A {0} is a {1} vehicle".format(obj.name, obj.wheels())) 


**VENTAJAS**

1. **Principio de Responsabilidad Única**: Podemos lograr el principio de Responsabilidad Única con el Método Adaptador porque aquí podemos separar el código concreto de la lógica primaria del cliente.

2. **Flexibilidad**: el método del adaptador ayuda a lograr la flexibilidad y la reutilización del código.

3. **Clase menos complicada**: nuestra clase de cliente no es complicada por tener que usar una interfaz diferente y puede usar polimorfismo para intercambiar entre diferentes implementaciones de adaptadores.

4. **Principio abierto / cerrado**: podemos introducir las clases ne wadapter en el código sin violar el principio abierto / cerrado

**DESVENTAJAS**

1. **Complejidad del código**: a medida que hemos introducido el conjunto de nuevas clases, objetos e interfaces, la complejidad del código definitivamente aumenta.

2. **Adaptabilidad**: La mayoría de las veces, requerimos muchas adaptaciones con la cadena adaptee para alcanzar la compatibilidad que queremos.
