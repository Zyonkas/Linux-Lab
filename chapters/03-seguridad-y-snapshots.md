# Capítulo 03. Seguridad básica y snapshots

[Anterior: Ubuntu Server](02-ubuntu-server.md) · [Índice](../README.md) · [Siguiente: Docker](04-docker.md)

**Estado:** configurado y verificado; restauración pendiente · 7 de diciembre de 2026

## Objetivo

Dejar una base estable para empezar a instalar servicios en Ubuntu y disponer de un punto de recuperación previo a esos cambios.

## Acceso remoto y firewall

Configuré SSH para utilizar autenticación por clave pública y deshabilité el acceso directo de root y la autenticación por contraseña. Antes de continuar, revisé la sintaxis y la configuración efectiva del servidor SSH.

```bash
sudo sshd -t
sudo sshd -T
sudo ufw status verbose
```

La configuración efectiva de SSH mostraba:

```text
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
```

Activé UFW con política de entrada denegada, salida permitida y una regla para SSH. El acceso remoto continuó funcionando.

## Actualizaciones y mantenimiento

Revisé las actualizaciones automáticas de seguridad y completé las actualizaciones disponibles. Comprobaciones posteriores:

```bash
systemctl --failed
sudo dpkg --audit
apt list --upgradable
sudo unattended-upgrade --dry-run
```

Observé cero unidades fallidas, ninguna inconsistencia de paquetes ni actualizaciones pendientes en la revisión posterior. No había reinicio pendiente y confirmé el acceso SSH después de actualizar.

## Snapshot

Antes de instalar Docker creé en Proxmox el snapshot `baseline-hardened` de la VM. El objetivo es poder hacer rollback al estado previo si una modificación posterior rompe el sistema o se pierde el acceso.

Un snapshot permite regresar a un estado anterior; no sustituye a una copia de seguridad independiente. Si se pierde el almacenamiento original, hace falta una copia que se conserve fuera de él.

## Siguiente paso

El snapshot existe, pero todavía no he realizado una prueba de restauración. La estrategia de backup y recuperación se documentará en una fase posterior.
