# 🖥️ Homelab de dos nodos: Windows Server AD DS, Hyper-V y Ubuntu con Docker

![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-0078D4)
![Hyper-V](https://img.shields.io/badge/Hyper--V-Tipo%201-5C2D91)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420?logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-CLI-5391FE)
![Bash](https://img.shields.io/badge/Bash-CLI-4EAA25?logo=gnubash&logoColor=white)

## 📋 Resumen del proyecto

Este repositorio documenta el diseño, la migración V2V y la administración de un homelab distribuido en **dos nodos físicos**. El objetivo es simular un entorno empresarial integrando servicios de directorio (Active Directory, DNS y DHCP), virtualización de tipo 1 (Hyper-V), contenedores en Linux, proxy inverso, monitorización y copias de seguridad.

> **💡 Evolución del laboratorio**
> Partió de tres máquinas virtuales en VirtualBox sobre un equipo antiguo con HDD y la RAM saturada (92 %). Las dos de Windows se migraron a Hyper-V sobre SSD NVMe. Ubuntu Server se mantiene en VirtualBox en el equipo antiguo, que actúa como sede remota conectada por VPN.

## 🏗️ Arquitectura e infraestructura física

| Nodo | Hardware | Sistema / hipervisor | Rol y cargas de trabajo |
|---|---|---|---|
| **Nodo 01**<br>Cómputo y AD | Lenovo ThinkPad L14 Gen 3<br>Intel Core i5-1245U<br>32 GB DDR4<br>SSD NVMe 512 GB | Windows 11 Pro + Hyper-V | **SRV-AD01** (Windows Server 2022): controlador de dominio (`ad.lab.test`), DNS y DHCP<br>**CLIENTE-W10** (Windows 10 Pro): cliente del dominio para pruebas de GPO y red<br>**Métricas:** windows_exporter en ambas VM |
| **Nodo 02**<br>Sede remota | Portátil HP<br>Intel Core i3-7100U<br>12 GB DDR4<br>HDD SATA 1 TB | Windows 11 + VirtualBox<br>VM Ubuntu Server | **Docker:** Portainer, Nginx Proxy Manager, Nginx y Grafana<br>**Monitorización:** Prometheus, Node Exporter, cAdvisor y Alertas de Grafana por Correo<br>**Identidad:** unido a `ad.lab.test` |

## 🌐 Topología de red y servicios

```mermaid
flowchart LR
    subgraph n1["Nodo 01: Windows 11 Pro + Hyper-V"]
        gw["Tailscale<br>subnet router"]
        dc["SRV-AD01<br>192.168.50.10"]
        cli["CLIENTE-W10"]
    end
    subgraph n2["Nodo 02: VirtualBox"]
        u["Ubuntu Server<br>Docker"]
    end
    u == "VPN Tailscale" ==> gw
    gw --> dc
    gw --> cli
```

- **Red virtual aislada (WinNAT):** conmutador interno `Lab-NAT-Switch` en el segmento `192.168.50.0/24`, que contiene el DHCP y DNS de Active Directory y evita conflictos con la red doméstica.
- **Servicios de dominio (`ad.lab.test`):** `SRV-AD01` (`192.168.50.10`) gestiona la resolución DNS interna, las concesiones DHCP (opción 003 Router: `192.168.50.1`) y las directivas de grupo.
- **VPN y DNS dividido:** Tailscale conecta la sede remota con la red del dominio.
- **Contenedores y observabilidad:** servicios ligeros desplegados con Docker Compose, acceso web centralizado con Nginx Proxy Manager y paneles en Grafana.

## 📂 Estructura del repositorio

```text
├── docs/
│   ├── 01-infraestructura-y-red-hyperv.md   # Auditoría de hardware, Hyper-V y red WinNAT
│   ├── 02-migracion-vbox-a-hyperv.md        # Migración V2V (VDI → VHD → VHDX), AD DS y DHCP
│   ├── 03-vpn-tailscale.md                  # VPN entre sedes y DNS dividido
│   ├── 04-ubuntu-union-dominio.md           # Linux en Active Directory y permisos
│   ├── 05-monitorizacion-y-alertas.md       # Prometheus, Grafana y alertas por correo
│   └── 06-alertas-de-recursos.md            # Alertas de disco, memoria y CPU
└── assets/                                  # Capturas y evidencias del despliegue
```

## 🛠️ Competencias técnicas demostradas

- **Administración Windows:** despliegue y migración de Active Directory, DNS, ámbitos DHCP y diagnóstico del canal seguro (`nltest`).
- **Virtualización y migración V2V:** conversión de discos en dos etapas (`VBoxManage` y `Convert-VHD`), configuración de Hyper-V y reparación del almacén de componentes (`DISM`).
- **Redes e identidad híbrida Windows/Linux:** VPN con enrutamiento de subred, DNS dividido, unión a AD con SSSD y acceso por grupos.
- **Linux y contenedores:** Ubuntu Server sin entorno gráfico, volúmenes persistentes y orquestación con Docker Compose.
- **Documentación y resolución de incidencias:** registro de problemas reales, causa raíz y solución por línea de comandos (PowerShell y Bash).

## 🚀 Próximas mejoras

- [ ] Programar copias periódicas de las VM (`.vhdx`) hacia el disco de 1 TB del Nodo 02 con PowerShell.
- [ ] Automatizar la configuración de Linux con Ansible.
- [ ] Sincronizar Active Directory con Microsoft Entra ID.
- [x] Alertas por correo cuando un equipo Windows deja de responder.
- [x] Alertas de disco, memoria y CPU en los equipos Windows
- [x] Alertas sobre contenedores detenidos (cAdvisor).

## 📸 Evidencias

El proceso, con comandos y capturas, está documentado paso a paso:

- [01. Hyper-V y red aislada con NAT](docs/01-infraestructura-y-red-hyperv.md)
- [02. Migración de VirtualBox a Hyper-V](docs/02-migracion-vbox-a-hyperv.md)
- [03. VPN entre sedes con Tailscale](docs/03-vpn-tailscale.md)
- [04. Unión de Ubuntu a Active Directory](docs/04-ubuntu-union-dominio.md)
- [05. Monitorización y alertas](docs/05-monitorizacion-y-alertas.md)
- [06. Alertas de recursos](docs/06-alertas-de-recursos.md)

## 📫 Contacto

Si eres reclutador o responsable técnico y quieres comentar esta arquitectura u oportunidades profesionales en España, puedes escribirme por LinkedIn:

- **LinkedIn:** [Henrry Flores Zapata](https://www.linkedin.com/in/henrry-flores-zapata-018ba8151)
