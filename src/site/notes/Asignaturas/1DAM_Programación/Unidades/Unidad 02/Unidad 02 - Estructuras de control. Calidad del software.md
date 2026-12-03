---
{"dg-publish":true,"dg-permalink":"/apuntes/1-dam-programacion/unidades/unidad-02-estructuras-de-control-calidad-del-software/","permalink":"/apuntes/1-dam-programacion/unidades/unidad-02-estructuras-de-control-calidad-del-software/","tags":["programación/estructuras_de_control","java/estructuras_de_control"],"dg-note-properties":{"modulo":"[[Módulos/Programación]]","libro":"[[Libros/Programación (1º DAM, 1º DAW)]]","descripcion":"Existen 3 estructuras de control heredadas de la programación estructurada: secuencial, iterativa y selectiva (condicional). Con ellas se puede realizar cualquier programa. También veremos distintas formas de probar nuestro código (alguna de ellas automática).","orden":2,"ra":"RA3","tags":["programación/estructuras_de_control","java/estructuras_de_control"],"estado":"revisar"}}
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

Uso de estructuras de control:
- Estructuras de selección.
- Estructuras de repetición.
- Estructuras de salto.
- Control de excepciones.
- Aserciones.
- Prueba, depuración y documentación de la aplicación.

### RA asociado y criterios de evaluación

**RA 3. Escribe y depura código, analizando y utilizando las estructuras de control del lenguaje.**

Criterios de evaluación para el RA:
a) Se ha escrito y probado código que haga uso de estructuras de selección.
b) Se han utilizado estructuras de repetición.
c) Se han reconocido las posibilidades de las sentencias de salto.
d) Se ha escrito código utilizando control de excepciones.
e) Se han creado programas ejecutables utilizando diferentes estructuras de control.
f) Se han probado y depurado los programas.
g) Se ha comentado y documentado el código.
h) Se han creado excepciones.
i) Se han utilizado aserciones para la detección y corrección de errores durante la fase de desarrollo.

---

## Índice de contenidos

| File                                                                                                                                | Descripción                                                                                                                                                                                                          | Criterios                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 02/1. La programación estructurada\|1. La programación estructurada]]             | Con solo 3 estructuras de control se puede implementar cualquier programa (hasta ahora se ha hecho así). Esas 3 estructuras se establecieron con el paradigma de programación estructurada.                          | <ul><li>RA3.e</li></ul>                                                                                     |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 02/2. Estructura secuencial\|2. Estructura secuencial]]                           | La estructura de control secuencial es la más simple: las instrucciones se ejecutan en el orden en que se escriben, y cada una se ejecuta cuando la anterior ha acabado.                                             | <ul><li>RA3.e</li></ul>                                                                                     |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 02/3. Estructura selectiva (condicional)\|3. Estructura selectiva (condicional)]] | La estructura de control selectiva, que en adelante conoceremos como CONDICIONAL, permite decidir si un conjunto de instrucciones se ejecutan o no.                                                                  | <ul><li>RA3.a</li><li>RA3.e</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 02/4. Estructura repetitiva (bucles)\|4. Estructura repetitiva (bucles)]]         | La estructura de control repetitiva, que en adelante conoceremos como BUCLE, permite repetir la ejecución de un conjunto de instrucciones mientras se cumpla una condición.                                          | <ul><li>RA3.b</li><li>RA3.e</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 02/5. Instrucciones de salto\|5. Instrucciones de salto]]                         | Podemos alterar el comportamiento de un bucle mediante las instrucciones de salto.                                                                                                                                   | <ul><li>RA3.c</li></ul>                                                                                     |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 02/6. Reglas de estilo\|6. Reglas de estilo]]                                     | Para facilitar la vida a nuestro yo futuro o a otras personas que puedan ver nuestro código, lo mejor es usar unas reglas a la hora de escribir código para que sea más fácil de entender y mantener.                | <ul><li>RA3.g</li></ul>                                                                                     |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 02/7. Excepciones\|7. Excepciones]]                                               | Veamos cómo controlar errores que harían que nuestro programa se rompiese y finalizase su ejecución.                                                                                                                 | <ul><li>RA3.d</li><li>RA3.h</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 02/8. Pruebas\|8. Pruebas]]                                                       | No es recomendable que quien escribe un código, luego lo pruebe para ver si funciona correctamente. Veamos algunas pautas para ello.                                                                                 | <ul><li>RA3.f</li><li>RA3.i</li></ul>                                                                       |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 02/9. Depuración de programas\|9. Depuración de programas]]                       | El depurador nos permite detener el programa, ejecutarlo instrucción a instrucción y ver el estado del programa y el valor de las variables en cada momento. Es la herramienta clave para encontrar errores lógicos. | <ul><li>RA3.f</li></ul>                                                                                     |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 02/10. Ejemplo integrador\|10. Ejemplo integrador]]                               | Un programa completo que combina todo lo visto en la unidad: estructuras secuenciales, condicionales y bucles, control de excepciones, documentación y pruebas.                                                      | <ul><li>RA3.a</li><li>RA3.b</li><li>RA3.d</li><li>RA3.e</li><li>RA3.f</li><li>RA3.g</li></ul>               |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 02/11. Buenas prácticas\|11. Buenas prácticas]]                                   | Un programa que funciona no siempre está bien escrito. Repasamos los errores y malas prácticas más habituales con las estructuras de control y las excepciones, comparando código incorrecto con código correcto.    | <ul><li>RA3.a</li><li>RA3.b</li><li>RA3.c</li><li>RA3.d</li><li>RA3.e</li><li>RA3.g</li><li>RA3.h</li></ul> |
| [[Asignaturas/1DAM_Programación/Apuntes/Unidad 02/Referencias\|Referencias]]                                                     | No es recomendable que quien escribe un código, luego lo pruebe para ver si funciona correctamente. Veamos algunas pautas para ello.                                                                                 | \-                                                                                                          |

{ .block-language-dataview}

## Unidad completa

En el siguiente enlace tienes la unidad completa en una sola página, por si quieres imprimirla o pasarla a PDF:

[[Asignaturas/1DAM_Programación/Apuntes/Unidad 02-Estructuras de control. Calidad del software\|Unidad 02-Estructuras de control. Calidad del software]]

---

<p><span>⬅️ <strong>Anterior:</strong> <a class="internal-link" href="Asignaturas/1DAM_Programación/Unidades/Unidad 01/Unidad 01 - Introducción a la programación con Java.md" data-href="Asignaturas/1DAM_Programación/Unidades/Unidad 01/Unidad 01 - Introducción a la programación con Java.md" aria-label="Asignaturas/1DAM_Programación/Unidades/Unidad 01/Unidad 01 - Introducción a la programación con Java.md" data-tooltip-position="top" target="_blank" rel="noopener nofollow">Unidad 01 - Introducción a la programación con Java</a> | 🏠 <strong>Libro:</strong> <a class="internal-link" href="Libros/Programación (1º DAM, 1º DAW).md" data-href="Libros/Programación (1º DAM, 1º DAW).md" aria-label="Libros/Programación (1º DAM, 1º DAW).md" data-tooltip-position="top" target="_blank" rel="noopener nofollow">Programación (1º DAM, 1º DAW)</a> | <strong>Siguiente:</strong> <a class="internal-link" href="Asignaturas/1DAM_Programación/Unidades/Unidad 03/Unidad 03 - POO. Los objetos.md" data-href="Asignaturas/1DAM_Programación/Unidades/Unidad 03/Unidad 03 - POO. Los objetos.md" aria-label="Asignaturas/1DAM_Programación/Unidades/Unidad 03/Unidad 03 - POO. Los objetos.md" data-tooltip-position="top" target="_blank" rel="noopener nofollow">Unidad 03 - POO. Los objetos</a> ➡️</span></p>
