# Capítulo 00. Visión y arquitectura

[Índice](../README.md) · [Siguiente: hardware y Proxmox](01-hardware-y-proxmox.md)

**Estado:** diseño inicial en evolución · Diciembre de 2026

## Objetivo

Quiero crear un laboratorio donde pueda aprender administración de sistemas Linux y utilizar esos conocimientos para construir servicios propios. Mi objetivo a largo plazo es poder gestionar una infraestructura reproducible, con servicios, almacenamiento y automatización centralizados, sin depender siempre de mi ordenador principal.

## Decisión inicial de arquitectura

La idea es que Proxmox se encargue de la virtualización y que los servicios se ejecuten dentro de una VM de Ubuntu Server. Docker se ejecuta en esa VM para poder organizar y separar los servicios mediante contenedores.

```mermaid
flowchart TD
    A[Servidor físico] --> B[Proxmox VE]
    B --> C[VM Ubuntu Server]
    C --> D[Docker Engine]
    D --> E[Contenedores y servicios - en desarrollo]
```

La VM tiene su propio kernel. Los contenedores aíslan procesos y entornos, pero comparten el kernel de Ubuntu. Son dos niveles diferentes de aislamiento.

## Alcance actual

- Proxmox operativo y administrable de forma remota.
- Ubuntu Server instalado con recursos dedicados.
- SSH mediante claves, firewall y actualizaciones automáticas de seguridad.
- Docker Engine y Docker Compose instalados.

## Evolución prevista

Quiero incorporar servicios desplegados con Compose, almacenamiento y backups, y posteriormente automatizar tareas y experimentar con la orquestación de herramientas y agentes. También estoy explorando NixOS y la configuración declarativa en otros entornos del laboratorio.

Estas son líneas de trabajo futuras: el libro las documentará cuando se implementen y se verifiquen.
