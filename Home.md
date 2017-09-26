Guía de estilo para codificar 
1. Los nombres de los archivos serán el nombre de la clase superior
2. Usaremos UTF-8
3. Se usará tabulador para identar
4. Los archivos contendrán autor y versión
5. En todo bloque de estructura de control se utilizarán las llaves
6. Las llaves se colocan la inicial una vez terminada la estructura de control, y la que cierra en el siguiente renglón de la última instrucción del bloque con la misma identación de la estructura de control
7. Se utilizarán tres espacios para identar
8. Una instrucción por línea
9. El límite en cada renglón serán 100 columnas
10. Cuando una instrucción sea mayor a las 100 columnas se deberá romper después de una coma(,), dos puntos (:), pipe (|) o después del primer paréntesis de un método. Cuando se rompa se deberán dejar 4 espacios
11. Línea en blanco cuando exista una separación lógica en el código, por ejemplo, métodos, indicaciones de los atributos que inician los métodos, entre las declaraciones según sea necesario para organizar el código en subsecciones lógicas.
12. Se debe dejar un espacio en blanco:
- Separar palabras reservadas de un paréntesis que abre ( en esa misma línea y de alguna llave de cierre } que las preceda.
-Antes de una llave abierta { . Excepciones:
                -@SomeAnnotation({a,b})
                -String[][]x = {{"foo"}}; (no se requiere entre {{)
-Para separar los operadores. (a + b, a == 1)
 
13. Los comentarios no serán alineados, se dejarán dos espacios para iniciar el comentario en la misma línea
14. Se recomienda declarar variables justo antes de usarlas para minimizar su alcance. (para que no ocupe espacio en memoria).
15. Todos los switch deben incluir un default. Se tendrá dos espacio identando las instrucciones dentro de cada case.
16. Todo método debe ser documentado. Se recomienda que cualquier parte del código que el programador considere dentro de los métodos puede ser también comentado.
17. El orden de los modificadores de acceso será: public protected private abstract default static final transient volatile synchronized native strictfp.
18. Identificadores:
-Los paquetes se escriben en lowerCamelCase
- Todas las clases inician con letra mayúscula en cada palabra (UpperCamelCase)
- Los métodos, variables, parámetros empezará con la primer palabra en minúscula y las siguientes empezarán con mayúscula. (lowerCamelCase)
- Las constantes se escriben con mayúsculas, separando con guiones bajos las palabras.
 
Nomenclatura
En todos los elementos siguientes se debe considerar UpperCamelCase en caso de utilizar varias palabras para describir el objeto. En ningún caso el texto seguido del prefijo deberá superar a 3 palabras.

GUI
Todas las interfaces gráficas deberán llevarán iniciar con el prefijo GUI con un guión bajo, seguido el verbo en infinitivo de la acción representativa que se hará en ella. Opcional un sustantivo. Por ejemplo, GUI_IniciarSesion
En caso de no contar con un verbo representativo se hará la excepción de añadir solo sustantivo.                       

Botones
Todos los elementos botón declarados en el programa deberán iniciar con el prefijo button seguidos de su acción representativa.

ComboBox/ChoiceBox
Todos los elementos deberán tener el prefijo combo seguidos de su acción representativa.

Label
Todas los elementos label deberán iniciar con el prefijo  label  seguidos de una o más palabras representativas del texto.

TextArea
Todas los elementos TextArea deberán iniciar con el prefijo tArea  seguidos de una o más palabras representativas del texto.

TextField
Todas los elementos TextField deberán iniciar con el prefijo tField  seguidos de una o más palabras representativas del texto.

PasswordField
Todas los elementos PasswordField deberán iniciar con el prefijo pField  seguidos de una o más palabras representativas del texto.

Table
Todas los elementos Table deberán iniciar con el prefijo table seguidos de una o más palabras representativas del texto.

Especificaciones elementos gráficos
Para el texto en los elementos label se deberá utilizar la tipografía Century Gothic. En caso de ser una línea deberá utilizarse número 16, si el texto es un título deberá usarse número 21.

Todas las ventanas deberán tener una dimensión de 1280x685px. Con excepción de las ventanas emergentes.

Todas las ventanas deberán tener una dimensión de px. Con excepción de las ventanas emergentes.

Los botones deberán tener un tamaño 120x30px y deberán tener un color background #e7a46c. Con excepción de los botones que su contenido exceda las dimensiones.


