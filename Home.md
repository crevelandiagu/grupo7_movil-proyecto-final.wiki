## Proyecto ABC-Jobs


### Integrantes

|           Nombre                    |Correo                         | Rol |
|-------------------------------------|-------------------------------|---------|
|Cristian Estivend Velandia Guacaneme |c.velandiag@uniandes.edu.co    |DevOps|
|Jose Esau Bedoya Vergara             |je.bedoya@uniandes.edu.co      |TL Back-End|
|Carlos Arturo Castro Vasquez         |ca.castrov12@uniandes.edu.co   |TL Mobile|
|Daniel Andres Huertas Mercado        |d.huertasm@uniandes.edu.co     |TL Front-End|

### Flujo de trabajo 

| Nombre                   | Ubicación (url/directorio)                                       | Propósito                                                                                        |
|--------------------------|------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [grupo7_backend-proyecto-final](https://github.com/crevelandiagu/grupo7_backend-proyecto-final) | https://github.com/crevelandiagu/grupo7_backend-proyecto-final| Proyecto backend de ABC-Jobs que gestionara lo correspondiente a la lógica del producto  |
| [grupo7_frontend-proyecto-final](https://github.com/crevelandiagu/grupo7_frontend-proyecto-final) | https://github.com/crevelandiagu/grupo7_frontend-proyecto-final | Proyecto frontend de ABC-Jobs que gestionara toda la parte visible y los usuarios   |
| [grupo7_movil-proyecto-final](https://github.com/crevelandiagu/grupo7_movil-proyecto-final) | https://github.com/crevelandiagu/grupo7_movil-proyecto-final | Proyecto móvil de ABC-Jobs que gestionara toda la parte visible y los usuarios en una aplicación móvil  |

### Ramas

| Nombre rama | Propósito                                                                                                   | 
|-------------|-------------------------------------------------------------------------------------------------------------|
| feature/PROY-XX      | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario.                                      |   
| develop     | En esta rama se integran los cambios desarrollados en cada feature. |
| main     | Esta rama contiene el paquete de funcionalidades entregadas al cliente.                         |  
| release     | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.                       | 
| fix/FIX     | Esta rama contiene las soluciones de errores que se presenten en producción y requieren una pronto solución. |

### Acuerdos

 | Acción               | Quién                                                     | Cuándo                       | Dónde                  |
|----------------------|-----------------------------------------------------------|------------------------------|------------------------|
| crear rama feature/PROY-XX  | Integrantes del equipo                                    | para cada  HU a realizar     | Repositorio principal  |
| merge a develop      |  Pipelines definido para el proposito o integrante del equipo | cuando el cambio es estable  | Repositorio principal   |
| merge a main       | Pipelines definido para el proposito o integrante del equipo  | cuando develop este  estable  | Repositorio principal   |
| Version Tag GitHub   **version core** = **v** **major** "."  **minor** "." **patch**  | Integrantes del equipo  | cuando se termina el sprint se cambia **major** cuando se entregan nuevas funcionalidades  **minor** y  correcciones de errores  **patch**| Repositorio principal   |
     


[[Merge y estrategia de control de versiones|Merge y estrategia de control de versiones]]                                