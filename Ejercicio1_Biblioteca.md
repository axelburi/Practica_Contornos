# EJERCICIO 1 - BIBLIOTECA MUNICIPAL DE VILLAVERDE 




### Fase 1 · Refinement
| Nº | Historia |
|----|----------|
|**HU1:**|Como bibiliotecario de mostrador, quiero registrar un préstamo pasando el carne de socio y escribir el codigo del libro, para no apuntar nada en papel.| 
|**HU2:**|Como socio, quiero que me envien un correo dos dias antes de vencer mi préstamo, para evitar el pago de la multa.| 
|**HU3:**|Como socio, quiero buscar los libros disponibles, para saber si estan disponibles antes de ir.| 
|**HU4:**| Como socio, quiero reservar un libro si esta prestado, para que me pueda tocar cuando lo devuelvan.| 
|**HU5:**| Como socio, quiero renovar el prestamos una vez, 15 dias mas, para no tener que ir a la biblioteca.|
|**HU6:**|Como bibliotecario, quiero dar de alta los libros con título, ISBN, autor y numero de ejemplares, para mantener actualizado el catálogo.| 
|**HU7:**| Como directora, quiero que cada mes me llegue un listado de los 10 libros mas prestados, para saber que debo comprar.| 
|**HU8:**| Como socio, quiero saber mi historial de lecturas de este año, para recordar lo que he leído.|
|**HU9:**| Como bibliotecario, quiero registrar la devolución y ver si viene con retraso, para aplicar la sanción.|
No son historias: el cartel de "silencio" (lo dice en broma) y la reforma del local (no es una necesidad del software). 
---
 

 ## Fase 2 · Estimation 

 Historia de referencia (ya estimada por el equipo): 

 **H0:** Pantalla de inicio de sesión de socio con carné y contraseña. **3 puntos**

**HU-1 | 5 puntos**
Como el login es una pantalla con dos campos, ademas hay que registrar el codiggo del libro y el prestamos y eso ya es mas complicado que H0.

**HU-2 |8 puntos**
El programar que se envien correos dos dias antes para 3.000 socios que tenemos ya es algo notablemente complejo en relacion a H0. 

**HU-3 | 3 puntos**
Organizar los libros disponibles para que esten disponibles en el catalogo es mas complejo a relacion con rellenar dos campos como en la historia de referencia. 

**HU-4 | 5 puntos** 
 Hay que gestionar las reservas, las renovaciones tiene un proceso mas complicado en relacion al login. 

**HU-5| 3 puntos**
Es un botón con una comprobación (que no esté ya renovado ni reservado) y un cambio de fecha. Esfuerzo parecido al login.

**HU-6| 2 puntos** 
Es un formulario de 4 campos que se guarda, sin comprobar contraseña como el login. 

**HU-7| 5 puntos**
Hay que agrupar y contar los préstamos del mes y ordenarlos mas trabajo que el login.

**HU-8| 2 puntos** 
Solo hay que mostrar una lista de préstamos que ya están guardados, sin guardar ni validar nada, mientras que el login sí comprueba el usuario y la contraseña. Es menos trabajo que el login.

**HU-9| 5 puntos**  
Como el login solo tiene que rellenar dos campos aqui hay que programar un registro de devoluciones, verificar si viene con retraso y si hay aplicar sanción es mas trabajo que la historia de referencia.

**Discrepancia (HU-3):** yo vote 3 -> mi compañero **2** 

Resolución con Plannign Poker: 
1. Explican su razonamiento el votó mas alto (yo con 3 puntos) y mi compañero que votó mas bajo (2 puntos) 
2. El equipo debate brevemente 
3. Se vuelve a votar en secreto y todos revelan la carta a la vez, para que nadie se deje influir por quien habla primero. 
4. Se repite hasta llegar al consenso. 

Debate:Mi compañero pensaba que buscar es menos que login por que no hay que comprobar la contraseña, pero yo explique que hay que buscar por título o por autor y mostrar si el libro esta disponible. En la segunda votación todos votamos 3 y la historia quedó estimada en 3 puntos.  


## Fase 3 · Planning 

**Velocidad del equipo:** 4 personas x 3 puntos x 2 semanas = **24 puntos**

**Ordenar historias por prioridad:** HU-1,HU-9,HU-6,HU-3,HU-2,HU-4,HU-5,HU-7,HU-8

**Acumulado:** 5 -> 10 -> 12 -> 15 -> 23 Despúes HU-4(28) HU-5(26) HU-7(28) HU-8(25) superan 24 puntos asi que no entran. 

**Entran en el sprint:** HU-1, HU-9, HU-6, HU-3, HU-2 (**23 puntos**). Queda por debajo de la velocidad porque ninguna historia restante cabe en el punto libre. 

## Fase 4 · Development 

"Sin entrega" 

## Fase 5 · Review 

**HU-1**

-Dado un socio sin sanciones y un libro disponible, cuando el bibliotecario registra el préstamo con el carné y el código, entonces el préstamo queda guardado con su fecha límite y el libro pasa a no disponible.

-Dado un libro que ya está prestado, cuando el bibliotecario intenta registrar otro préstamo, entonces el sistema muestra "libro no disponible" y no crea el préstamo.

**HU-2** 

-Dado un préstamo que vence dentro de 2 días, cuando llega el momento del aviso, entonces el socio recibe un correo con el título del libro y la fecha límite.

-Dado un préstamo que ya se ha devuelto, cuando llega la fecha del aviso, entonces no se envía ningún correo.

**HU-3** 

-Dado un catálogo que contiene "Don Quijote", cuando el socio busca "quijote", entonces el libro aparece en los resultados indicando si está disponible.

-Dado un texto de búsqueda sin coincidencias, cuando el socio busca, entonces el sistema muestra "sin resultados".

**HU-4** 

-Dado un libro prestado, cuando el socio lo reserva, entonces la reserva queda guardada y el socio entra en la cola en la última posición.

-Dada una persona que no está dada de alta como socio, cuando intenta reservar un libro, entonces el sistema muestra un error y no crea la reserva. 

**HU-5** 

-Dado un préstamo sin renovar y sin reservas, cuando el socio lo renueva, entonces la fecha de devolución se amplía 15 días.

-Dado un préstamo ya renovado o con una reserva de otro socio, cuando el socio intenta renovarlo, entonces el sistema lo rechaza, explica el motivo y la fecha no cambia.

**HU-6**

-Dados título, autor, ISBN y número de ejemplares válidos, cuando el bibliotecario da de alta el libro, entonces el libro aparece en el catálogo con sus ejemplares.

-Dado un campo obligatorio vacío o un ISBN que ya existe, cuando el bibliotecario intenta darlo de alta, entonces el sistema muestra un error y no guarda el libro.

**HU-7**

-Dados los préstamos de un mes, cuando la directora pide el informe, entonces ve los 10 libros más prestados ordenados de mayor a menor.

-Dado un mes con menos de 10 libros prestados, cuando la directora pide el informe, entonces ve solo los existentes, sin error.

**HU-8** 

-Dado un socio con 5 libros devueltos este año, cuando abre su historial, entonces ve esos 5 libros con sus fechas.

-Dado un socio sin préstamos, cuando abre su historial, entonces ve un mensaje de que aún no ha leído ningún libro.

**HU-9** 

-Dado un préstamo con fecha límite pasada hace 3 días, cuando el bibliotecario registra la devolución, entonces el sistema muestra 3 días de retraso y 3 días de sanción.

-Dado un código de libro sin préstamo activo, cuando el bibliotecario intenta registrar la devolución, entonces el sistema muestra un error y no registra nada.

## Fase 6 · Retrospective 

**Qué salio bien** 
- Respondían rápido y eran muy amables. 
- La demo salió bien y el cliente se fue contento.

**Qué salio mal**
- Las reuniones de seguimiento duraban más de una hora. 
- Casi nadie sabía en qué había trabajado el resto. 
- Una compañera acabó haciendo casi todas las tareas del correo electrónico porque era la única que sabía configurarlo y llegó muy agobiada al último día. 
- Dos personas descubrieron al final que habían programado casi lo mismo.
- Falta de conocimiento probar el código antes de entregarlo.  

**Accion concretas**

| Acción | Responsable | Medida de éxito | Problema que resuelve |
|--------|-------------|-----------------|-----------------------|
| Daily de 15 minutos con 3 preguntas (ayer, hoy, bloqueos) | Scrum Master | Ninguna reunión supera los 20 min | Reuniones largas |
| Tablero visible con el estado de cada tarea | Todo el equipo | Cualquiera ve el estado sin preguntar | Falta de visibilidad |
| Trabajo en pareja en la tarea del correo electrónico | Quien la conoce y quien la aprende | Al final, al menos 2 personas saben configurarlo | Dependencia de una persona |
| Asignar todas las tareas en el planning | Equipo | Cero tareas duplicadas | Trabajo duplicado |
| Taller de 1 hora sobre pruebas | Equipo | Cada historia tiene al menos una prueba antes de la review | Falta de pruebas |


