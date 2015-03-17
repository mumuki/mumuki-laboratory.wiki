¿Cómo crear una guía?
====================

# Introducción

Una guía es un conjunto de ejercicios de Mumuki. Dado que todo ejercicio pertenece a una guía, si querés crear tus propios ejercicios vas a tener que:
 * Encontrar alguna guía ya existente y contribuir a ella
 * O bien, crear una guía propia 

En cualquier caso, se trabaja de forma similar: con un repositorio git por cada guía. 

# Creando una guía

Un repositorio de guía es un repositorio git común y corriente, pero que cumple una determinada estructura de directorios, como veremos a continuación. 

## 
Para empezar, entonces que decidir si vas a crear un repositorio nuevo o trabajar en uno existente.

En el primer caso, empezá por inicializar tu repositorio en un directorio vacio:

```
mkdir mi-guia
cd mi-guia
git init .
```

En el segundo caso, simplemente cloná un repositorio existente: 

```
git clone <url> mi-guia
cd mi-guia
```


 * Tenés que hacer un directorio que tenga un numerito, un guin bajo y el nombre del ejercicio, en camelCase. Por ejemplo, si en la guia tuvieras el ejercicio 1.12 sonCoprimos , hacé un directorio 112_sonCoprimos
  * Adentro van tres archivos: test.hs, meta.yml, description.md
      * el primero es un test en el framework en cuestion (en Haskell, hspec). En realidad es un test simplificado, que luego Mumuki concatenará y compilará con la solución a tu problema cuando corresponda. 
     * el segundo es un archivo de propiedades que dice en que idioma está (locale: es) y los tags del ejercicio (una lista de etiquetas como los hashtags de twitter, pero sin el #)
    * el tercero, description.md es la descripción, que es básicamente tomar el enunciado y formatearlo en Markdown  


El formato es el siguiente: 
  * Necesitás crear un directorio por cada ejercicio; el nombre tiene que ser de la forma numeroDeEjercicio_nombreDeEjercicio 
  * Dentro del directorio tiene que haber como mínimo tres archivos:
     * meta.yaml: contiene las palabras claves del ejercicio (se usan para buscarlo después)
     * test.hs o test.pl: contiene el test propiamente dicho
     * description.md: contiene el enunciado el problema, en formato Markdown (el mismo que usa Github)
   * Opcional: podés poner un archivo hints.md con tips sobre como resolver el ejercicio (es similar al description.md, pero por defecto el contenido aparece oculto hasta que el usuario lo seleccione)
