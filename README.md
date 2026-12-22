🖥️ Hybrid Homelab Infrastructure: Windows Server ADDS, Hyper-V & Ubuntu Docker







📋 Resumen del Proyecto

Este repositorio documenta el diseño, migración V2V y administración de una infraestructura híbrida (Homelab) distribuida en dos nodos físicos. El objetivo es simular un entorno empresarial real integrando servicios de directorio (Active Directory, DNS y DHCP), virtualización de tipo 1 (Hyper-V), contenerización en Linux, proxy inverso, monitorización y copias de seguridad automatizadas.
💡 Caso de uso real (Optimización y Migración V2V): El laboratorio partió de un entorno monolítico en VirtualBox sobre hardware antiguo con cuello de botella de E/S (HDD mecánico) y saturación de RAM (92 %). Se rediseñó separando las cargas críticas de Windows sobre almacenamiento SSD NVMe y dedicando el nodo antiguo a servicios Linux/Docker 24/7 y almacenamiento de backups.

🏗️ Arquitectura e Infraestructura Física


Nodo	Hardware	Sistema Base / Hipervisor	Rol y Cargas de Trabajo
Nodo 01 (Compute & AD)
	Lenovo ThinkPad L14 Gen 3
• Intel Core i5-1245U
• 32 GB RAM DDR4
• 512 GB SSD NVMe	Windows 11 Pro + Hyper-V	• SRV-AD01 (Windows Server 2022): Controlador de Dominio (ad.lab.test), DNS y DHCP.
• CLIENTE-W10 (Windows 10 Pro): Equipo cliente unido al dominio para pruebas de GPO y red.
Nodo 02 (Services & Backup)
	HP Laptop (24/7)
• Intel Core i3-7100U
• 12 GB RAM DDR4
• 1 TB HDD SATA	Ubuntu Server (Sin GUI)	• Contenedores Docker: Portainer, Nginx Proxy Manager, Nginx y Grafana.
• Almacenamiento (SMB/NFS): Repositorio de ISOs y copias de seguridad de VMs.

🏗️ Arquitectura e Infraestructura FísicaExportar a Hojas de cálculo

🌐 Topología de Red y Servicios

Mostrar el código
Descargar diagrama en formato SVG
• Conmutación Virtual Aislada (WinNAT): Configuración de un conmutador interno (Lab-NAT-Switch) en el segmento 192.168.50.0/24 para encapsular el servidor DHCP/DNS de Active Directory y evitar colisiones con la red doméstica física.
• Servicios de Dominio (ad.lab.test): Controlador SRV-AD01 (192.168.50.10) gestionando resolución DNS interna, concesiones DHCP (ámbito 192.168.50.0/24 con Opción 003 Router hacia 192.168.50.1) y políticas de grupo.
• Contenedores y Observabilidad: Despliegue de servicios ligeros en Ubuntu Server mediante Docker Compose, centralizando acceso web con Nginx Proxy Manager y métricas en Grafana.

📂 Estructura del Repositorio

text
├── docs/
│   ├── 01-infraestructura-y-red-hyperv.md  # Auditoría hardware, Hyper-V y red WinNAT
│   ├── 02-migracion-vbox-a-hyperv.md       # Migración V2V (VDI -> VHD -> VHDX), ADDS y DHCP
│   └── 03-ubuntu-docker-monitoring.md      # Despliegue bare-metal en Nodo 02 y stack Docker
├── docker/
│   ├── docker-compose.yml                  # Definición de servicios (sanitizado)
│   └── .env.example                        # Plantilla de variables de entorno
├── scripts/
│   ├── Backup-HyperVMs.ps1                 # Automatización de backups de VMs en PowerShell
│   └── server-healthcheck.sh               # Script Bash de monitorización de contenedores
└── assets/                                 # Evidencias técnicas y capturas de despliegue
Usa el código con precaución.

🛠️ Competencias Técnicas Demostradas

• Administración de Sistemas Windows: Despliegue y migración de Active Directory (ad.lab.test), DNS, ámbitos DHCP y diagnóstico de canal seguro (nltest).
• Virtualización y Migración V2V: Conversión de discos en dos etapas (VBoxManage + Convert-VHD), configuración de Hyper-V y troubleshooting de almacén de componentes (DISM).
• Administración Linux y Contenedores: Despliegue de Ubuntu Server sin entorno gráfico, gestión de volúmenes persistentes y orquestación con Docker Compose.
• Documentación y Troubleshooting: Registro estructurado de incidencias reales, causa raíz y resolución mediante CLI (PowerShell / Bash).

🚀 Próximas Mejoras (Roadmap)

• [ ] Automatizar copias de seguridad periódicas de las VMs .vhdx hacia el almacenamiento de 1 TB del Nodo 02 mediante PowerShell.
• [ ] Implementar acceso remoto seguro entre nodos y desde el exterior mediante VPN (Tailscale / WireGuard).
• [ ] Configurar alertas de estado de contenedores y recursos en Grafana.

📫 Contacto

Si eres reclutador o responsable técnico y quieres comentar algún detalle sobre esta arquitectura o posibles oportunidades profesionales en España, puedes contactar conmigo a través de:
• LinkedIn: Tu Perfil de LinkedIn
• Email: tu.email@ejemplo.com