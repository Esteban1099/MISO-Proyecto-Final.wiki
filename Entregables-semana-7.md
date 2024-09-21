## Experimento de arquitectura - Seguridad

[Experimento Seguridad](https://github.com/user-attachments/files/16988212/Experimento.seguridad.pptx)

### Video ejecución y resultados

https://github.com/user-attachments/assets/be48a166-f637-40cd-8b14-299a9eb39890

### Análisis y conclusiones

[Resultados Experimento Seguridad](https://github.com/user-attachments/files/17003105/Resultados.Experimento.Seguridad.bueno.pptx)


## Experimento de arquitectura - Disponibilidad

[Experimento Disponibilidad](https://github.com/user-attachments/files/17002540/Experimento.Disponibilidad.pptx)

### Video ejecución y resultados

[Enlace](https://youtu.be/ybs9p3vTDnk)

### Análisis y conclusiones

[Resultados Experimento Disponibilidad](https://github.com/user-attachments/files/17002588/Resultados.Experimento.Disponibilidad.pptx)

### Suposiciones

De acuerdo con la reunión del tester externo que nos ayudó a probar los prototipos, cabe realizar la siguiente aclaración en el proyecto
* En el MVP no se incluyó el perfil administrador, por ende, no se encuentra una historia funcional para crear asesores; así que queremos partir de la suposición de que ya se tiene una base de datos de asesores que trabajan en ABCall y fueron asignados a un cliente (empresa).
* También se requiere aclarar que en nuestro diagrama de información se considera que un asesor solo puede pertenecer a una empresa; esta decisión de negocio fue tomada por temas de seguridad para que entre asesores no se mezcle la información confidencial de cada cliente.

### Videos de Test con una persona externa
[Video pruebas móvil](https://drive.google.com/file/d/1WR1R0EPfj_g-rwpRWXhpm7sJp-BhY2nz/view?usp=sharing)

[Video pruebas web](https://drive.google.com/file/d/1gyJzWopK5aluWur0QYf14WL-EHMGZT6s/view?usp=sharing)

De acuerdo a las pruebas realizadas y recomendaciones se crearon los siguientes issues:
* [Bug móvil](https://github.com/Esteban1099/MISO-Proyecto-Final/issues/64)
* [Bug web](https://github.com/Esteban1099/MISO-Proyecto-Final/issues/61)
* [Mejoras Web rol asesor](https://github.com/Esteban1099/MISO-Proyecto-Final/issues/62)
* [Mejoras web rol empresa](https://github.com/Esteban1099/MISO-Proyecto-Final/issues/63)

Así mismo dentro de cada issue se encontrará un comentario con la evidencia del ajuste realizado

[Inventario pruebas exploratorias móvil.xlsx](https://github.com/user-attachments/files/17051390/Inventario.pruebas.exploratorias.movil.xlsx)

[Inventario pruebas exploratorias web.xlsx](https://github.com/user-attachments/files/17051941/Inventario.pruebas.exploratorias.web.xlsx)


### Diagrama de información

Concluimos que se puede dar el caso donde un consumidor pertenezca a varios clientes, por lo tanto ajustamos el diagrama de información
![PF1 - Modelo de dominio (1)](https://github.com/user-attachments/assets/e64a465f-ad4f-4c6e-b6ca-80a7a7254cc9)
[Diseno.Arquitectura.pptx](https://github.com/user-attachments/files/17037814/Diseno.Arquitectura.1.pptx)

### Historias de usuario funcionales y de arquitectura

Se agregó una historia de usuario adicional que consideramos parte del MVP

[Historias de usuario funcionales Proyecto de Grado.pdf](https://github.com/user-attachments/files/17082406/Historias.de.usuario.funcionales.Proyecto.de.Grado.pdf)

Y en Jira se puede observar el detalle de las historias de usuario en la descripción de cada una; adicionalmente se realizó la calificación del detalle en los comentarios de cada tarea y se observará la división de tareas para el sprint 1, 2 y 3 del proyecto de grado 2 

[Product Backlog](https://miso-proyecto-final.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog)

### Prototipo Web

El prototipo a continuación viene con diseño y estilos de página

[Prototipo Web](https://www.figma.com/proto/5Y6VlPp5EgGE5p1qQo1vm6/ABCall-Web?page-id=1%3A2&node-id=138-3936&node-type=frame&viewport=-1234%2C161%2C0.29&t=8raDzFwn0ua7TQIP-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=138%3A3936)


### Prototipo Móvil

El prototipo a continuación viene con diseño y estilos de mobile

[Prototipo Movil](https://www.figma.com/proto/1mgpFcGOqgAVXL3VvApkwX/Proyecto-de-grado-Mobile?node-id=2125-1012&node-type=canvas&t=6XKo2eRg24q0d7IA-0&scaling=min-zoom&content-scaling=fixed&page-id=2109%3A21)

### Evidencia Planeación sprint 1, 2 y 3

[Video planeación sprints](https://drive.google.com/file/d/1g8BUgj9M5K3MNCjEPJWpYHz8Vyw2B2Ub/view?usp=sharing)
