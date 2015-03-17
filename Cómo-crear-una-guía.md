¿Cómo crear una guía?
====================

# Introducción

Una guía es un conjunto de ejercicios de Mumuki. Dado que todo ejercicio pertenece a una guía, si querés crear tus propios ejercicios vas a tener que:
 * Encontrar alguna guía ya existente y contribuir a ella
 * O bien, crear una guía propia 

En cualquier caso, se trabaja de forma similar: con un repositorio git por cada guía.

Un repositorio de guía es un repositorio git común y corriente, pero que cumple una determinada estructura de directorios, como veremos a continuación. 

# Paso a paso

## Creación del repositorio

Para empezar, tenemos que decidir si vamos a crear un repositorio nuevo o trabajar en uno existente. En el primer caso, tenemos que por inicializar un repositorio en un directorio vacío:

```
~$ mkdir mi-guia
mi-guia$ cd mi-guia
mi-guia$ git init .
```

En el segundo caso, simplemente clonaremos un repositorio existente: 

```
~$ git clone <url> mi-guia
mi-guia$ cd mi-guia
```

## Creando ejercicios

Ahora tenemos que crear al menos un ejercicio. Primero, tenemos que crear un directorio para nuestro ejercicio, dentro del repositorio. El nombre del directorio tiene que tener el formato `numeroDelEjercicio_nombreDelEjercicio`, donde `nombreDelEjercicio` tiene que ser camelCase, y número del ejercicio, un número que vamos a asignarle al mismo. 

**Nota**: No es necesario que los números de ejercicios sean correlativos o que empiecen en algún valor particular, pero sí que sean únicos y crecientes*

Por ejemplo, si queremos crear el ejercicio `sonCoprimos`:

```
mi-guia$ mkdir 001_sonCoprimos
mi-guia$ cd sonCoprimos
```

Allí dentro crearemos tres archivos: test.hs, meta.yml, description.md.
 * `test.hs`: el primero es un test en el lenguaje en cuestion (.hs si es Haskell, .pl en Prolog, etc). 
 * `meta.yml`: el segundo es un archivo de propiedades que dice en que idioma está (locale: es) y los tags del ejercicio (una lista de etiquetas como los hashtags de twitter, pero sin el #). Los tags son muy importantes, porque sirven para buscar el ejercicio después. 
 * `description.md`: el tercero es la descripción, que es básicamente tomar el enunciado y formatearlo en Markdown (el mismo que usa Github)


**Opcional**:  Se puede poner un archivo hints.md con tips sobre como resolver el ejercicio (es similar al description.md, pero por defecto el contenido aparece oculto hasta que el usuario lo seleccione). Este archivo es importante para ayudar al usuario a resolver el problema cuando no sabe cómo encararlo, y debería tener enlaces a apuntes o explicaciones.
