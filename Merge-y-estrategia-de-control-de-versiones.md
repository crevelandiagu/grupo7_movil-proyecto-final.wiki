# Merge de feature/PROY**, fix/FIX** a develop

A travez del github actions se implementara los test, subir la imagen de docker y desplegara el kubernete al ingress previamente creado todas.
La tarea de los test desencadenara subir la imagen y desplegar el kubernete.

Solo se podra subir a develop si viene de una rama con nombre  feature/PROY**, fix/FIX**

<img width="654" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/fcaba6f3-1802-427b-acad-8e7d84d1ceae">

Este es el paso para correr los test y que evalua si pasan o no para los siguientes pasos 

<img width="688" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/027d032c-8c95-46a4-b8f2-cd8b09bf6f99">

si pasan los test se empezaran la sigiente tarea: crear la imagen y subirla para que en el siguiente paso se pueda ejecutar eel kubernete

<img width="556" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/8d333543-02ef-40d7-800c-b07e4031f316">

se observa que el needs para que solo corra esa tarea si el anterior step se ejecuta 

<img width="807" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/a61cbe88-38e3-4b78-96d7-df3b52d7d78a">


Por ultimo se ejecuta en paralelo subir el kubernete y el merge a dev 

deploy kubernete 

<img width="656" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/53dfa7a7-66b7-4c08-be46-4ac6de8c4f9f">
 
<img width="788" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/471b06c2-02d1-42c8-8d38-cf89beb5e633">


merge a dev 

<img width="513" alt="image" src="https://github.com/crevelandiagu/grupo7_movil-proyecto-final/assets/98715201/9bd517a1-1cd0-4411-a048-12b4109ade5d">

# Merge develop a main

# tags

# releases 

# 