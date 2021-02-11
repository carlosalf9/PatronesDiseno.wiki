# Investigación de 6 Patrones de Diseño
 Por: Carlos Alfredo Caraguay.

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

**Referencias:**

[1]. “The Factory Method Pattern and Its Implementation in Python – Real Python.” https://realpython.com/factory-method-python/ (accessed Feb. 11, 2021).
 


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



## Patron de Creación Protoype en Php.

El patrón de diseño de prototipos es interesante en su uso de una clonacióntécnica para replicar objetos instanciados. Los nuevos objetos se crean copiando instancias prototípicas. En este contexto, las instancias se refieren a clases concretas instanciadas. El propósito es reducir el costo de instanciar objetos mediante la clonación. En lugar de crear instancias de nuevos objetos de una clase, se puede usar un clon de una instancia existente.


![](https://learning.oreilly.com/library/view/learning-php-design/9781449344900/httpatomoreillycomsourceoreillyimages1529744.png)


Clientclase es una parte integral del patrón de diseño de Prototype. El cliente crea una instancia de un prototipo concreto a través de la interfaz Prototype que incluye un método de clonación de algún tipo. Afortunadamente, PHP tiene un **clone()método** integrado que se puede utilizar dentro del patrón de diseño. Como verá, los conceptos básicos del diseño son bastante simples.

**Como usar el patrón**

El patrón Prototype también se ha utilizado para crear una estructura organizativa donde se puede crear y cubrir un número finito de puestos en función de la organización real. Se han utilizado prototipos donde se ha creado un objeto de dibujo utilizando composición y luego se ha clonado para diferentes versiones. Un último ejemplo podría estar en el desarrollo de juegos, donde un guerrero prototipo podría clonarse para agregar números y tipos a un ejército.


## Ejemplo: 

La clave para trabajar con el patrón de diseño del prototipo en PHP es comprender cómo utilizar la función incorporada, __clone(). 


<? php
clase HelloClone
{
    private $ builtInConstructor;
    función pública __construct ()
    {
        echo "¡Hola, clon! <br />";
        $ this-> builtInConstructor = "Creación del constructor <br />";
    }

    función pública doWork ()
    {
        echo $ this-> builtInConstructor;
        echo "¡Estoy haciendo el trabajo! <p />";

    }
}
// Ejecutar constructor
$ original = new HelloClone ();
$ original-> doWork ();

// El clon no inicia el constructor
$ cloneIt = clon $ original;
$ cloneIt-> doWork ();

?>

La clase concreta Personas una extensión de la CloneMeclase abstracta. En el ejemplo , una instancia de Personas instanciada por $worker. Entonces ahora, $workeres un Personobjeto. A continuación, una segunda variable de instancia $slacker, clona la $workerinstancia de Person. Tiene acceso a las mismas propiedades que $workery puede cambiarlas como lo Persona haría una instancia directa de la clase


![](https://learning.oreilly.com/library/view/learning-php-design/9781449344900/httpatomoreillycomsourceoreillyimages1529745.png.jpg)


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



## Patron de Comportamiento Observador

El patrón de observador es un patrón de diseño de software en el que un objeto, llamado sujeto, mantiene una lista de sus dependientes, llamados observadores, y les notifica automáticamente de cualquier cambio de estado, generalmente llamando a uno de sus métodos. Se utiliza principalmente para implementar sistemas de manejo de eventos distribuidos. El patrón Observer también es una parte clave en el patrón arquitectónico conocido modelo-vista-controlador

La idea básica es que un objeto (el 'sujeto') enviará una notificación a un 'observador' si cambia el estado del sujeto. Puede crear una dependencia 'uno a muchos' (un tema, pero muchas dependencias cambian).

La biblioteca PHP estándar en realidad proporciona una interfaz de observador / sujeto incorporada : SplObserver y SplObserver .

Para elaborar más sobre este patrón de diseño, estoy tomando el ejemplo de un simulador que muestra el valor de diferentes monedas frente al dólar estadounidense. Suponemos que el simulador muestra el precio y también actualiza el precio a intervalos regulares.

**Ejemplo:**

interface SplSubject {

/* Methods */

public function attach ( SplObserver $observer );

public function detach ( SplObserver $observer );

public function notify (  );
}



interface SplObserver {

/* Methods */

public function update ( SplSubject $subject ) 

}


**Como Funciona**

Para el resto de este ejemplo, voy a fingir que tenemos un sistema de blogs. Cada vez que se agrega un comentario de blog a una publicación de blog, debe hacer algunas cosas (enviar un correo electrónico al autor de la publicación de blog, aumentar el recuento de 'número de comentarios', enviar un correo electrónico a todos los demás comentaristas que se agregó otro comentario).[1]

El tema
Esto tiene una lista de todos los observadores, que luego recorrerá (foreach) y activará el método :: update () de cada uno



/**

 * Class Comment

 */

class AddedComment implements SplSubject

{

    /**

     * Array of the observers

     *

     * @var array

     */

    protected $observers = [];

    /**

     * The comment text that was just added for our pretend blog comment

     * @var string

     */


    public $comment_text;
    /**

     * The ID for the blog post that this just added blog comment relates to

     * @var int

     */

    public $post_id;

    /**

     * Comment constructor - save the $comment_text (for the recently submitted comment) and the $post_id that this blog comment relates to.

     * @param $comment_text

     * @param $post_id

     */

    public function __construct($comment_text, $post_id)

    {

        $this->comment_text = $comment_text;

        $this->post_id = $post_id;

    }

    /**

     * Add an observer (such as EmailAuthor, EmailOtherCommentators or IncrementCommentCount) to $this->observers so we can cycle through them later

     * @param SplObserver $observer

     * @return AddedComment

     */

    public function attach(SplObserver $observer)

    {

        $key = spl_object_hash($observer);

        $this->observers[$key] = $observer;

        return $this;

    }

    /**

     * Remove an observer from $this->observers

     * @param SplObserver $observer

     */

    public function detach(SplObserver $observer)

    {

        $key = spl_object_hash($observer);

        unset($this->observers[$key]);

    }

    /**

     * Go through all of the $this->observers and fire the ->update() method.

     *

     * (In Laravel and other frameworks this would often be called the ->handle() method.)

     *

     * @return mixed

     */

    public function notify()

    {

        /** @var SplObserver $observer */
        foreach ($this->observers as $observer) {
            $observer->update($this);
        }
    }
}


Las partes importantes para este ejemplo básico son el attach()método (para que podamos agregar los observadores más adelante) y la notify()función (para que podamos pasar por cada observador y activar el método :: update () en ellos.

Para este ejemplo, usaré tres observadores. Todos son muy similares en este ejemplo


/**

 * Class EmailAuthor

 * When ->update is called it should email the author of the blog post id.

 *

 */

class EmailAuthor implements SplObserver

{
    public function update(SplSubject $subject)

    {

        echo __METHOD__ . " Emailing the author of post id: " . $subject->post_id . " that someone commented with : " . $subject->comment_text . "\n";
    }

}

/**
 * Class EmailOtherCommentators

 * When ->update() is called it should email other comment authors who have also commented on this blog post

 */

class EmailOtherCommentators implements SplObserver

{

    public function update(SplSubject $subject)

    {

        echo __METHOD__ . " Emailing all other comment authors who commented on " . $subject->post_id . " that someone commented with : " . $subject-
>comment_text . "\n";

    }

}

/**
 * Class IncrementCommentCount

 * Add 1 to the comment count column for the blog post.

 *
 * update blogposts.comment_count = comment_count + 1 where id = ?

 */
class IncrementCommentCount implements SplObserver

{
    public function update(SplSubject $subject)

    {
        echo __METHOD__ . " Updating comment count to + 1 for blog post id: " . $subject->post_id ."\n";

    }
}


**Referencia **

[1]. “Explicación del patrón de diseño de PHP Observer (fácil de entender) - Web dev, etc.” https://webdevetc.com/blog/observer-design-pattern-in-php/ (accessed Feb. 11, 2021).






