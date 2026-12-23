# 02. Migración V2V de VirtualBox a Hyper-V (Active Directory, DNS, DHCP y cliente)

[⬅️ Volver al README](../README.md)

## 📋 Objetivo

Migrar las máquinas virtuales del entorno Windows (`SRV-AD01`, con Windows Server 2022 y AD DS/DNS/DHCP, y `CLIENTE-W10`, con Windows 10 Pro) desde Oracle VirtualBox (equipo antiguo con HDD) a Microsoft Hyper-V (ThinkPad con SSD NVMe), conservando el dominio `ad.lab.test` y los servicios de red sin reinstalar.

## 🧹 1. Preparación de las VM de origen (VirtualBox)

Antes de exportar los discos virtuales, se hizo lo siguiente en cada máquina:

1. **Consolidación de disco:** eliminación de todas las instantáneas para fusionar los discos diferenciales en un único `.vdi`.
2. **Limpieza de controladores:** desinstalación de VirtualBox Guest Additions y expulsión de la ISO, para evitar conflictos de controladores en el nuevo hipervisor.
3. **Apagado limpio:** apagado completo, sin estados guardados.
4. **Revisión del firmware:** ambas usaban arranque BIOS/MBR (casilla EFI desmarcada), por lo que se crearon como **Generación 1** en Hyper-V.

## 🔄 2. Conversión de discos en dos etapas (VDI → VHD → VHDX)

### Por qué `.vhdx`

- **Resiliencia:** registra los cambios de metadatos, lo que reduce el riesgo de corrupción del disco ante apagados inesperados.
- **Rendimiento:** mejor alineación en discos con sectores físicos de 4 KB.
- **Compatibilidad:** admitido por las máquinas virtuales de Generación 1.

### Etapa 1: exportación de `.vdi` a `.vhd` (equipo de origen)

```cmd
"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" clonemedium "C:\Users\Usuario\VirtualBox VMs\Windows-Server2022\Windows-Server2022.vdi" "C:\Migracion\SRV-AD01.vhd" --format VHD

"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" clonemedium "C:\Users\Usuario\VirtualBox VMs\WINDOWS10-PC\WINDOWS10-PC.vdi" "C:\Migracion\WINDOWS10-PC.vhd" --format VHD
```

![Error al clonar a VHDX y conversión correcta a VHD con VBoxManage](../assets/04-vboxmanage-convert-vhd.png)

### Etapa 2: conversión de `.vhd` a `.vhdx` (equipo de destino)

Tras copiar los `.vhd` por la red local (SMB) al SSD del ThinkPad (`C:\HyperV-VMs`), se convirtieron con el módulo de Hyper-V:

```powershell
Convert-VHD -Path "C:\HyperV-VMs\SRV-AD01.vhd" -DestinationPath "C:\HyperV-VMs\SRV-AD01.vhdx" -VHDType Dynamic

Convert-VHD -Path "C:\HyperV-VMs\WINDOWS10-PC.vhd" -DestinationPath "C:\HyperV-VMs\WINDOWS10-PC.vhdx" -VHDType Dynamic
```

## 🖥️ 3. Despliegue en Hyper-V y ajustes posteriores

**Máquinas virtuales:** Generación 1, 4 GB de RAM dinámica y 2 vCPU cada una, conectadas a `Lab-NAT-Switch`.

![Las dos máquinas virtuales en ejecución en Hyper-V](../assets/05-hyperv-convert-vhd.png)

**Red de `SRV-AD01`:** se eliminó el adaptador antiguo de VirtualBox y se asignó la IP fija `192.168.50.10`, puerta de enlace `192.168.50.1` y DNS `127.0.0.1`.

**Limpieza de DNS:** se eliminó el registro A huérfano y se forzó el registro de los registros SRV de Active Directory:

```powershell
Remove-DnsServerResourceRecord -ZoneName "ad.lab.test" -RRType "A" -Name "@" -RecordData "198.168.50.10" -Force -ErrorAction SilentlyContinue
ipconfig /registerdns
nltest /dsregdns
```

**Servidor DHCP:** se configuró la opción 003 (Router) del ámbito `192.168.50.0` para que los clientes reciban la puerta de enlace de WinNAT:

```powershell
Set-DhcpServerv4OptionValue -ScopeId 192.168.50.0 -Router 192.168.50.1
```

**Verificación en `CLIENTE-W10`:** concesión DHCP (`192.168.50.100`), resolución DNS y canal seguro con el controlador de dominio (`nltest /sc_verify:ad.lab.test`).

![Verificación de DHCP, DNS y canal seguro en CLIENTE-W10](../assets/06-ad-dhcp-verification.png)

## 🛠️ 4. Incidencias resueltas

### Incidencia 01: error VERR_INVALID_PARAMETER al clonar directamente a `.vhdx`

- **Síntoma:** `VBoxManage clonemedium ... --format VHDX` devolvió `VD: backend 'VHDX' cannot create base images (VERR_INVALID_PARAMETER)`.
- **Diagnóstico:** VirtualBox puede leer `.vhdx`, pero no crear imágenes base en ese formato.
- **Solución:** exportar a `.vhd` con VBoxManage y convertir después a `.vhdx` dinámico con `Convert-VHD`.

### Incidencia 02: clientes DHCP sin puerta de enlace tras migrar a WinNAT

- **Síntoma:** `CLIENTE-W10` recibía IP (`192.168.50.100`) y DNS (`192.168.50.10`), pero no puerta de enlace ni salida a internet.
- **Diagnóstico:** en VirtualBox, el tráfico externo salía por un segundo adaptador NAT, así que el ámbito DHCP no distribuía la opción 003.
- **Solución:** configurar la opción 003 con `192.168.50.1` mediante `Set-DhcpServerv4OptionValue` y renovar la concesión (`ipconfig /renew`).
