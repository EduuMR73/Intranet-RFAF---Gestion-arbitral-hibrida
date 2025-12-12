# Intranet RFAF - Gestión arbitral

Aplicación híbrida (Ionic + Angular + Capacitor) conectada a un backend REST desarrollado con Spring Boot y PostgreSQL.  
El objetivo es ofrecer una intranet para árbitros de la RFAF, permitiendo gestionar designaciones, partidos, comunicaciones internas y datos personales de forma centralizada.

## 1. Descripción del proyecto (RA2.a)

Este proyecto consiste en una intranet para árbitros de fútbol de la RFAF accesible desde web y app móvil.  
La app híbrida se comunica con una API REST en Spring Boot que expone los datos almacenados en una base de datos PostgreSQL.

## 2. Estudio de viabilidad técnica (RA2.b)

- **Frontend**: Ionic + Angular + Capacitor para generar app web, Android y, si se requiere, iOS a partir del mismo código.  
- **Backend**: Spring Boot, con capas de controladores REST, servicios y repositorios JPA.  
- **Base de datos**: PostgreSQL, adecuada para gestionar información relacional (árbitros, partidos, designaciones, actas).  
- **Comunicación**: API REST JSON consumida desde Ionic mediante HttpClient / Capacitor HTTP.

## 3. Objetivos del proyecto (RA2.d)

- Crear una intranet donde los árbitros puedan consultar sus designaciones y datos personales.  
- Permitir a los responsables asignar partidos y gestionar el calendario arbitral.  
- Facilitar la comunicación de incidencias y notificaciones entre comité y árbitros.  
- Desplegar el backend y la base de datos en un entorno accesible (por ejemplo, Render + PostgreSQL en la nube).

## 4. Fases y plazos del proyecto (RA2.c)

1. **Análisis y definición de requisitos** (diciembre–enero): recopilar necesidades de la RFAF y definir casos de uso.  
2. **Diseño** (enero): modelado de la base de datos en PostgreSQL y diseño de la arquitectura Spring Boot + Ionic.  
3. **Implementación backend** (febrero): desarrollo de API REST con Spring Boot y pruebas unitarias básicas.  
4. **Implementación frontend híbrido** (marzo): desarrollo de la app Ionic/Angular y consumo de la API.  
5. **Pruebas e integración** (abril): pruebas funcionales, ajustes de rendimiento y corrección de errores.  
6. **Despliegue y documentación final** (mayo): despliegue en producción y elaboración de memoria y guías de uso.

## 5. Actividades principales (RA2.e)

- Definir entidades principales: Árbitro, Partido, Designación, Categoría, Campo, Usuario.  
- Crear el modelo relacional en PostgreSQL y los repositorios JPA correspondientes.  
- Implementar endpoints REST para CRUD de estas entidades y lógica de negocio básica.  
- Desarrollar pantallas en Ionic: login, listado de partidos, detalle de designaciones, perfil de árbitro.  
- Integrar notificaciones básicas o sistema de mensajes internos si el tiempo lo permite.

## 6. Recursos materiales y personales (RA2.f)

- **Materiales**: PC con Java, Node.js, Ionic CLI, PostgreSQL, IDEs (IntelliJ/VS Code) y herramientas de control de versiones (Git/GitHub).  
- **Personales**: alumno desarrollador del TFG y tutor del proyecto.  

## 7. Necesidades de financiación (RA2.g)

El proyecto se realiza con herramientas gratuitas o con licencias académicas, por lo que los costes se limitan a:  
- Posible hosting del backend y base de datos (plan gratuito o de bajo coste).  
- Costes de dominio o certificados opcionales si se quiere un nombre de dominio propio.

## 8. Estado actual del proyecto

En fase de **planificación inicial** según el RA2: se han definido objetivos, viabilidad técnica, fases, actividades y recursos.
