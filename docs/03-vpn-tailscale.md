# 03. Conexión de dos sedes con Tailscale (VPN)

[⬅️ Volver al README](../README.md)

## 📋 El problema

`SRV-AD01` vive en una red privada dentro del ThinkPad (`192.168.50.0/24`). Ubuntu está en otro equipo (HP) y no podía llegar a él.

## 💡 La solución

Un túnel privado y cifrado. El ThinkPad actúa de **puerta de entrada** (*subnet router*) a la red del laboratorio, así que no hace falta instalar Tailscale en el controlador de dominio.

```mermaid
flowchart LR
    u["Ubuntu (HP)<br>100.101.8.52"] == "Túnel Tailscale" ==> t["ThinkPad<br>100.99.241.78"]
    t --> dc["SRV-AD01<br>192.168.50.10"]
```

## ⚙️ Pasos

**1. Instalar y conectar Tailscale en Ubuntu**

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

![Conexión de Ubuntu a Tailscale](../assets/08-tailscale-conexion.png)

**2. En el ThinkPad, instalar y anunciar la red del laboratorio**

```powershell
winget install --id Tailscale.Tailscale -e
tailscale up
tailscale set --advertise-routes=192.168.50.0/24
```

**3. Aprobar la ruta** en la consola web de Tailscale.

![ThinkPad publicando la subred](../assets/09-tailscale-subnets.png)

**4. Aceptar la ruta en Ubuntu y probar DNS y LDAP**

```bash
sudo tailscale set --accept-routes
nc -zv 192.168.50.10 53
nc -zv 192.168.50.10 389
```

![Puertos del controlador accesibles](../assets/10-tailscale-puertos.png)

**5. DNS dividido:** en la consola web, el servidor `192.168.50.10` se usa **solo** para `ad.lab.test`.

![Resolución del dominio y hora sincronizada](../assets/11-split-dns.png)

## 🛠️ Incidencias resueltas

| Síntoma | Causa | Solución |
|---|---|---|
| `apt` no podía bloquear `dpkg` | Actualizaciones automáticas en curso | Esperar a que terminaran y repetir |
| Windows mostraba `NoState` | El servicio aún no había arrancado | Esperar o reiniciar el servicio y volver a anunciar la ruta |

![Bloqueo de dpkg](../assets/07-incidencia-dpkg.png)
