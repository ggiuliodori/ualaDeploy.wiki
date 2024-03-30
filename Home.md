# Documentación de Arquitectura del Sistema

## Introducción

Esta documentación proporciona una visión general de la arquitectura. 
Describe los componentes principales, sus interacciones y cómo se proporciona funcionalidad a los usuarios finales.

## Objetivos de la Arquitectura

El objetivo principal de la arquitectura es garantizar la escalabilidad horizontal de los servicios.
Además, proporciona performance en la lectura de datos.

## Componentes Principales

El sistema se compone de los siguientes componentes principales:

- API GATEWAY
- MICROSERVICIOS
- BASE DE DATOS RELACIONAL (MYSQL)
- BASE DE DATOS NOSQL (MONGO)
- CHACHE (REDIS)

## Diagrama de arquitectura
<img width="1590" alt="image" src="https://github.com/ggiuliodori/ualaDeploy/assets/59845207/0a17154c-d54a-45fe-be5f-f984bb76861b">

## Diagrama de secuencia
// TODO; crear diagrama de secuencia con mermaid

## La arquitectura del sistema sigue los siguientes patrones:

Arquitectura basada en Microservicios: El sistema se divide en componentes independientes y autocontenidos que realizan una función específica. Esto permite una fácil escalabilidad y mantenimiento.
