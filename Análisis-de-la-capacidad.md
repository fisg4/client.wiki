# Análisis de la capacidad y determinación del plan de precios
El presente documento contiene la justificación y razonamiento aportado por el equipo de FastMusik frente a las siguientes tareas:
* Análisis de la capacidad del Customer Agreement asumiendo que esto no tiene implicaciones en el plan de precios.
* Determinar el coste de cada plan del Customer Agreement de forma justificada en base al análisis de capacidad.

## Análisis de la capacidad
La gestión de la capacidad nos permite evaluar las implicaciones provocadas por el incumplimiento de un nivel de servicio fijado. El efecto más evidente e importante sería el incremento del coste de dicho servicio externo. A pesar de ello, otros factores que pueden verse afectados son las métricas como el número de usuarios recurrentes o el límite de peticiones y la temporalidad (limitaciones en el tiempo de disponibilidad de los recursos contratados). 

Para el desarrollo de FastMusik se emplean diferentes servicios externos que afectan directamente al correcto funcionamiento de la web. En primer lugar, el uso de SendGrid permite enviar correos electrónicos a los usuarios que disponen de un reporte aceptado. Por otro lado, Spotify nos ofrece las canciones que contiene en su base de datos, permitiendo almacenar en nuestro sistema aquellas de interés para los usuarios. El análisis de la capacidad de estos dos servicios externos es esencial para encontrar posibles brechas y conocer los riesgos a los que nos estamos enfrentando. Además, no debemos olvidar las implicaciones que tienen estos servicios en la determinación del OpEx de FastMusik.
Para completar el análisis de la capacidad se propone responder a las siguientes operaciones de análisis de un problema definido y que sean de interés respecto a las implicaciones anteriormente nombradas. 

### SendGrid
Teniendo en cuenta la selección del plan Essentials 50K que consideramos que se ajusta a las necesidades del negocio, resumimos las limitaciones que presenta SendGrid en su [web](https://sendgrid.com/solutions/email-api/). Respecto a los compromisos del proveedor el 99.95% de disponibilidad con una compensación del 10% serían los valores garantizados. Por otro lado, si nos centramos en el soporte, disponen de garantía de tiempo de respuesta ante incidencias en un horario de trabajo (9:00 am - 6:00 pm de lunes a viernes). Finalmente, respecto a los recursos ofertados tenemos que para un plan “Essentials 50K” el coste supone $19.95 por mes, la cuota es de 50.000 emails por mes, el rate supone 10.000 emails por segundo y el coste extra es de $0.00133 por email.

Operaciones de análisis:

* ¿Cuáles son las máximas peticiones disponibles a un mínimo coste y tiempo? Teniendo en cuenta que solo se suscribe un plan de precios, no múltiples.

Para responder a esta pregunta, se ha de tener en cuenta el rate definido anteriormente, extraído del [SLA de sendgrid](https://www.twilio.com/legal/service-level-agreement) (sección definiciones -> conexión de rate satisfactoria).  Puesto que, sea cual sea el plan de precios seleccionado, las máximas peticiones que se pueden realizar en un segundo son siempre 10.000, siendo el más económico que lo soporta de un coste de $19.95 al mes.

* ¿Número máximo de reportes que el equipo FastMusik puede aceptar en un día? Suponiendo que la carga de trabajo va a ser constante.

Teniendo en cuenta que la cuota del plan de precios seleccionado es de 50.000 emails por mes y un mes tiene una duración de 30 días. 
El número máximo de Reports aceptados es de ${50000 \over 30} = 1.666$ emails por día.
* ¿Cuántos usuarios constantes se soporta como máximo al mes si cada uno reporta tres mensajes a la semana y son aceptados?

Un mes tiene cuatro semanas, por lo tanto, cada usuario realizaría num peticiones = 4 × 3 × user, teniendo en cuenta que el límite es de 50.000 al mes.
 
${50000 \over (4×3)} = 4166$ users

* ¿Cuál sería el incremento operacional al mes si es necesario gestionar 50.000 reportes aprobados a la semana?

Teniendo en cuenta que el plan contratado es “Essential 50K”, que nos incluye 50.000 emails al mes, nos faltarían 150.000 emails. Además, el overcost supone $ 0.00133 por email extra. Podemos deducir que el overcost total es de: 150.000 × 0,00133=199,5.

El incremento de coste supondría un gasto de 19,95 + 199,5= $219,45 de forma mensual, es decir, nos interesaría contratar otro plan de precios o múltiples planes si fuera posible.

* ¿Cuánto tiempo es necesario para aceptar 200.000 reportes?

Considerando el rate es de 10.000 emails por segundo, que la cuota mensual es de 50.000 por mes y que no se realizan peticiones de más cada mes para evitar overcost. El tiempo mínimo necesario para validar 200.000 reportes sería de 3 meses (50.000 × 3) y 5 segundos (10.000 × 5 ).

### Spotify

En el caso de Spotify, dispone de una API de coste gratuito, pero con recursos limitados. Por lo tanto, encontrar las restricciones que presenta puede ser útil en definición de las funcionalidades de cada plan de precio de FastMusik. Si analizamos la documentación de Spotify respecto a su API observamos que se [limita el rate](https://developer.spotify.com/documentation/web-api/guides/rate-limits/) si las peticiones se exceden en una ventana de 30 segundos. En un artículo publicado en [medium](https://medium.com/mendix/limiting-your-amount-of-calls-in-mendix-most-of-the-time-rest-835dde55b10e) realizan pruebas de estrés sobre Spotify y concluyen en que el máximo de peticiones por minuto es de 180 antes de recibir un error 429. 

Tomando de referencia estos límites, nos planteamos las siguientes preguntas que pueden afectar al diseño del plan de precios:

* ¿Cuántas usuarios como máximo pueden realizar una búsqueda de canciones durante un minuto?

Para FastMusik se ha optado por el plan gratuito, por lo que en caso de necesidad de asistencia se crearán incidencias en el foro que facilita el servicio y los desarrolladores de Okteto podrán dar una respuesta a las mismas. Se utiliza el verbo “poder” porque la plataforma no posee un acuerdo a nivel de servicio (SLA) o un contrato de soporte comercial, es decir, no ofrecen garantías. Como ellos mismos indican, el soporte se proporciona “tal como está”.

## Resumen del análisis

Tras el análisis realizado a las infraestructuras necesarias para el desarrollo y mantenimiento de FastMusik es posible entender que una de las herramientas, Okteto, no garantiza ningún tipo de compromiso computacional ni extracomputacional. Debido a esto, el equipo encargado de la plataforma deberá decantarse por una de las siguientes opciones:

* No ofrecer ningún tipo de garantías ante fallos, caídas o indisponibilidad del sistema.
* Ofrecer ciertas garantías al usuario, como el tiempo de respuesta ante tickets, sabiendo que esto puede no cumplirse, por lo que se asume un gran riesgo. 

### Cálculo del OpEX
En base al estudio realizado anteriormente y teniendo en cuenta el valor actual de las aplicaciones externas contradas, el coste operacional de FastMusik mensualmente sería:
	* SendGrid Essential 50k: $19.95 al mes.
	* Spotify: Gratuito, tiene implicaciones en las funcionalidades.
	* Github Team: $44 al año por cada usuario. De forma mensual, al menos durante un año sería de ${(8×44) \over 12} = $29.33$.
	* Okteto: Gratuito.
Por lo tanto, el uso de estas herramientas supondría un OpEx =19.95+29.33=$49,29. Sin embargo, es importante mencionar que el precio total puede variar dependiendo del número de usuarios, la duración o cambio del valor del servicio y cualquier otra necesidad específica, por lo que es recomendable verificar los términos y precios actualizados cada cierto tiempo.

### Justificación del precio
Teniendo en cuenta el coste operacional calculado con anterioridad, el equipo de FastMusik llega a la conclusión de que es viable que al menos 10 usuarios dispongan del plan PRO. Por lo que se estima que asignar un precio de $4.99 al mes cubriría con los gastos obligatorios.

Sin embargo, es importante señalar que este precio podría variar en el tiempo en base a estos servicios y a las necesidades de FastMusik.

###  Conclusiones generales
Algunas de las herramientas externas que el equipo está empleando no garantizan compromisos computacionales ni extracomputacionales, aspecto que afecta directamente al diseño del SLA de FastMusik. Debido a que Okteto no garantiza disponibilidad del servicio, asumimos que el máximo de disponibilidad de Fast Musik no puede exceder un 10% menos del menor porcentaje del máximo nivel de servicio garantizado por los proveedores.

Por lo tanto, el equipo de FastMusik empleará todos los esfuerzos necesarios para que la disponibilidad del servicio sea de al menos 85% mensual, en caso de incumplimiento del mismo la compensación que se retornará será entre un 5% y un 20%.

Respecto al soporte garantizado por SLA, solo estará disponible para aquellos usuarios que dispongan de una cuenta de pago en FastMusik. El compromiso que FastMusik realizará es a nivel de tiempo de respuesta de un ticket según la prioridad de este.

| PRIORIDAD | TIEMPO DE RESPUESTA|
|--------|----------|
| ALTA | 1 hora* |
| MEDIA | 3 hora* |
| BAJA | 9 hora* |


*En horario de trabajo de 9:00 a 14:00 y de 17:00 a 21:00.

