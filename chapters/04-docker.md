# Capítulo 04. Docker y contenedores

[Anterior: seguridad y snapshots](03-seguridad-y-snapshots.md) · [Índice](../README.md)

**Estado:** instalación verificada · 9 de diciembre de 2026

## Objetivo

Instalar Docker Engine y Docker Compose dentro de la VM Ubuntu para preparar la base de los servicios del laboratorio. Es mi primera experiencia práctica con Docker.

## Instalación

Comprobé primero que Docker y Compose no estaban instalados y revisé los paquetes disponibles en los repositorios de Ubuntu. Simulé la instalación antes de realizarla, para saber qué cambios haría APT.

```bash
apt-cache policy docker.io docker-compose-v2
apt-get -s install docker.io docker-compose-v2
sudo apt install docker.io docker-compose-v2
```

La simulación indicó nueve paquetes nuevos y ninguna eliminación o actualización de paquetes existentes.

## Validación

```bash
docker --version
docker compose version
systemctl is-active docker containerd
systemctl is-enabled docker containerd
sudo docker run --rm hello-world
```

Resultados:

| Componente | Resultado |
| --- | --- |
| Docker Engine | 29.1.3 |
| Docker Compose | 2.40.3 |
| Docker y containerd | Activos y habilitados |
| `hello-world` | Descarga de imagen y ejecución correctas |

El primer contenedor permitió comprobar que Docker podía descargar una imagen, crear un contenedor y ejecutarlo.

## Redes iniciales

```bash
sudo docker network ls
ip -br addr
sudo ufw status verbose
```

Docker creó tres redes predeterminadas: `bridge`, `host` y `none`. Observé la interfaz de bridge sin contenedores activos y comprobé que UFW seguía activo.

## Aprendizaje y siguientes pasos

Los contenedores permiten separar los servicios dentro de Ubuntu sin crear una VM para cada uno. Comparten el kernel del sistema. Todavía estoy aprendiendo cómo funcionan sus redes y cómo desplegar servicios mediante Compose.

El despliegue de servicios, persistencia de datos y exposición de puertos se documentarán cuando los haya configurado y comprobado.
