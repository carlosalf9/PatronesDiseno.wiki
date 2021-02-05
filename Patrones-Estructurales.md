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
