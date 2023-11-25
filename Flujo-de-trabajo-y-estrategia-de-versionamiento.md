## Flujo de Trabajo

1. Gestión de Repositorio: Utiliza un sistema de control de versiones Git, en GitHub, donde todos los miembros del equipo tienen acceso al repositorio y las credenciales adecuadas.

2. Ramas (Branches):

   - Rama Principal (Main): Esta rama es estable y contiene el código en producción, los cambios en esta rama seran versiones listas para producción.
   - Rama Desarrollo (develop): Esta rama contiene el código en desarrollo, los cambios en esta rama seran historias de usuario finalizadas listas para probar en entornos betas.
   - Ramas de Funcionalidades (Feature Branches): Ramas separadas para cada historia de usuario, cada integrante de equipo trabaja en sus propias ramas y, una vez completadas, solicitan la fusión en la rama principal.

3. Pull Requests : Se utiliza Pull Requests para revisar y aprobar cambios antes de fusionarlos en la rama de desarrollo, fomentando la revisión de código y la colaboración.

4. Pruebas Automatizadas: Integramos pruebas automatizadas en el flujo de trabajo, cada confirmación o Pull Request debe pasar pruebas unitarias antes de ser fusionado.

5. Despliegue Continuo (Continuous Deployment): Automatizamos el despliegue de versiones a entornos de prueba y producción una vez que se haya fusionado en la rama de desarrollo, utilizando GitHub Actions para lograr la automatización.

6. Control de Versiones Semántico: Utilizamos un sistema de control de versiones semántico para etiquetar las versiones, utilizando el formato `MAJOR.MINOR.PATCH` para reflejar cambios significativos, mejoras y correcciones de errores.


## Estrategia de Versionamiento

1. Versionado Semántico: Utilizamos el versionado semántico para asignar números de versión a tu software, esto facilita la comprensión de lo que ha cambiado en cada versión.
2. Etiquetas (Tags): Crea etiquetas en tu repositorio para marcar las versiones. Por ejemplo, usa etiquetas como `v1.0.0` para identificar versiones específicas.
3. Pre-lanzamientos (Pre-releases): Usamos pre-lanzamientos, `beta`, o `rc`, para indicar versiones en desarrollo antes del lanzamiento final.

## Flujos de pipeline de CI/CD


### CI ( PR to develop )

![image](https://github.com/navi-dupli/ABC_JOBS/assets/98790557/9ba23750-1e84-438c-97d8-45aaeff307ec)

### CD Push to develop ( solo se puede realizando un PR)

![image](https://github.com/navi-dupli/ABC_JOBS/assets/98790557/733b024b-dfd1-45e1-90a6-ccdbd558239c)

### CD Push to main ( solo se puede realizando un PR) - Despliegue PROD

![image](https://github.com/navi-dupli/ABC_JOBS/assets/98790557/733b024b-dfd1-45e1-90a6-ccdbd558239c)





