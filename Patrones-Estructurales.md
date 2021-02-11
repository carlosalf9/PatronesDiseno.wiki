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

# Patrones Estructurales "Composite" en Python

El método compuesto es un patrón de diseño estructural que describe un grupo de objetos que se trata de la misma manera que una única instancia del mismo tipo de objetos. El propósito del método compuesto es componer objetos en estructuras de tipo árbol para representar las jerarquías completas y parciales.

Una de las principales ventajas de utilizar el método compuesto es que, en primer lugar, le permite componer los objetos en la estructura de árbol y luego trabajar con estas estructuras como un objeto individual o una entidad.

![](https://media.geeksforgeeks.org/wp-content/uploads/20200129122536/Composite-Structure.png)

**El patrón compuesto tiene cuatro participantes:**

![](https://media.geeksforgeeks.org/wp-content/uploads/20200129132054/Participants-Composite-Method.png)

**Componente:** el componente ayuda a implementar el comportamiento predeterminado de la interfaz común a todas las clases según corresponda. Declara la interfaz de los objetos en la composición y para acceder y administrar sus componentes secundarios.

**Hoja:** define el comportamiento de los objetos primitivos en la composición. Representa el objeto hoja en la composición.

**Compuesto:** almacena el componente hijo e implementa operaciones relacionadas con el hijo en la interfaz del componente.

**Cliente:** se utiliza para manipular los objetos de la composición a través de la interfaz del componente.

**Ejemplo:**

Imagine que estamos estudiando una estructura organizativa que consta de gerentes generales, gerentes y desarrolladores. Un gerente general puede tener muchos gerentes trabajando debajo de él y un gerente puede tener muchos desarrolladores debajo de él.
Suponga que tiene que determinar el salario total de todos los empleados. Entonces, ¿cómo determinarías eso?

Un desarrollador ordinario definitivamente probará el enfoque directo, revisará a cada empleado y calculará el salario total. ¿Parece fácil? no es así cuando se trata de implementación. Porque tenemos que conocer las clases de todos los empleados Gerente General, Gerente y Desarrolladores.
Incluso parece una tarea imposible de calcular a través de un enfoque directo en la estructura basada en árboles.

**Solución usando el método compuesto**

Una de las mejores soluciones al problema descrito anteriormente es utilizar el método compuesto trabajando con una interfaz común que declara un método para calcular el salario total.
Generalmente usaremos el método compuesto siempre que tengamos "compuestos que contengan componentes, cada uno de los cuales podría ser un compuesto".

![](https://media.geeksforgeeks.org/wp-content/uploads/20200129123750/Composite-Running-Example.png)

**CODIGO EN PYTHON**

class LeafElement: 
  
    '''Class representing objects at the bottom or Leaf of the hierarchy tree.'''
  
    def __init__(self, *args): 
  
        ''''Takes the first positional argument and assigns to member variable "position".'''
        self.position = args[0] 
  
    def showDetails(self): 
  
        '''Prints the position of the child element.'''
        print("\t", end ="") 
        print(self.position) 
  
  
class CompositeElement: 
  
    '''Class representing objects at any level of the hierarchy 
     tree except for the bottom or leaf level. Maintains the child 
      objects by adding and removing them from the tree structure.'''
  
    def __init__(self, *args): 
  
        '''Takes the first positional argument and assigns to member 
         variable "position". Initializes a list of children elements.'''
        self.position = args[0] 
        self.children = [] 
  
    def add(self, child): 
  
        '''Adds the supplied child element to the list of children 
         elements "children".'''
        self.children.append(child) 
  
    def remove(self, child): 
  
        '''Removes the supplied child element from the list of 
        children elements "children".'''
        self.children.remove(child) 
  
    def showDetails(self): 
  
        '''Prints the details of the component element first. Then, 
        iterates over each of its children, prints their details by 
        calling their showDetails() method.'''
        print(self.position) 
        for child in self.children: 
            print("\t", end ="") 
            child.showDetails() 
  
  
"""main method"""
  
if __name__ == "__main__": 
  
    topLevelMenu = CompositeElement("GeneralManager") 
    subMenuItem1 = CompositeElement("Manager1") 
    subMenuItem2 = CompositeElement("Manager2") 
    subMenuItem11 = LeafElement("Developer11") 
    subMenuItem12 = LeafElement("Developer12") 
    subMenuItem21 = LeafElement("Developer21") 
    subMenuItem22 = LeafElement("Developer22") 
    subMenuItem1.add(subMenuItem11) 
    subMenuItem1.add(subMenuItem12) 
    subMenuItem2.add(subMenuItem22) 
    subMenuItem2.add(subMenuItem22) 
  
    topLevelMenu.add(subMenuItem1) 
    topLevelMenu.add(subMenuItem2) 
    topLevelMenu.showDetails() 

**Ventajas**

**Principio abierto / cerrado:** como se permite la introducción de nuevos elementos, clases e interfaces en la aplicación sin romper el código existente del cliente, definitivamente sigue el principio abierto / cerrado

**Menor consumo de memoria:** Aquí tenemos que crear menos cantidad de objetos en comparación con el método ordinario, lo que seguramente reduce el uso de memoria y también logra alejarnos de errores relacionados con la memoria.

**Tiempo de ejecución mejorado:** crear un objeto en Python no toma mucho tiempo, pero aún podemos reducir el tiempo de ejecución de nuestro programa compartiendo objetos.

**Flexibilidad:** proporciona flexibilidad de estructura con clase o interfaz manejable, ya que define jerarquías de clases que contienen objetos primitivos y complejos.

**Desventajas**

**Restricción de los componentes:** el método compuesto dificulta la restricción del tipo de componentes de un compuesto. No es preferible usarlo cuando no desea representar una jerarquía total o parcial de los objetos.

**Estructura general del árbol:** el método compuesto producirá el árbol general general, una vez que se defina la estructura del árbol.

**Type-System of Language: **Como no está permitido utilizar el type-system del lenguaje de programación, nuestro programa debe depender de las verificaciones en tiempo de ejecución para aplicar las restricciones.



