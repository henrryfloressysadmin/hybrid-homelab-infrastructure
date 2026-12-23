# 01. Despliegue del hipervisor y arquitectura de red aislada (Hyper-V)

[⬅️ Volver al README](../README.md)

## 📋 Objetivo

Preparar el Nodo 01 (Lenovo ThinkPad L14 Gen 3) como servidor de virtualización de tipo 1 con Microsoft Hyper-V, con una red aislada con salida a internet (NAT) que respete el direccionamiento previo del dominio Active Directory (`ad.lab.test`) sin interferir con la red física local.

## 🔍 1. Auditoría de hardware y preparación del host

Antes de habilitar el rol de virtualización, se verificó el equipo:

- **Procesador:** Intel Core i5-1245U (10 núcleos / 12 hilos), con virtualización por hardware (Intel VT-x / VT-d) activa en BIOS/UEFI.
- **Memoria y almacenamiento:** 32 GB de RAM DDR4 y SSD NVMe de 512 GB, que eliminan el cuello de botella de E/S del hardware anterior.
- **Salud de la batería:** comprobada con `powercfg /batteryreport` (33.010 de 42.000 mWh, 230 ciclos). Se limitó la carga al 80 % en Lenovo Vantage para preservarla durante las cargas sostenidas de virtualización.

### Habilitación de Hyper-V

Se activó la plataforma completa de Hyper-V y sus herramientas de administración en Windows 11 Pro (build 26300):

```powershell
DISM /Online /Enable-Feature /All /FeatureName:Microsoft-Hyper-V
```

![Habilitación de Hyper-V con DISM completada](../assets/01-dism-enable-hyperv.png)

## 🌐 2. Diseño de red virtual (vSwitch interno + NAT)

### Problema a resolver

1. **Aislamiento de la red doméstica:** el equipo está en una red compartida sin acceso de administración al router. Un vSwitch externo provocaría un conflicto entre el DHCP/DNS de Windows Server y el del router.
2. **Simplificación de adaptadores:** en VirtualBox, `SRV-AD01` necesitaba dos interfaces (una interna para el dominio y otra NAT para internet). En Hyper-V basta con una interfaz conectada a una red WinNAT.

### Despliegue con PowerShell

Se conservó la subred `192.168.50.0/24` para no reconfigurar los registros DNS internos ni las directivas de Active Directory.

**Conmutador interno y puerta de enlace del laboratorio:**

```powershell
# 1. Crear el conmutador virtual interno
New-VMSwitch -SwitchName "Lab-NAT-Switch" -SwitchType Internal

# 2. Asignar la IP de puerta de enlace al adaptador virtual del host
$ifIndex = (Get-NetAdapter -Name "vEthernet (Lab-NAT-Switch)").ifIndex
New-NetIPAddress -IPAddress 192.168.50.1 -PrefixLength 24 -InterfaceIndex $ifIndex
```

![Creación del conmutador interno y asignación de la IP 192.168.50.1](../assets/02-hyperv-vswitch-ip.png)

**Regla NAT para dar salida a internet:**

```powershell
# 3. Crear la regla NAT para la subred del laboratorio
New-NetNat -Name "Lab-NAT-Network" -InternalIPInterfaceAddressPrefix 192.168.50.0/24
```

![Red NAT Lab-NAT-Network creada y activa](../assets/03-hyperv-netnat.png)

### Plan de direccionamiento IP (`ad.lab.test`, subred `192.168.50.0/24`)

| Host / VM | Rol | Dirección IP | Máscara | Puerta de enlace | DNS primario |
|---|---|---|---|---|---|
| ThinkPad (vEthernet) | Puerta de enlace / NAT | 192.168.50.1 | 255.255.255.0 | - | - |
| SRV-AD01 (Windows Server 2022) | AD DS / DNS / DHCP | 192.168.50.10 | 255.255.255.0 | 192.168.50.1 | 127.0.0.1 |
| CLIENTE-W10 (Windows 10 Pro) | Cliente del dominio | 192.168.50.100 (DHCP) | 255.255.255.0 | 192.168.50.1 | 192.168.50.10 |

> En Hyper-V, la máquina virtual del cliente se llama `WINDOWS10-PC` y el nombre del equipo en Windows es `CLIENTE-W10`.

## 🛠️ 3. Incidencias resueltas

### Incidencia 01: error COMException al habilitar Hyper-V con PowerShell

- **Síntoma:** al ejecutar `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All` en una instalación limpia de Windows 11 Pro (build 26300), apareció el error «No se puede leer la clave del Registro de configuraciones» (`System.Runtime.InteropServices.COMException`).
- **Diagnóstico:** `Get-ComputerInfo` confirmó que la edición era Professional (Windows 11 conserva «Windows 10 Pro» en la clave `ProductName` del registro). El fallo apuntaba a una inconsistencia en el almacén de componentes (WinSxS).
- **Solución:** reparar la imagen y los archivos protegidos antes de habilitar la característica con DISM:

```powershell
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
DISM /Online /Enable-Feature /All /FeatureName:Microsoft-Hyper-V
```
