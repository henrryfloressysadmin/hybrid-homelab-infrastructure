01. Despliegue de Hipervisor y Arquitectura de Red Aislada (Hyper-V)


📋 Objetivo

Preparar el Nodo 01 (Lenovo ThinkPad L14 Gen 3) como servidor de virtualización de tipo 1 mediante Microsoft Hyper-V, diseñando una topología de red aislada con salida a internet (NAT) que respete el direccionamiento previo del dominio Active Directory (ad.lab.test) sin interferir con la red física local.

🔍 1. Auditoría de Hardware y Preparación del Host

Antes de habilitar el rol de virtualización, se realizó una verificación técnica del equipo:
• Procesador: Intel Core i5-1245U (10 núcleos / 12 hilos) con instrucciones de virtualización por hardware (Intel VT-x / VT-d) verificadas y activas desde BIOS/UEFI.
• Memoria y Almacenamiento: 32 GB RAM DDR4 y 512 GB SSD NVMe (eliminando el cuello de botella de E/S presente en el hardware anterior).
• Salud de Batería: Verificada mediante powercfg /batteryreport (33.010 mWh / 42.000 mWh — 230 ciclos de carga). Se configuró umbral de carga máxima al 80 % en Lenovo Vantage para preservar la vida útil durante cargas sostenidas de virtualización.

Habilitación de Hyper-V

Se activó la plataforma completa de Hyper-V y sus herramientas de administración en Windows 11 Pro (Build 26300):
powershell
DISM /Online /Enable-Feature /All /FeatureName:Microsoft-Hyper-V
Usa el código con precaución.

🌐 2. Diseño de Red Virtual (vSwitch Interno + NAT)


Problema a resolver

1. Aislamiento frente a red doméstica: El entorno físico se encuentra en una red compartida sin acceso administrativo al router principal. Usar un External vSwitch provocaría colisión de servidores DHCP/DNS entre Windows Server ADDS y el router físico.
2. Simplificación de adaptadores: En el entorno original (VirtualBox), SRV-AD01 requería dos interfaces de red (una interna para el dominio 192.168.50.0/24 y otra NAT para internet). En Hyper-V se unifica todo en una sola interfaz virtual conectada a una red WinNAT.

Despliegue mediante PowerShell

Se conservó la subred original 192.168.50.0/24 para evitar reconfigurar registros DNS internos ni políticas de Active Directory:
powershell
# 1. Creación del conmutador virtual interno
New-VMSwitch -SwitchName "Lab-NAT-Switch" -SwitchType Internal

# 2. Asignación de IP estática (Gateway de la red de laboratorio) al adaptador virtual del host
$ifIndex = (Get-NetAdapter -Name "vEthernet (Lab-NAT-Switch)").ifIndex
New-NetIPAddress -IPAddress 192.168.50.1 -PrefixLength 24 -InterfaceIndex $ifIndex

# 3. Creación de la regla NAT para dar salida a internet a la subred del laboratorio
New-NetNAT -Name "Lab-NAT-Network" -InternalIPInterfaceAddressPrefix 192.168.50.0/24
Usa el código con precaución.

Plan de Direccionamiento IP (Dominio ad.lab.test — Subred 192.168.50.0/24)


Host / Máquina Virtual	Rol	Dirección IP	Máscara	Gateway	DNS Primario
ThinkPad Host (vEthernet)
	Gateway / NAT	192.168.50.1	255.255.255.0	-	-
SRV-AD01 (Windows Server 2022)
	ADDS / DNS / DHCP	192.168.50.10	255.255.255.0	192.168.50.1	127.0.0.1
WINDOWS10-PC (Windows 10 Pro)
	Cliente de Dominio	192.168.50.20 (o DHCP)	255.255.255.0	192.168.50.1	192.168.50.10

Plan de Direccionamiento IP (Dominio ad.lab.test — Subred 192.168.50.0/24)Exportar a Hojas de cálculo

🛠️ 3. Troubleshooting (Incidencias Resueltas)


Incidencia 01: Error COMException al habilitar Hyper-V mediante PowerShell

• Síntoma: Al ejecutar Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All en una instalación limpia de Windows 11 Pro (Build 26300), el sistema devolvió el error: "No se puede leer la clave del Registro de configuraciones" (System.Runtime.InteropServices.COMException).
• Diagnóstico: Se verificó la edición del sistema mediante Get-ComputerInfo confirmando que se trataba de la edición Professional (aunque internamente Windows 11 mantiene Windows 10 Pro en la clave ProductName del registro por retrocompatibilidad). El fallo indicaba inconsistencia en el almacén de componentes (WinSxS).
• Solución: Se reparó la imagen del sistema y los archivos protegidos antes de habilitar la característica mediante DISM:powershell
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
DISM /Online /Enable-Feature /All /FeatureName:Microsoft-Hyper-V
Usa el código con precaución.