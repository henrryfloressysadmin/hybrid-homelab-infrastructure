# 🖥️ Homelab de dos nodos: Windows Server AD DS, Hyper-V y Ubuntu con Docker

![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-0078D4)
![Hyper-V](https://img.shields.io/badge/Hyper--V-Tipo%201-5C2D91)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420?logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-scripts-5391FE)
![Bash](https://img.shields.io/badge/Bash-scripts-4EAA25?logo=gnubash&logoColor=white)

## 📋 Resumen del proyecto

Este repositorio documenta el diseño, la migración V2V y la administración de un homelab distribuido en **dos nodos físicos**. El objetivo es simular un entorno empresarial integrando servicios de directorio (Active Directory, DNS y DHCP), virtualización de tipo 1 (Hyper-V), contenedores en Linux, proxy inverso, monitorización y copias de seguridad.

> **💡 Caso real de optimización y migración V2V**
> El laboratorio partió de un entorno monolítico en VirtualBox sobre hardware antiguo, con un cuello de botella de E/S (HDD mecánico) y la RAM saturada (92 %). Se rediseñó llevando las cargas de Windows a almacenamiento SSD NVMe y dedicando el equipo antiguo a servicios Linux/Docker 24/7 y a copias de seguridad.

## 🏗️ Arquitectura e infraestructura física

| Nodo | Hardware | Sistema / hipervisor | Rol y cargas de trabajo |
|---|---|---|---|
| **Nodo 01**<br>Cómputo y AD | Lenovo ThinkPad L14 Gen 3<br>Intel Core i5-1245U<br>32 GB DDR4<br>SSD NVMe 512 GB | Windows 11 Pro + Hyper-V | **SRV-AD01** (Windows Server 2022): controlador de dominio (`ad.lab.test`), DNS y DHCP<br>**CLIENTE-W10** (Windows 10 Pro): cliente del dominio para pruebas de GPO y red |
| **Nodo 02**<br>Servicios y backup | Portátil HP (24/7)<br>Intel Core i3-7100U<br>12 GB DDR4<br>HDD SATA 1 TB | Ubuntu Server (sin GUI) | **Docker:** Portainer, Nginx Proxy Manager, Nginx y Grafana<br>**SMB/NFS:** repositorio de ISO y copias de seguridad de VM |

## 🌐 Topología de red y servicios

```mermaid
flowchart TB
    router["Router doméstico"]

    subgraph n1["Nodo 01: Windows 11 Pro + Hyper-V"]
        nat["WinNAT<br>192.168.50.1"]
        subgraph lab["Lab-NAT-Switch: 192.168.50.0/24"]
            dc["SRV-AD01<br>192.168.50.10<br>AD DS, DNS, DHCP"]
            cli["CLIENTE-W10<br>IP por DHCP"]
        end
    end

    subgraph n2["Nodo 02: Ubuntu Server"]
        docker["Docker Compose<br>Portainer, NPM, Nginx, Grafana"]
        store["SMB/NFS<br>ISO y backups"]
    end

    router --- nat
    router --- n2
    nat --- dc
    nat --- cli
    dc -. "DNS y DHCP" .-> cli
```

- **Red virtual aislada (WinNAT):** conmutador interno `Lab-NAT-Switch` en el segmento `192.168.50.0/24`, que contiene el DHCP y DNS de Active Directory y evita conflictos con la red doméstica.
- **Servicios de dominio (`ad.lab.test`):** `SRV-AD01` (`192.168.50.10`) gestiona la resolución DNS interna, las concesiones DHCP (opción 003 Router: `192.168.50.1`) y las directivas de grupo.
- **Contenedores y observabilidad:** servicios ligeros desplegados con Docker Compose, acceso web centralizado con Nginx Proxy Manager y paneles en Grafana.

## 📂 Estructura del repositorio

```text
├── docs/
│   ├── 01-infraestructura-y-red-hyperv.md   # Auditoría de hardware, Hyper-V y red WinNAT
│   ├── 02-migracion-vbox-a-hyperv.md        # Migración V2V (VDI → VHD → VHDX), AD DS y DHCP
│   └── 03-ubuntu-docker-monitoring.md       # Instalación en el Nodo 02 y stack Docker (pendiente)
├── docker/
│   ├── docker-compose.yml                   # Definición de servicios (sanitizado)
│   └── .env.example                         # Plantilla de variables de entorno
├── scripts/
│   ├── Backup-HyperVMs.ps1                  # Copia de seguridad de VM con PowerShell
│   └── server-healthcheck.sh                # Comprobación del estado de los contenedores
└── assets/                                  # Capturas y evidencias del despliegue
```

## 🛠️ Competencias técnicas demostradas

- **Administración Windows:** despliegue y migración de Active Directory, DNS, ámbitos DHCP y diagnóstico del canal seguro (`nltest`).
- **Virtualización y migración V2V:** conversión de discos en dos etapas (`VBoxManage` y `Convert-VHD`), configuración de Hyper-V y reparación del almacén de componentes (`DISM`).
- **Linux y contenedores:** Ubuntu Server sin entorno gráfico, volúmenes persistentes y orquestación con Docker Compose.
- **Documentación y resolución de incidencias:** registro de problemas reales, causa raíz y solución por línea de comandos (PowerShell y Bash).

## 🚀 Próximas mejoras

- [ ] Programar copias periódicas de las VM (`.vhdx`) hacia el disco de 1 TB del Nodo 02 con PowerShell.
- [ ] Implementar acceso remoto seguro entre nodos y desde el exterior mediante VPN (Tailscale o WireGuard).
- [ ] Configurar en Grafana alertas sobre el estado de contenedores y recursos.

## 📸 Evidencias

El proceso, con comandos y capturas, está documentado paso a paso:

- [01. Hyper-V y red aislada con NAT](docs/01-infraestructura-y-red-hyperv.md)
- [02. Migración de VirtualBox a Hyper-V](docs/02-migracion-vbox-a-hyperv.md)

## 📫 Contacto

Si eres reclutador o responsable técnico y quieres comentar esta arquitectura u oportunidades profesionales en España, puedes escribirme:

- **LinkedIn:** [Tu perfil](https://www.linkedin.com/in/TU-USUARIO)
- **Email:** tu.email@ejemplo.com
