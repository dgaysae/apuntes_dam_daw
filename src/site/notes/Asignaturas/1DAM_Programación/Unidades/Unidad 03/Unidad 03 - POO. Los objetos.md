---
{"dg-publish":true,"dg-permalink":"/apuntes/1-dam-programacion/unidades/unidad-03-poo-los-objetos/","permalink":"/apuntes/1-dam-programacion/unidades/unidad-03-poo-los-objetos/","tags":["programación/poo","java/poo"],"dg-note-properties":{"modulo":"[[Módulos/Programación]]","libro":"[[Libros/Programación (1º DAM, 1º DAW)]]","descripcion":"Qué son las clases, cómo se definen (declarando su atributos y métodos) y cómo crear o instanciar objetos a partir de ellas.","orden":3,"ra":"RA2","tags":["programación/poo","java/poo"]}}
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

Utilización de objetos:  
- Características de los objetos.  
- Instanciación de objetos.  
- Utilización de métodos. Parámetros.  
- Utilización de propiedades.  
- Utilización de métodos estáticos.  
- Constructores.  
- Destrucción de objetos y liberación de memoria.

### RA asociado y criterios de evaluación

**RA 2. Escribe y prueba programas sencillos, reconociendo y aplicando los fundamentos de la programación orientada a objetos.**

Criterios de evaluación para el RA:
a) Se han identificado los fundamentos de la programación orientada a objetos.
b) Se han escrito programas simples.
c) Se han instanciado objetos a partir de clases predefinidas
d) Se han utilizado métodos y propiedades de los objetos
e) Se han escrito llamadas a métodos estáticos 
f) Se han utilizado parámetros en la llamada a métodos 
g) Se han incorporado y utilizado librerías de objetos 
h) Se han utilizado constructores 
i) Se ha utilizado el entorno integrado de desarrollo en la creación y compilación de programas simples 

---

Las variables que hemos usado hasta ahora nos permitían guardar datos primitivos. Así, en cada variable se puede almacenar un número, un texto, un carácter, un valor lógico, etc.

Es decir, **una variable, un valor**.

Si tenemos que hacer un programa que gestione las cuentas de una empresa tendríamos que contemplar muchas variables:

- Las de los empleados: _nombre del empleado, fecha de nacimiento, documento de identificación, número de la seguridad social, nómina, retenciones, incentivos, número de cuenta_, etc. 
- Las de los clientes: _nombre del cliente, CIF/NIF, dirección, cuenta de facturación, flags de promociones y conciciones especiales_...
- Las de proveedores: bla, bla, bla...

Y así sucesivamente. Si empiezas a contar el número de variables que debes crear para tu programa, acabarás tirándote de los pelos.

Pero la POO vino al rescate hace ya unos años.

¿Y si en un bloque de código -al que llamamos `Empleado`- ponemos las variables y funcionalidades propias y adecuadas para su gestión? ¿Y si hacemos otro similar para los proveedores y para los clientes y así sucesivamente...?

Esto se conoce como encapsulamiento y es una de las características más básicas en la POO.

En esta unidad vamos a empezar a ver cómo funciona.

Estás a punto de empezar en el mundo de la POO ¡Vamos a ello!

---
## Índice de contenidos

| File                                                                                                                                                                            | Descripción                                                                                                                                                                                                                    | Criterios                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 03/1. Entendiendo la programación orientada a objetos\|1. Entendiendo la programación orientada a objetos]]                   | ¿Qué es eso de la POO (Programación Orientada a Objetos)? En este apartado se verán las nociones para entenderlo y los mecanismos que usa para mantener un estado (mediante atributos) y realizar acciones (mediante métodos). | <ul><li>RA2.a</li></ul>                                                                                     |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 03/2. Definiciones formales\|2. Definiciones formales]]                                                                       | ¿Qué es eso de la POO (Programación Orientada a Objetos)? En este apartado se verán las nociones para entenderlo y los mecanismos que usa para mantener un estado (mediante atributos) y realizar acciones (mediante métodos). | <ul><li>RA2.a</li></ul>                                                                                     |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 03/3. Ejemplos de la API - Math y String\|3. Ejemplos de la API - Math y String]]                                             | Lo que se ha explicado con teoría en el apartado anterior, se puede comprende mejor con ejemplos prácticos.                                                                                                                    | <ul><li>RA2.b</li><li>RA2.c</li><li>RA2.d</li><li>RA2.e</li></ul>                                           |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 03/4. Declaración de clases e instanciación de objetos en Java\|4. Declaración de clases e instanciación de objetos en Java]] | Veremos cómo declaramos una clase, con sus atributos y métodos, y luego instanciamos un objeto de dicha clase.                                                                                                                 | <ul><li>RA2.b</li><li>RA2.c</li><li>RA2.d</li><li>RA2.h</li></ul>                                           |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 03/5. Más sobre métodos\|5. Más sobre métodos]]                                                                               | Explicación más detallada de cómo declarar y usar métodos.                                                                                                                                                                     | <ul><li>RA2.e</li><li>RA2.f</li><li>RA2.h</li></ul>                                                         |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 03/6. Paquetes\|6. Paquetes]]                                                                                                 | Nuestros programas pueden llegar a contener muchas clases. Para organizarlas podemos usar los paquetes.                                                                                                                        | <ul><li>RA2.g</li></ul>                                                                                     |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 03/7. Proyectos con varias clases en NetBeans\|7. Proyectos con varias clases en NetBeans]]                                   | Cómo crear, compilar y ejecutar en NetBeans un proyecto con varias clases y paquetes, y cómo interpretar y corregir los errores de compilación que marca el IDE.                                                               | <ul><li>RA2.b</li><li>RA2.i</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 03/8. Atributos que son objetos\|8. Atributos que son objetos]]                                                               | Un atributo puede ser de cualquier tipo, también de una clase escrita por nosotros. Primera visión de la composición, que se estudiará a fondo más adelante.                                                                   | <ul><li>RA2.a</li><li>RA2.d</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 03/9. Buenas prácticas\|9. Buenas prácticas]]                                                                                 | Errores y malas prácticas habituales al usar clases de la API, crear nuestras propias clases, sus métodos y constructores, comparando código incorrecto con código correcto.                                                   | <ul><li>RA2.b</li><li>RA2.c</li><li>RA2.d</li><li>RA2.e</li><li>RA2.f</li><li>RA2.g</li><li>RA2.h</li></ul> |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 03/Referencias\|Referencias]]                                                                                                 | Para permitir que un usuario pueda comunicarse con nuestro programa podemos usar la entrada por teclado, con la que el usuario nos envía datos, y la salida por pantalla con la que el programa le dice los resultados.        | \-                                                                                                          |

{ .block-language-dataview}

## Unidad completa

En el siguiente enlace tienes la unidad completa en una sola página, por si quieres imprimirla o pasarla a PDF:

[[Asignaturas/1DAM_Programación/Apuntes/Unidad 03-POO. Los objetos\|Unidad 03-POO. Los objetos]]

---

<p><span>⬅️ <strong>Anterior:</strong> <a class="internal-link" href="Asignaturas/1DAM_Programación/Unidades/Unidad 02/Unidad 02 - Estructuras de control. Calidad del software.md" data-href="Asignaturas/1DAM_Programación/Unidades/Unidad 02/Unidad 02 - Estructuras de control. Calidad del software.md" aria-label="Asignaturas/1DAM_Programación/Unidades/Unidad 02/Unidad 02 - Estructuras de control. Calidad del software.md" data-tooltip-position="top" target="_blank" rel="noopener nofollow">Unidad 02 - Estructuras de control. Calidad del software</a> | 🏠 <strong>Libro:</strong> <a class="internal-link" href="Libros/Programación (1º DAM, 1º DAW).md" data-href="Libros/Programación (1º DAM, 1º DAW).md" aria-label="Libros/Programación (1º DAM, 1º DAW).md" data-tooltip-position="top" target="_blank" rel="noopener nofollow">Programación (1º DAM, 1º DAW)</a> | <strong>Siguiente:</strong> <a class="internal-link" href="Asignaturas/1DAM_Programación/Unidades/Unidad 04/Unidad 04 - POO. Clases.md" data-href="Asignaturas/1DAM_Programación/Unidades/Unidad 04/Unidad 04 - POO. Clases.md" aria-label="Asignaturas/1DAM_Programación/Unidades/Unidad 04/Unidad 04 - POO. Clases.md" data-tooltip-position="top" target="_blank" rel="noopener nofollow">Unidad 04 - POO. Clases</a> ➡️</span></p>
