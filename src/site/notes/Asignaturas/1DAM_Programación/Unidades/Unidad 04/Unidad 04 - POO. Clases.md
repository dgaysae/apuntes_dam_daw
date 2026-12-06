---
{"dg-publish":true,"dg-permalink":"/apuntes/1-dam-programacion/unidades/unidad-04-poo-clases/","permalink":"/apuntes/1-dam-programacion/unidades/unidad-04-poo-clases/","tags":["programación/poo","java/poo","java/poo/clases"],"dg-note-properties":{"modulo":"[[Módulos/Programación]]","libro":"[[Libros/Programación (1º DAM, 1º DAW)]]","descripcion":"Qué son las clases, cómo se definen (declarando su atributos y métodos) y cómo crear o instanciar objetos a partir de ellas.","orden":4,"ra":"RA4","tags":["programación/poo","java/poo","java/poo/clases"]}}
---



<div class="transclusion internal-embed is-loaded"><div class="markdown-embed">



> [!info]
> &copy; Departamento de Informática del IES Celia Viñas
> ![by-nc-sa.png|150](https://upload.wikimedia.org/wikipedia/commons/4/4b/CC_BY-NC-SA.svg)
> 
> El contenido original ha sido escrito por &copy; **[Alfredo Moreno Vozmediano](https://www.instagram.com/amvozmediano/)** y está bajo licencia Creative Commons **[Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/)**, que permite su libre distribución, comunicación pública y adaptación sin fines lucrativos, siempre que se cite la autoría y se indique si se han realizado cambios. No se permite el uso comercial.
> Este material toma como base la obra del compañero Alfredo y, con su permiso, se han ido realizando cambios.

</div></div>



```table-of-contents
```

---
## Datos de la unidad

La siguiente tabla muestra los contenidos básicos de la norma educativa que contempla esta unidad, al igual que el objetivo o RA que se quiere alcanzar y los criterios de evaluación que se seguirán para ello.

### Contenidos básicos

Desarrollo de clases:  
- Concepto de clase.
- Estructura y miembros de una clase. Visibilidad.
- Creación de propiedades.
- Creación de métodos.
- Creación de constructores.
- Utilización de clases y objetos.
- Utilización de clases heredadas.

### RA asociado y criterios de evaluación

**RA 4. Desarrolla programas organizados en clases analizando y aplicando los principios de la programación orientada a objetos.**

Criterios de evaluación para el RA:
a) Se ha reconocido la sintaxis, estructura y componentes típicos de una clase.
b) Se han definido clases.
c) Se han definido propiedades y métodos.
d) Se han creado constructores.
e) Se han desarrollado programas que instancien y utilicen objetos de las clases creadas anteriormente.
f) Se han utilizado mecanismos para controlar la visibilidad de las clases y de sus miembros.
g) Se han definido y utilizado clases heredadas.
h) Se han creado y utilizado métodos estáticos.
i) Se han creado y utilizado conjuntos y librerías de clases.

---

Si has llegado hasta aquí, ¡enhorabuena! Por si aún no lo habíamos dicho, **aprender a programar es difícil** y requiere **constancia** y **compromiso**. Si estás aquí es porque estás demostrando ambas. Y te felicito por ello.

Ya hemos plantado los cimientos: sabemos construir pequeños programas con un par de clases funcionando en modo amo-esclavo (o cliente-servidor) y sabemos escribir el código de los métodos de esas clases para que hagan lo que necesitamos utilizando las viejas herramientas de la programación estructurada (recuerda que la programación orientada a objetos es una evolución de la programación estructurada clásica).

Pero aún estás lejos de hacer un programa real, complejo y sensiblemente más grande de lo que has hecho hasta ahora. Para eso es necesario un diseño de clases más complejo e incorporar algunos otros detalles a nuestros objetos para recoger en ellos parte de la complejidad del mundo real que pretendemos modelar en los programas informáticos.

Aunque esto pueda sonarte feo o desagradable, a estas alturas aún no tienes los conocimientos para crear tu primera aplicación real (compleja, organizada en la arquitectura de software apropiada y testeada). Y tardarás un tiempo en llegar a ello, porque antes del desarrollo hay que hacer un análisis y para ser analista... hace falta mucho rodaje en el desarrollo de software.

Es decir, que el mantra que os repetimos en clase de que "**_Solo hay una forma de aprender a programar: programando_**" (durante horas delante del ordenador) **no es solo para que apruebes este módulo**. Es para que vayas acumulando experiencia como *software developer* desde ya. Así el avance es mucho mayor y te acerca aún más a esa figura de *analista*.

Y es en esta unidad donde vamos a darte "*¡más madera!*"[^1] para que te vayas creando aplicaciones más complejas, que utilicen varias clases interrelacionadas de manera razonable y que **empiecen a exprimir la potencia del paradigma de orientación a objetos**.

Empezaremos el capítulo aprendiendo a crear nuestros propios **paquetes** de clases en Java. Después daremos algunas pautas básicas de **diseño de clases** y hablaremos de los **niveles de acceso** (`public`, `protected`, `private`), de los objetos `this` y `super` y de la clase `Object`.

Nos detendremos después en las diferencias entre **atributos y métodos de clase y de instancia**, cuándo conviene usar uno u otro, y profundizaremos en los **constructores** y los **destructores**.

Luego hablaremos de los **interfaces**, así como de las clases y métodos **abstractos**, y trataremos con bastante profundidad las posibilidades del **polimorfismo** en Java. Y, por supuesto, no nos olvidaremos de la **herencia**, una de las peculiaridades más destacadas de los lenguajes orientados a objeto.

Esta unidad va a contener muchos más conceptos, pero los veremos con ejemplos prácticos para afianzarlos. Como dice Alfredo Moreno Vozmediano: "*Estás a punto de adentrarte en algunos de los vericuetos más arcanos del paradigma de orientación a objetos. Abróchate el cinturón, que partimos.*". 

---
## Índice de contenidos

| File                                                                                                                                            | Descripción                                                                                                                                                                                                                                                                                                         | Criterios                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/1. Paquetes\|1. Paquetes]]                                                                 | ¿Qué es eso de la POO (Programación Orientada a Objetos)? En este apartado se verán las nociones para entenderlo y los mecanismos que usa para mantener un estado (mediante atributos) y realizar acciones (mediante métodos).                                                                                      | <ul><li>RA4.i</li></ul>                                                                                     |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/2. Las clases en OOP - divide y vencerás\|2. Las clases en OOP - divide y vencerás]]       | ¿Qué es eso de la POO (Programación Orientada a Objetos)? En este apartado se verán las nociones para entenderlo y los mecanismos que usa para mantener un estado (mediante atributos) y realizar acciones (mediante métodos).                                                                                      | <ul><li>RA4.a</li><li>RA4.b</li><li>RA4.f</li></ul>                                                         |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/3. ¿De clase o de instancia?\|3. ¿De clase o de instancia?]]                               | Diferencias entre el planteamiento (la clase) y el objeto real que ocupa un espacio en memoria mientras se ejecuta (instancia).                                                                                                                                                                                     | <ul><li>RA4.c</li><li>RA4.h</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/4. ¿Por valor o por referencia?\|4. ¿Por valor o por referencia?]]                         | Hay que tener cuidado a la hora de pasar argumentos a un método. Veamos el porqué.                                                                                                                                                                                                                                  | <ul><li>RA4.c</li><li>RA4.e</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/5. Constructores\|5. Constructores]]                                                       | Para qeu los objetos de nuestro programa existan y funcionen, es decir, para que ocupen un espacio en la RAM y formen parte del proceso de nuestro programa, debe instanciarse, crearse. Y eso se hace mediante constructores.                                                                                      | <ul><li>RA4.d</li><li>RA4.e</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/6. Elementos abstractos y finales\|6. Elementos abstractos y finales]]                     | En ocasiones una clase no puede indicar cómo va a funcionar algo. Debe indicarse a posteriori. Sobre todo en la herencia, cuando la superclase no sabe cómo trabajará cada una de sus subclases (clases hijas). Para eso están los métodos abstractos.                                                              | <ul><li>RA4.b</li><li>RA4.g</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/7. Interfaces\|7. Interfaces]]                                                             | Si queremos obligar a que determinadas clases tengan, como mínimo, un comportamiento común, hemos de indicárselo de alguna forma. Y no vale con hacer copia-pega de una clase a otra y cambiar algunas líneas. Las clases deben firmar un contrato para comprometerse a ello. Ese contrato se conoce como interfaz. | <ul><li>RA4.b</li><li>RA4.g</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/8. Herencia\|8. Herencia]]                                                                 | Si tenemos muchas clase que tienen mucho código en común, estamos REPITIENDO código (cosa totalmente desaconsejable). ¿Podemos ponerlo en un sitio común del que todas esas clases puedan extraerlo? Si, mediante la herencia.                                                                                      | <ul><li>RA4.g</li></ul>                                                                                     |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/9. Polimorfismo, sobreescritura, sobrecarga\|9. Polimorfismo, sobreescritura, sobrecarga]] | Hay métodos con el mismo nombre, que hacen una misma función adaptada a los distintos objetos en los que se ejecuta. O bien el mismo método con distinos parámetros para un mismo objeto, que también hace lo mismo según cada circunstancia. A esto se le conoce como polimorfismo.                                | <ul><li>RA4.c</li><li>RA4.g</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/10. Acceso a la superclase\|10. Acceso a la superclase]]                                   | Si en una herencia la superclase tiene métodos que no hemos de implementar en sus subclases, ¿cómo vemos dichos métodos en esas subclases?                                                                                                                                                                          | <ul><li>RA4.d</li><li>RA4.g</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/11. Declaración específica y genérica\|11. Declaración específica y genérica]]             | Para declarar una variable de tipo objeto, primero indicamos su tipo (la clase de la que parte), luego el nombre o identificador de la variable y le asignamos la ejecución del constructor (new Persona(), por ejemplo). Pero no siempre es así...                                                                 | <ul><li>RA4.e</li><li>RA4.g</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/12. ¿De dónde sale este objeto?\|12. ¿De dónde sale este objeto?]]                         | Con la introducción de las interfaces, se presenta ahora un nuevo problema. En algunas ocasiones, si recibimos un "objeto de tipo interfaz", ¿cómo sabemos qué objeto es exactamente?                                                                                                                               | <ul><li>RA4.e</li><li>RA4.g</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/13. Herencia vs. Interfaces\|13. Herencia vs. Interfaces]]                                 | ¿A quién quieres más: a la interfaz o a la herencia? Pues depende...                                                                                                                                                                                                                                                | <ul><li>RA4.g</li></ul>                                                                                     |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/14. Clases anidadas\|14. Clases anidadas]]                                                 | Dentro de una clase podemos declarar atributos y métodos, pero ¿podemos declarar otras clases? Spoiler: si.                                                                                                                                                                                                         | <ul><li>RA4.b</li></ul>                                                                                     |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/15. Buenas prácticas\|15. Buenas prácticas]]                                               | Errores y malas prácticas habituales al diseñar clases, controlar su visibilidad, usar la herencia, las interfaces y el polimorfismo, comparando código incorrecto con código correcto.                                                                                                                             | <ul><li>RA4.b</li><li>RA4.c</li><li>RA4.d</li><li>RA4.f</li><li>RA4.g</li><li>RA4.h</li><li>RA4.i</li></ul> |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 04/Referencias\|Referencias]]                                                                 | Bibliografía y documentación de referencia de la unidad sobre clases, herencia e interfaces en Java.                                                                                                                                                                                                                | \-                                                                                                          |

{ .block-language-dataview}

## Unidad completa

En el siguiente enlace tienes la unidad completa en una sola página, por si quieres imprimirla o pasarla a PDF:

[[Asignaturas/1DAM_Programación/Unidades/Unidad 04/Unidad 04 - POO. Clases\|Unidad 04 - POO. Clases]]

[^1]: Buzzell, E. (Director). (1940). **_Los Hermanos Marx en el Oeste_** \[Película\]. Metro-Goldwyn Mayer.

---

<p><span>⬅️ <strong>Anterior:</strong> <a class="internal-link" href="Asignaturas/1DAM_Programación/Unidades/Unidad 03/Unidad 03 - POO. Los objetos.md" data-href="Asignaturas/1DAM_Programación/Unidades/Unidad 03/Unidad 03 - POO. Los objetos.md" aria-label="Asignaturas/1DAM_Programación/Unidades/Unidad 03/Unidad 03 - POO. Los objetos.md" data-tooltip-position="top" target="_blank" rel="noopener nofollow">Unidad 03 - POO. Los objetos</a> | 🏠 <strong>Libro:</strong> <a class="internal-link" href="Libros/Programación (1º DAM, 1º DAW).md" data-href="Libros/Programación (1º DAM, 1º DAW).md" aria-label="Libros/Programación (1º DAM, 1º DAW).md" data-tooltip-position="top" target="_blank" rel="noopener nofollow">Programación (1º DAM, 1º DAW)</a> | <strong>Siguiente:</strong> <a class="internal-link" href="Asignaturas/1DAM_Programación/Unidades/Unidad 05/Unidad 05 - Estructuras de almacenamiento.md" data-href="Asignaturas/1DAM_Programación/Unidades/Unidad 05/Unidad 05 - Estructuras de almacenamiento.md" aria-label="Asignaturas/1DAM_Programación/Unidades/Unidad 05/Unidad 05 - Estructuras de almacenamiento.md" data-tooltip-position="top" target="_blank" rel="noopener nofollow">Unidad 05 - Estructuras de almacenamiento</a> ➡️</span></p>
