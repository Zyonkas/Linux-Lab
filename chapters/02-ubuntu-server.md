# Capítulo 02. Aprovisionamiento de la VM Ubuntu Server

[Anterior: hardware y Proxmox](01-hardware-y-proxmox.md) · [Índice](../README.md) · [Siguiente: seguridad y snapshots](03-seguridad-y-snapshots.md)

**Estado:** base operativa · Diciembre de 2026

## Objetivo

Crear un sistema Linux independiente del hipervisor para alojar los servicios del laboratorio.

## Configuración de la VM

| Parámetro | Configuración |
| --- | --- |
| Sistema operativo | Ubuntu Server 26.04.1 LTS |
| CPU | 4 vCPU |
| Memoria asignada | 8 GiB |
| Disco virtual | 64 GiB, almacenamiento LVM-thin en Proxmox |
| Firmware | OVMF (UEFI) |
| Adaptador de red | VirtIO, conectado al bridge de Proxmox |

## Proceso

1. Descargué la ISO de Ubuntu Server y calculé su SHA-256 para la comprobación de integridad.
2. Creé la máquina virtual desde el panel Proxmox y configuré sus recursos.
3. Arranqué el instalador. La consola presentó problemas de visualización, pero el instalador respondía y pude continuar.
4. Configuré la red del invitado y completé la instalación.
5. Reinicié la VM y verifiqué el acceso SSH desde mi equipo.

## Comprobaciones

Dentro de la VM utilicé comprobaciones simples para conocer los recursos disponibles antes de instalar servicios:

```bash
nproc
free -h
df -h /
ip -br addr
```

| Comprobación | Resultado observado |
| --- | --- |
| Procesadores disponibles | 4 |
| Memoria visible en Ubuntu | 7.2 GiB |
| Swap | 4 GiB |
| Sistema de archivos raíz | 49 GiB |
| Acceso SSH | Operativo |

El espacio del sistema de archivos raíz no representa la totalidad del disco virtual. La siguiente fase se centra en el acceso remoto, mantenimiento y seguridad básica del sistema.
