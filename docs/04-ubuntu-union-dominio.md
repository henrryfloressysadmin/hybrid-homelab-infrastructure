# 04. Unión de Ubuntu Server a Active Directory

[⬅️ Volver al README](../README.md)

## 📋 Objetivo

Gestionar los usuarios desde un único sitio (Active Directory) y permitir el acceso al servidor Linux **solo a sus administradores**.

## 🧹 1. Limpieza previa del DNS

Aparecía un nombre antiguo del controlador (`win-4r4gkdmhtus`) apuntando a una IP de VirtualBox que ya no existe. Tras confirmar que solo había un controlador y exportar las zonas, se eliminaron los registros SRV, NS y A antiguos.

![Registros antiguos encontrados](../assets/12-dns-registros-antiguos.png)
![Solo responde srv-ad01](../assets/13-dns-limpieza.png)

## 🔗 2. Unión al dominio

```bash
sudo apt-get install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin krb5-user packagekit
realm discover ad.lab.test
sudo realm join -v --user=Administrator ad.lab.test
realm list
```

![Ubuntu como miembro del dominio](../assets/14-union-dominio.png)

## 🔐 3. Mínimo privilegio

En AD se creó el grupo `Linux-Admins`. En Ubuntu:

```bash
sudo realm deny --all
sudo realm permit -g linux-admins@ad.lab.test
echo '%linux-admins@ad.lab.test ALL=(ALL:ALL) ALL' | sudo tee /etc/sudoers.d/linux-admins
sudo chmod 440 /etc/sudoers.d/linux-admins
sudo visudo -c
sudo pam-auth-update --enable mkhomedir
```

## ✅ 4. Pruebas

**Usuario del grupo:** entra y puede usar `sudo`.

![Acceso permitido a juan.linux](../assets/15-acceso-permitido.png)

**Usuario fuera del grupo:** acceso rechazado.

![Acceso denegado a ana.ventas](../assets/16-acceso-denegado.png)

## 🛠️ Incidencia resuelta: Portainer en reinicio continuo

- **Síntoma:** estado `Restarting`.
- **Diagnóstico:** `docker logs` mostraba `unknown long flag '--address'`.
- **Solución:** quitar las opciones `--address` y `--address-https` de `docker-compose.yml` y recrear el contenedor, conservando su volumen.
