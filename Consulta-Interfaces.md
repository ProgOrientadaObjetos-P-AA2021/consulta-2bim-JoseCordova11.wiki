### **Interfaces en Java**

Un aspecto fundamental de las interfaces en Java es que hace una interfaz de forma genérica separa la especificación de una clase (qué hace) de la implementación (cómo lo hace).
Una interfaz es sintácticamente similar a una clase abstracta, en la que puede especificar uno o más métodos que no tienen cuerpo, el método abstracto define la firma de un método pero no proporciona ninguna implementación. Una subclase debe proporcionar su propia implementación de cada método abstracto definido por su superclase.

Otra ventaja clara de las interfaces es que nos permiten declarar constantes que van a estar disponibles para todas las clases que queramos lo cual nos ahorra código evitando tener que escribir las mismas declaraciones de constantes en diferentes clases.

Ejemplo(figura 1)

***

### **Interface segregation**
El principio de segregación de la interfaz establece que los clientes de un programa dado solo deberían conocer de este aquellos métodos que realmente usan, y no aquellos que no necesitan usar.
También se puede definir como la priorización de la creación de múltiples interfaces específicas, en lugar de una única interfaz de uso general. Como resultado de su aplicación, se facilita mantener una arquitectura desacoplada, resultando más sencillo realizar refactorizaciones y modificaciones.

Las interfaces proporcionan una capa de abstracción que nos ayudan a desacoplar módulos. De esta manera, la interfaz define el comportamiento que nuestro código espera para comunicarse con otros módulos, a través de un conjunto de métodos y propiedades.

Ejemplo(figura 2)