# Merge de feature/PROY**, fix/FIX** a develop

A través del Github Actions se implementarán los test, subirá la imagen de Docker y desplegará el Kubernetes al ingress previamente creado.
La tarea de los test desencadenará el proceso para subir la imagen y desplegar el Kubernetes.

Solo se podrá subir a develop si viene de una rama con nombre  feature/PROY**, fix/FIX**

<img width="654" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/fcaba6f3-1802-427b-acad-8e7d84d1ceae">

Este es el paso para correr los test y que evalúa si pasan o no para los siguientes pasos 

<img width="688" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/027d032c-8c95-46a4-b8f2-cd8b09bf6f99">

Si pasan los test se empezará la siguiente tarea: crear la imagen y subirla para que en el siguiente paso se pueda ejecutar el Kubernetes

<img width="556" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/8d333543-02ef-40d7-800c-b07e4031f316">

Se observa que el "needs" para que solo corra esa tarea si el anterior step se ejecuta 

<img width="807" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/a61cbe88-38e3-4b78-96d7-df3b52d7d78a">


Por último, se ejecuta en paralelo subir el Kubernetes y el merge a develop 

Deploy Kubernetes

<img width="656" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/53dfa7a7-66b7-4c08-be46-4ac6de8c4f9f">
 
<img width="788" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/471b06c2-02d1-42c8-8d38-cf89beb5e633">


Merge a develop 

<img width="513" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/9bd517a1-1cd0-4411-a048-12b4109ade5d">

# Merge develop a main

En este Github Actions se corren los test de todos los microservicios y si pasan se hará el merge de develop a main automáticamente
NOTA: Solo pasará como en el caso anterior si los test son mayor a 70%

# Tags de feature/PROY** o fix/FIX** a develop

Se creará un tag cada que se despliegue una rama feature/PROY** o fix/FIX** 

<img width="622" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/56c49421-1942-4621-a03a-75db1e54019a">


# Releases develop a main

solo se creará un ralease y un tag cuando se haga el Github Actions de dev a main 

<img width="619" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/e61974c6-690b-47a0-9623-9d39b50cc25c">

# Número de release y tags 

Con base en los acuerdos del equipo, se tiene la buena práctica de crear las versiones con:

```
core = v major "." minor "." patch
```

- Cada vez que se lance una rama fix/FIX** a develop este aumentará el número patch 

- Cada vez que se lance una rama feature/PROY** a develop este aumentará el número minor 

- Cada vez que se lance una rama develop a main este aumentará el número major

Esto se modificará en cada uno de los archivos que se comentará a continuación:

- Para back = setup.py -> version='0.0.0',

- Para front = package.json -> "version": "0.0.0",

- Para móvil = pubspec.yaml ->  "version": "0.0.0"

