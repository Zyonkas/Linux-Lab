# Capítulo 01. Hardware y Proxmox

[Anterior: visión y arquitectura](00-vision-y-arquitectura.md) · [Índice](../README.md) · [Siguiente: Ubuntu Server](02-ubuntu-server.md)

**Estado:** base operativa · 4 de diciembre de 2026

## Objetivo

Preparar el equipo físico que actuará como servidor del laboratorio y poder administrarlo desde mi ordenador principal, sin tener que conectarle un monitor para cada tarea.

## Equipo

| Componente | Configuración |
| --- | --- |
| Equipo | Dell OptiPlex 7060 |
| CPU | Intel Core i5-8500, 6 núcleos / 6 hilos |
| RAM | 32 GB |
| Almacenamiento | SSD SATA de aproximadamente 1 TB |
| Red | Ethernet Gigabit |
| Sistema | Proxmox VE 9.3.1, basado en Debian 13.8 |

## Fases

1. Instalación de Proxmox VE en el equipo físico.
2. Acceso inicial mediante consola y comprobación del panel web.
3. Conexión SSH desde mi ordenador principal.
4. Revisión del hardware, virtualización, almacenamiento y conectividad.
5. Actualización del sistema y nueva comprobación de acceso remoto.

## Comprobaciones

Realicé comprobaciones de la versión de Proxmox y del sistema, de las características de la CPU, de la disponibilidad de KVM, de la memoria, del almacenamiento y de la red.

```bash
pveversion -v
cat /etc/os-release
lscpu
ls -l /dev/kvm
free -h
lsblk
pvesm status
ip -br addr
```

Resultados observados:

- KVM disponible.
- Panel web y SSH accesibles desde el ordenador principal.
- Kernel actualizado a `7.0.14-31-pve`; nueva conexión SSH verificada tras el reinicio.
- El equipo ejecutó correctamente la VM que se documenta en el capítulo siguiente.

El servidor queda operativo de manera independiente. La siguiente fase consiste en configurar una VM para los servicios del laboratorio.
