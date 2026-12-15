# ractica-virtualbox-redes
Entregable para Ejercicio Modulo 2
# Configuración de Red e Instantáneas en VirtualBox

## 1. Configuración de Red
![Configuración de Red en VirtualBox](red-virtualbox 1.png)
![Configuración de Red en VirtualBox](red-virtualbox 2.png)

## 2. Justificación Técnica
Seleccioné el modo Red Interna, porque permite aislar el entorno de pruebas del resto de la red local, manteniendo una comunicación segura y controlada únicamente entre la máquina física y la máquina virtual. Descarté el modo Bridged) debido a que conecta la máquina virtual directamente a la red física como un dispositivo más; en un entorno de laboratorio o pruebas, esto representa un riesgo de seguridad y puede generar conflictos de direcciones IP o interferencias con otros equipos de la red real.

## 3. Administrador de Instantáneas (Snapshots)
![Primer Snapshot en VirtualBox](snapshot-virtualbox.png)
