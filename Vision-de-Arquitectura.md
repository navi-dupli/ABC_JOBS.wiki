## Problema de negocio 
ABC es una empresa dedicada a la intermediación entre empresas que requieren talento en tecnología y profesionales que deseen trabajar por proyectos de forma remota, quienes han tenido problemas en el proceso de selección de aspirantes pues el sistema de búsqueda de candidatos actual es lento y poco fiable por los errores en la transcripción, también algunos problemas radican en que las personas dicen tener conocimientos y habilidades en alguna plataforma o tecnología pero las pruebas técnicas realizadas no son lo suficientemente precisas y se contratan personas que no cumplen con las expectativas, sumado a que en la búsqueda se presentan problemas relacionados con habilidades blandas, como facilidad de expresión, comunicación oral y escrita, personas irritables, con pocas habilidades de trabajo en equipo por mencionar algunas, ABC desea rediseñar y construir un nuevo sistema de gestión de intermediación que le permita convertirse en en uno de los 5 proveedores de recursos más importante en Latino América, ofreciendo servicios diferenciadores basados en tecnología de punta en los próximos cinco años.

## Objetivos de los stakeholders
* Director de ABC:
  * ABC Jobs desea llegar a tener 500 empresas a nivel mundial en su base de datos durante los próximos 2 años.
  * ABC Jobs desea llegar a tener más de 30,000 recursos técnicos en su base de datos durante los próximos 2 años.
  * Convertirse en uno de los 5 proveedores de recursos más importante en Latino América en los próximos 5 años.
* Directora de selección y contratación:
  * Permitir agregar o modificar nuevos tipos de evaluaciones, en menos de una hora al finalizar el desarrollo de la nueva plataforma.
  * Permitir adicionar o cambiar nuevos algoritmos de inteligencia artificial en menos de 2 horas para la clasificación de los candidatos al  finalizar el desarrollo de la nueva plataforma.
  * ABC Jobs desea contar con un motor de emparejamiento capaz de encontrar en el menor tiempo posible los mejores candidatos para una 
 solicitud de un cliente al finalizar el desarrollo de la nueva plataforma.
  * Tener un sistema que permita trabajar con empresas que tienen regulaciones laborales diferentes, así como el manejo de múltiples monedas y tasas de cambio al finalizar el desarrollo de la nueva plataforma.


## Riesgos
* Cambios en las regulaciones laborales podrían incurrir en demoras en el desarrollo.
* Definición del proceso de negocio a poco detalle podría llevar a demoras en el proyecto 
* Problemas en integración con sistemas existentes de ABC podrían retrasar los tiempos de entrega de la funcionalidad.
* Fallas en el entrenamiento del modelo analítico podría no calificar correctamente a los candidatos y generar fallas en procesos de contratación.
* Suplantación de identidad para las pruebas por fallas en conectividad o los dispositivos, esta puede afectar la confiabilidad del sistema.
* El proveedor de nube seleccionado no cumpla con las características requeridas retrasando tiempos de entrega de la funcionalidad.

## Restricciones
### Restricciones de negocio

* La primera iteración del proyecto debe ser desarrollada en 16 semanas.
* Se cuenta con presupuesto para mantener un equipo de 4 personas.
* El tiempo disponible de cada persona es de 12h por semana.

### Restricciones de tecnología

* ABC Jobs debe ser desarrollada en Angular, Ionic y Nest.js 
* ABC Jobs debe estar disponible tanto en una plataforma web como en una aplicación móvil.
* ABC Jobs debe estar alojado en la nube de GCP

## Esfuerzo estimado

* El esfuerzo necesario para ejecutar la fase de diseño de arquitectura del nuevo sistema es de 384  horas/ arquitecto. Se estima necesario 4 arquitectos
   * La distribución de estas horas se da teniendo en cuenta que cada arquitecto debe invertir 12 horas semanales durante las 8 semanas de diseño.
* El esfuerzo necesario para construir la primera fase del nuevo sistema es de 384 horas/ desarrollador. Se estima necesario 4 desarrolladores
   * La distribución de estas horas se da teniendo en cuenta que cada desarrollador invierte 12 horas por semana distribuidas de la siguiente manera:
     * 2 horas semanales para ejecución de pruebas
     * 1 hora semanal para refinamiento
     * 15 minutos semanales para reunión de seguimiento
media hora semanal para adecuación de infraestructura
     * 8,25 horas de ejecución de desarrollo



## Modelo de contexto
![Diagramas-Diagrama de contexto](https://github.com/navi-dupli/ABC_JOBS/assets/98624500/91f19ca4-1620-4f12-801a-93b8c1425245)


## Modelo de dominio
![Diagramas-Modelo de dominio](https://github.com/navi-dupli/ABC_JOBS/assets/98790557/d9a8453b-b76a-4421-808a-054a2b2aded3)

## Modelo de componentes del sistema
![image](https://github.com/navi-dupli/ABC_JOBS/assets/98624500/a46436cd-e0b8-4e6f-948a-9e9ad48520a9)

### Modelo de componentes de cada microservicio
![image](https://github.com/navi-dupli/ABC_JOBS/assets/98624500/fee4b615-2a98-4903-a152-4982b8d6267f)


### Modelo de componentes de aplicación web [Fronted]
![image](https://github.com/navi-dupli/ABC_JOBS/assets/98790557/c74836ad-6095-450e-9947-dc07e1918261)


### Mode de componentes de aplicación móvil [Frontend]
![image](https://github.com/navi-dupli/ABC_JOBS/assets/98790557/ad8a9952-64c2-4628-a5a5-92abf73a4e65)

## Flujo de información
![image](https://github.com/navi-dupli/ABC_JOBS/assets/98624500/06749cdb-0a77-47c3-bd51-1e93ac3c8325)

## Modelo de despliegue
![image](https://github.com/navi-dupli/ABC_JOBS/assets/98790557/965a77f2-e8f5-4430-bc81-83985ad92727)
![image](https://github.com/navi-dupli/ABC_JOBS/assets/98624500/c3f9779f-1ce9-433b-8f20-527720fe6859)

### Modelo de despliegue en GCP
![image](https://github.com/navi-dupli/ABC_JOBS/assets/98790557/224a7666-d8ae-487a-89f4-eede1abe0803)


### Modelo de datos
![v6](https://github.com/navi-dupli/ABC_JOBS/assets/98790557/af9606e1-9d0c-497b-a605-569d3791917a)



