# Linux Lab: Infrastructure Journey

Linux Lab es mi laboratorio personal para aprender administración de sistemas, redes, virtualización e infraestructura mediante proyectos prácticos. La idea es construir una infraestructura que pueda utilizar para mis propios servicios y proyectos, y documentar su evolución fase por fase.

Este repositorio funciona como un libro técnico. Cada capítulo recoge el objetivo, las decisiones de arquitectura, lo que he configurado, las comprobaciones que he realizado y los siguientes pasos. Las fases pendientes aparecen claramente identificadas.

## Índice

| Capítulo | Descripción | Estado |
| --- | --- | --- |
| [00. Visión y arquitectura](chapters/00-vision-y-arquitectura.md) | Objetivos y separación de las capas de infraestructura | En evolución |
| [01. Hardware y Proxmox](chapters/01-hardware-y-proxmox.md) | Servidor físico, virtualización y acceso remoto | Base operativa |
| [02. VM Ubuntu Server](chapters/02-ubuntu-server.md) | Aprovisionamiento del sistema invitado | Base operativa |
| [03. Seguridad básica y snapshots](chapters/03-seguridad-y-snapshots.md) | SSH, firewall, mantenimiento y punto de recuperación | Configurado; restauración pendiente |
| [04. Docker y contenedores](chapters/04-docker.md) | Instalación de Docker Engine y Compose, primer contenedor | Instalación verificada |
| 05. Redes y despliegue con Compose | Redes de contenedores y despliegue de servicios | Pendiente |
| 06. Backups y recuperación | Copias independientes y pruebas de restauración | Pendiente |
| 07. Automatización y servicios | Automatización de tareas y servicios propios | Planificado |

## Estado actual

Un servidor Proxmox VE operativo aloja una VM Ubuntu Server. La configuración inicial de acceso remoto, mantenimiento y seguridad está hecha. Docker está instalado y el primer contenedor de prueba se ha ejecutado correctamente.

La infraestructura está en desarrollo. No se trata de un entorno de producción profesional. La documentación evoluciona conforme realizo nuevas pruebas.

Las direcciones de red, identificadores personales y credenciales se omiten intencionadamente.
