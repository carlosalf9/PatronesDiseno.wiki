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





