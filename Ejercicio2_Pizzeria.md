# Ejercicio 1 Pizzeria 



## Fase 1 · Refinement 
|Nº|Historia| 
|--|--------| 
|HU-1|Como hijo que atiende el telefono, quiero que el cliente pueda ver la carta con fotos y precios, para decidir que pedir.| 
|HU-2|Como dueño de la pizzeria, quiero que se pueda personalizar la pizza (quitar o añadir ingredeintes), para evitar las llamadas y equivocarnos en lo que nos piden.| 
|HU-3|Como hijo que atiende el telefono, quiero que se pague con tarjeta desde la app, para no llevar efectivo.| 
|HU-4|Como dueño de la pizzeria, quiero que me llegue un pedido a la pantalla ordenador por hora, para no perder comandas.| 
|HU-5|Como hijo que atiende el telefono, quiero que se pueda guardar la direccion, para no repetirla en cada pedido.| 
|HU-6|Como repartidor, quiero ver un mapa donde pueda saber donde tengo que entregar, para no perderme por las calles nuevas.| 
|HU-7|Como cliente, quiero que se actulice el estado del pedido, para controlar como va mi pedido.|
|HU-8|Como cliente, quiero que me aparezca un botón, para poder repetir otra vez el pedido anteiror.|
|HU-9|Como dueño de la pizzeria, quiero marcar un producto como agotado, para que el cliente no lo pida.|
|HU-10|Como dueño de la pizzeria, quiero poder activar ofertas el martes 2x1, para que el cliente pueda recibirlas.|
No es historia: el logo esta diseñando la prima de Dani. 

## Fase 2 · Estimation 

**Historia de referencia:** Pantalla con la lista de productos de la tienda, con foto y precio. **M** 

**HU-1** | **M** 
En referencia con la H0 tiene el mismo nivel de complejidad por que hay que desarrolllar la lista de productos, fotos y precio. 

**HU-2** | **L** 
Es más trabajo. Partes de la pantalla de producto, pero además cada ingrediente se puede quitar o añadir, el precio cambia y la personalización tiene que llegar a la cocina 

**HU-3** | **XL** 
En comparación con la H0 esta es mas compleja por que hay que conectar con un servicio de pago externo y gestionar un servicio de pago externo para que puedan introducir datos personales y bancarios para cobrar directamente en la APP. 

**HU-4** | **M** 
En referencia a la H0 que hay personalizar una carta con fotos y precios, el nivel de complejidad sube mas por que hay que personalizar un comando para que llegue el pedido a un ordenador en la cocina con su respectiva hora y nombre.  

**HU-5** | **M** 
El nivel de complejidad es muy sencilla al de la H0 por que aqui es un formulario para que se quede guardada en el perfil y la referencia no guarda nada.

**HU-6** | **M**  
Hay que programar una pantalla que muestre la dirección en un mapa con una librería de mapas.

**HU-7** | **XL** En comparación a la H0 aqui hay que desarollar un programa para que se actualice en las dos partes, una en la pantalla del cliente y otra en la pantalla de la cocina para que funcione a tiempo real. 

**HU-8** | **S** 
 El nivel de complejidad es sencillo al de personalizar la carta por que solo hay reutilizar la lista y el carrito.  

**HU-9** |  **S**  
Añadir un estado "agotado" al producto y mostralo en la lista que exite. 

**HU-10** | **S**
Es una regla de descuento sobre el precio segun el dia. 

**Discrepancia (HU-3)** yo vote **XL** -> mi compañero voto **L** 

**Resolución con Planning Poker** 
1. Explican su razonamiento el voto mas alto es (yo,**XL**) y quien voto mas bajo (mi comapñero, **L**). 
2. El equipo debate brevemente. 
3. Se vuelve a votar en secreto, tiramos todos la carta a la vez y la volteamos todos a la vez para no se deje influir nadie. 
4. Se repite hasta llegar al consenso. 
 
 Debate: Mi compañero pensaba que solo habia que crear un apartado para que paguese desde la APP pero yo explique que habia que realizar un servicio de pago externo para que gestione los datos de la tarjeta y gestionar los pagos rechazados. 
 
En la segunda votación todos votamos **XL** y la historia queda estimada a **XL** 
 
## Fase 3 · Planning 

-**Velocidad:** 3 personas x 10 puntos sprint = **30 puntos** (Las semanas no se usan) 

-Puntos por historia: HU-1 **3**, HU-2 **5**, HU-3 **8**, HU-4 **3**, HU-5 **3**, HU-6 **3**, HU-9 **2**, HU-10 **2**, HU-7 **8**, HU-8 **2**.

-Orden de prioridad: HU-1, HU-2, HU-3, HU-4, HU-5, HU-6, HU-9, HU-10, HU-7, HU-8. 

-Acumulado: 3 → 8 → 16 → 19 → 22 → 25 → 27 → 29. Después, HU-7 (37) y HU-8 (31) superan 30 y no entran.

-Entran en el sprint: HU-1, HU-2, HU-3, HU-4, HU-5, HU-6, HU-9, HU-10 (**29 puntos**). Queda por debajo de la velocidad porque ninguna historia restante cabe en el punto libre.


## Fase 4 · Development 

No hay que hacer nada 

## Fase 5 · Review 

**HU-1**
- Dados productos cargados con foto y precio, cuando el cliente abre la carta, entonces ve cada producto con su foto y su precio.
- Dado un producto sin foto, cuando el cliente abre la carta, entonces ve una imagen por defecto junto al precio. 

**HU-2**
- Dada una pizza con cebolla, cuando el cliente quita la cebolla y añade doble de queso, entonces el resumen muestra los cambios y el precio actualizado.
- Dado una pizza con doble de queso añadido, cuando el cliente quita el doble de queso, entonces el resumen deja de mostrar ese extra y el precio vuelve al original. 

**HU-3**
- Dado que el cliente tiene pizzas en el carrito y ha elegido pagar con tarjeta, cuando introduce unos datos de tarjeta válidos y pulsa "Pagar", entonces el pago se acepta y se muestra el mensaje "Pedido confirmado" con su número de pedido.
- Dado que el cliente tiene pizzas en el carrito y ha elegido pagar con tarjeta, cuando introduce unos datos de tarjeta incorrectos (o una tarjeta caducada) y pulsa "Pagar", entonces se muestra el mensaje "Pago rechazado, revisa los datos de la tarjeta" y el pedido no se registra.

**HU-4** 
- Dado que hay varios pedidos pendientes que llegaron a distintas horas, cuando el cocinero abre la lista de pedidos en la pantalla de cocina, entonces los pedidos aparecen ordenados del más antiguo al más reciente, con su hora de llegada.
- Dado que hay dos pedidos pendientes que llegaron a la misma hora, cuando el cocinero abre la lista de pedidos en la pantalla de cocina, entonces aparece primero el pedido con el número de pedido más bajo.

**HU-5**
- Dado que el cliente tiene una dirección guardada en su cuenta, cuando llega al paso de dirección de entrega al hacer un pedido, entonces aparece su dirección guardada ya rellenada y puede continuar sin escribirla.
- Dado que el cliente no tiene ninguna dirección guardada en su cuenta, cuando pulsa "Continuar" sin rellenar la dirección de entrega, entonces aparece el aviso "Campo obligatorio" y no puede pasar al pago. 

**HU-6** 
- Dado que el repartidor tiene asignado un pedido, cuando pulsa "Ver mapa" en ese pedido, entonces el mapa muestra la dirección de entrega marcada y la ruta desde su ubicación.
- Dado que el repartidor tiene asignados varios pedidos, cuando pulsa "Ver mapa", entonces el mapa muestra todas las direcciones de entrega numeradas por orden de reparto. 

**HU-7** 
- Dado que el cliente tiene un pedido que el repartidor ya ha recogido, cuando abre la pantalla "Seguimiento del pedido", entonces aparece el estado "EN CAMINO".
- Dado que el cliente no tiene ningún pedido en curso, cuando abre la pantalla "Seguimiento del pedido", entonces aparece el mensaje "No tienes pedidos en curso".  

**HU-8** 
- Dado que el cliente ya ha hecho un pedido anteriormente, cuando pulsa el botón "Repetir pedido", entonces la cesta se rellena con las mismas pizzas del pedido anterior y se abre la pantalla de pago.
- Dado que el cliente no ha hecho ningún pedido antes,
  cuando pulsa el botón "Repetir pedido", entonces aparece el aviso "No hay pedidos anteriores".

**HU-9** 
- Dado que el ingrediente "Pimientos" está agotado,
cuando el cliente abre la lista de ingredientes de su pizza, entonces "Pimientos" aparece marcado como "Agotado" y no se puede seleccionar.
- Dado que el ingrediente "Pimientos" está agotado,  cuando el cliente pulsa sobre "Pimientos" en la lista de ingredientes, entonces aparece el aviso "Ingrediente agotado" y no se añade a la pizza. 

**HU-10** 
- Dado que es martes y está activa la oferta 2x1,
  cuando el cliente añade dos pizzas a la cesta,
  entonces la cesta muestra la segunda pizza a 0 € con la etiqueta "Oferta 2x1".
- Dado que es miércoles y la oferta 2x1 no está activa,
  cuando el cliente añade dos pizzas a la cesta,
  entonces la cesta cobra las dos pizzas a su precio normal.

  ## Fase 6 · Retrospectiva  

  **Qué salió bien** 
  -Pantalla de cocina quedó muy bonita.
  -Pruebas  de la pantalla de cocina en directo y salio todo bien. 
  -El equipo de siente orgulloso del resultado.
  **Qué salió mal** 
  -El pago con tarjeta costo el triple de lo que se pensaba.
  -La pasarela de pago tenía una documentación muy confusa y hubo bloqueos de 3 días sin pedir ayuda a nadie.
  -Sin tiempo para hacer pruebas del resto. 
  -Cambio de opinión a mitad de sprint sobre cómo se personalizan las pizzas y hubo que rehacer pantallas. 
  -Estresado y con la sensación de que no se cudiaron las estimaciones del proyecto. 

| Acción | Responsable | Medida de éxito | Problema que resuelve |
|---|---|---|---|
| Estimar en equipo con Planning Poker y dedicar un día a investigar lo desconocido antes de estimarlo | Equipo de desarrollo | Ninguna tarea del próximo sprint tarda más del doble de lo estimado | El pago con tarjeta costó el triple de lo estimado |
| Avisar en la Daily de cualquier bloqueo que dure más de 1 día; el Scrum Master busca ayuda ese mismo día | Scrum Master | Ningún bloqueo dura más de 1 día en el próximo sprint | Bloqueados 3 días sin pedir ayuda por la documentación confusa |
| Añadir "probado" a la Definición de Hecho: una HU no está terminada sin sus pruebas | Equipo de desarrollo | El 100 % de las HU terminadas tienen sus pruebas hechas | Sin tiempo para probar el resto |
| Los cambios que pida Paco se apuntan en el Product Backlog para el siguiente sprint, no a mitad del sprint | Product Owner | 0 pantallas rehechas por cambios a mitad del sprint | Paco cambió de opinión a mitad del sprint |
| Planificar el sprint sin contar con horas extra | Scrum Master | 0 horas extra y el equipo valora el estrés con menos de 3 sobre 5 en la próxima retrospectiva | Equipo estresado y estimaciones descuidadas | 
