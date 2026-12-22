02. Migración V2V de VirtualBox a Hyper-V (Active Directory, DNS, DHCP y Cliente)


📋 Objetivo

Migrar las máquinas virtuales críticas del entorno Windows (SRV-AD01 con Windows Server 2022 ADDS/DNS/DHCP y CLIENTE-W10 con Windows 10 Pro) desde Oracle VirtualBox (en el nodo antiguo con HDD) hacia Microsoft Hyper-V (en el ThinkPad con SSD NVMe), preservando la integridad del dominio ad.lab.test y los servicios de red sin reinstalaciones.

🧹 1. Preparación de las VMs de Origen (VirtualBox)

Antes de exportar los discos virtuales, se ejecutaron las siguientes tareas de saneamiento en cada máquina virtual:
1. Consolidación de disco: Eliminación de todas las instantáneas (Snapshots) para fusionar los discos diferenciales en un único archivo base .vdi íntegro.
2. Limpieza de controladores: Desinstalación de Oracle VM VirtualBox Guest Additions desde el sistema operativo invitado y expulsión de la imagen ISO óptica para prevenir conflictos de controladores de almacenamiento/vídeo al arrancar bajo el hipervisor de Microsoft.
3. Apagado limpio: Apagado completo (Shutdown) de las VMs evitando estados guardados (Saved State).
4. Auditoría de firmware: Se verificó que ambas máquinas utilizaban arranque clásico BIOS/MBR (casilla EFI desmarcada en VirtualBox), requisito determinante para crearlas como Generación 1 en Hyper-V.

🔄 2. Conversión de Discos Virtuales en Dos Etapas (VDI → VHD → VHDX)


Justificación técnica del formato .vhdx

Se descartó mantener los discos en formato heredado .vhd y se optó por convertirlos al formato moderno .vhdx debido a:
• Resiliencia ante fallos: Incorpora journaling de metadatos que evita la corrupción de la base de datos de Active Directory (NTDS.dit) ante apagados inesperados.
• Rendimiento en SSD NVMe: Alineación nativa de sectores lógicos de 4 KB.
• Compatibilidad: Soportado de forma nativa por máquinas virtuales de Generación 1 en Hyper-V.

Etapa 1: Exportación de .vdi a .vhd (Host Origen - VirtualBox)

cmd
"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" clonemedium "C:\Users\Usuario\VirtualBox VMs\Windows-Server2022\Windows-Server2022.vdi" "C:\Migracion\Windows-Server2022.vhd" --format VHD

"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" clonemedium "C:\Users\Usuario\VirtualBox VMs\WINDOWS10-PC\WINDOWS10-PC.vdi" "C:\Migracion\WINDOWS10-PC.vhd" --format VHD
Usa el código con precaución.

Etapa 2: Conversión final de .vhd a .vhdx (Host Destino - Hyper-V)

Tras transferir los archivos .vhd por red local (SMB) al almacenamiento NVMe del ThinkPad (C:\HyperV-VMs), se ejecutó la conversión nativa mediante el módulo de Hyper-V en PowerShell:
powershell
Convert-VHD -Path "C:\HyperV-VMs\Windows-Server2022.vhd" -DestinationPath "C:\HyperV-VMs\Windows-Server2022.vhdx" -VHDType Dynamic

Convert-VHD -Path "C:\HyperV-VMs\WINDOWS10-PC.vhd" -DestinationPath "C:\HyperV-VMs\WINDOWS10-PC.vhdx" -VHDType Dynamic
Usa el código con precaución.

🖥️ 3. Despliegue en Hyper-V y Ajustes Post-Migración (ADDS / DNS / DHCP)

• Configuración de VMs: Creación de VMs Generación 1 con 4 GB de RAM dinámica y 2 vCPUs cada una, conectadas al conmutador Lab-NAT-Switch.
• Consolidación de red en SRV-AD01: Se eliminó el adaptador fantasma antiguo de VirtualBox y se asignó la IP fija 192.168.50.10, puerta de enlace 192.168.50.1 y DNS 127.0.0.1.
• Saneamiento de DNS: Se eliminaron registros A huérfanos antiguos y se forzó el re-registro limpio de registros SRV de Active Directory:powershell
Remove-DnsServerResourceRecord -ZoneName "ad.lab.test" -RRType "A" -Name "@" -RecordData "198.168.50.10" -Force -ErrorAction SilentlyContinue
ipconfig /registerdns
nltest /dsregdns
Usa el código con precaución.
• Actualización del servidor DHCP: Se actualizó la Opción 003 (Enrutador) del ámbito 192.168.50.0 para que todos los clientes DHCP reciban automáticamente la puerta de enlace WinNAT (192.168.50.1) y tengan salida a internet:powershell
Set-DhcpServerv4OptionValue -ScopeId 192.168.50.0 -Router 192.168.50.1
Usa el código con precaución.
• Verificación de relación de confianza: En CLIENTE-W10 (IP 192.168.50.100 vía DHCP) se validó el canal seguro con el controlador de dominio mediante nltest /sc_verify:ad.lab.test.

🛠️ 4. Troubleshooting (Incidencias Resueltas)


Incidencia 01: Error VERR_INVALID_PARAMETER al clonar directamente a .vhdx con VBoxManage

• Síntoma: Al intentar convertir directamente .vdi a .vhdx mediante VBoxManage clonemedium ... --format VHDX, la herramienta devolvió: VD: backend 'VHDX' cannot create base images (VERR_INVALID_PARAMETER).
• Diagnóstico: El CLI de Oracle VirtualBox soporta lectura de .vhdx, pero no implementa la creación de imágenes base nuevas en dicho formato.
• Solución: Conversión nativa en dos etapas: exportación intermedia a .vhd con VBoxManage y conversión final a .vhdx dinámico con Convert-VHD en Hyper-V.

Incidencia 02: Clientes DHCP sin puerta de enlace tras migrar a arquitectura WinNAT

• Síntoma: Tras reenlazar el servicio DHCP en SRV-AD01 al nuevo adaptador virtual de Hyper-V, CLIENTE-W10 recibía IP (192.168.50.100) y DNS (192.168.50.10), pero carecía de puerta de enlace predeterminada y salida a internet.
• Diagnóstico: En el diseño anterior de VirtualBox con doble tarjeta, el tráfico externo salía por un segundo adaptador NAT independiente, por lo que el ámbito DHCP no distribuía la Opción 003 Router.
• Solución: Se configuró la Opción 003 Router apuntando a 192.168.50.1 mediante Set-DhcpServerv4OptionValue y se renovó la concesión en el cliente (ipconfig /renew).