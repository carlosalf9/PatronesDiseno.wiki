## Patron Estructural Decorator en Php.

El patrón de diseño del decorador se usa para agregar nuevas características opcionales a nuestro código sin cambiar las clases existentes. Las nuevas características se agregan creando nuevas clases que pertenecen al mismo tipo que las clases existentes. 

Una empresa de fabricación de automóviles utiliza una interfaz para dictar a todas las clases de implementación que necesitan tener métodos de precio y descripción.

interface Car {

  function cost();

  function description();

}

La empresa fabrica diferentes tipos de automóviles, entre ellos: compacto, sedán, SUV y de lujo.

class Suv implements Car {
    function cost()
    {
      return 30000;
    }

    function description ()
    {
      return "Suv";
    }
}


![](https://phpenthusiast.com/theme/assets/images/blog/decorator-pattern-basic-classes.png)


**PROBLEMA:**

El problema comienza cuando los clientes tienen la opción de agregar características opcionales a su automóvil, como ruedas de alta gama, un alerón trasero o un techo solar. No nos gustaría cambiar las clases existentes para incluir características opcionales, por lo que necesitamos una mejor solución.

**SOLUCIÓN**

Cuando queremos agregar características opcionales a nuestro código, usamos el patrón decorador , que nos indica que agreguemos a las clases básicas que implementan la interfaz, una clase abstracta que también implementa la misma interfaz. La clase abstracta se utiliza como una superclase de la que heredan las clases de características .

EL Decorador

La clase abstracta CarFeature implementa la interfaz Car mientras que, al mismo tiempo, se usa como la superclase de la que heredan las clases de características concretas .


abstract class CarFeature implements Car {

  protected $car;

  function __construct(Car $car)

  {
    $this->car = $car;

  }

  abstract function cost();
  
  abstract function description();
}


La clase abstracta CarFeature implementa la interfaz Car de una manera inusual al redefinir los métodos de la interfaz como métodos abstractos . La clase abstracta también contiene una referencia a un objeto que se creó a partir de una de las clases básicas.

**Las subclases que heredan el decorador**

Ahora, agreguemos la clase de concreto SunRoof que extiende el decorador CarFeature .


class SunRoof extends CarFeature {

    function cost ()

    {
        return $this->car->cost() + 1500;
    }

    function description()

    {
        return $this->car->description() . ",  sunroof";

    }
}

De la misma manera, podemos escribir una clase HighEndWheels que puede brindarle al cliente la opción de agregar ruedas de alta gama a su automóvil.

class HighEndWheels extends CarFeature {

    function cost ()

    {
        return $this->car->cost() + 2000;
    }

    function description()

    {
        return $this->car->description() . ",  high end wheels";
    }
}

El siguiente diagrama puede ayudarnos a comprender la estructura del código y la conexión entre las clases:


![](https://phpenthusiast.com/theme/assets/images/blog/decorator-pattern-implemented.png)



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


**CODIGO EN PYTHON**
  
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




