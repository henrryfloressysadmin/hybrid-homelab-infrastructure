# 05. Monitorización y alertas de los equipos Windows

## 1. Objetivo y esquema

Vigilar `SRV-AD01` y `CLIENTE-W10` desde Ubuntu y recibir un correo si alguno deja de responder.

```mermaid
flowchart LR
    A["SRV-AD01<br>windows_exporter :9182"] --> P["Prometheus"]
    B["CLIENTE-W10<br>windows_exporter :9182"] --> P
    P --> G["Grafana<br>panel y alerta"]
    G --> M["Correo"]
```

Las flechas muestran el recorrido de los datos. La conexión la inicia Prometheus, que consulta a cada equipo a través de Tailscale.

| Equipo | IP | Función |
|---|---|---|
| SRV-AD01 | 192.168.50.10 | Controlador de dominio, DNS y DHCP |
| CLIENTE-W10 | 192.168.50.100 | Cliente del dominio |
| ubuntu-asir | (sede remota) | Prometheus y Grafana en Docker |

## 2. Instalación y recogida de métricas

### 2.1 windows_exporter

Versión usada: 0.32.2 (instalador `.msi` amd64). Comandos en PowerShell como administrador.

En `SRV-AD01`, con los colectores de sus roles:

```powershell
$msi = "$PWD\windows_exporter-0.32.2-amd64.msi"
msiexec /i $msi --% ENABLED_COLLECTORS="[defaults],ad,dns,dhcp"
```

En `CLIENTE-W10`, con los colectores por defecto:

```powershell
$msi = "$PWD\windows_exporter-0.32.2-amd64.msi"
msiexec /i $msi
```

### 2.2 Regla de firewall (en ambos equipos)

```powershell
New-NetFirewallRule -DisplayName "windows_exporter 9182" -Direction Inbound -Protocol TCP -LocalPort 9182 -RemoteAddress 192.168.50.0/24 -Action Allow
```

### 2.3 Comprobaciones

```powershell
Get-Service windows_exporter
```

```bash
curl -s http://192.168.50.10:9182/metrics | head
```

### 2.4 Configuración de Prometheus

Bloque añadido a `scrape_configs` en `prometheus.yml`:

```yaml
  - job_name: 'windows'
    scrape_interval: 30s
    scrape_timeout: 25s
    static_configs:
      - targets: ['192.168.50.10:9182']
        labels:
          equipo: 'SRV-AD01'
      - targets: ['192.168.50.100:9182']
        labels:
          equipo: 'CLIENTE-W10'
```

Validación y reinicio:

```bash
docker exec prometheus_db promtool check config /etc/prometheus/prometheus.yml
docker restart prometheus_db
```

## 3. Panel y alerta

### 3.1 Panel

Importado en Grafana el panel comunitario [Windows Exporter Dashboard 2025](https://grafana.com/grafana/dashboards/23942) (ID `23942`).

El recuadro de CPU por equipo no mostraba datos. Consulta corregida:

```promql
100 - avg by (instance) (rate(windows_cpu_time_seconds_total{job="windows",instance="$instance",mode="idle"}[5m])) * 100
```

### 3.2 Regla de alerta

| Ajuste | Valor |
|---|---|
| Nombre | `homelab-windows` |
| Consulta | `up{job="windows"}` |
| Condición | menor que 1 |
| Evaluación | cada 1 minuto |
| Periodo pendiente | 5 minutos |
| Contacto | `correo-homelab` |

### 3.3 Envío de correo (SMTP)

Las credenciales se guardan en un archivo `.env`, excluido de Git mediante `.gitignore`:

```
SMTP_USER=cuenta@ejemplo.com
SMTP_PASSWORD=contraseña_de_aplicacion
```

En `docker-compose.yml`, dentro del servicio `grafana`:

```yaml
    environment:
      - GF_SMTP_ENABLED=true
      - GF_SMTP_HOST=smtp.gmail.com:587
      - GF_SMTP_USER=${SMTP_USER}
      - GF_SMTP_PASSWORD=${SMTP_PASSWORD}
      - GF_SMTP_FROM_ADDRESS=${SMTP_USER}
      - GF_SMTP_FROM_NAME=Grafana Homelab
```

Aplicación del cambio:

```bash
docker compose config --quiet && docker compose up -d grafana
```

## 4. Incidencias resueltas

### 4.1 Cortes intermitentes en la recogida

- **Síntoma:** `up` caía a 0 a ratos, con lecturas de 10 segundos (el límite de espera).
- **Pruebas:** en el propio servidor la respuesta tardaba unos 0,05 s; desde Ubuntu, entre 0,5 y 2,5 s. Tailscale conectaba de forma directa, con latencias muy variables. El portátil remoto usa wifi de 2,4 GHz a través de un extensor, con señal débil.
- **Causa probable:** red wifi inestable.
- **Medida:** intervalo de 30 s y tiempo de espera de 25 s. En la media hora observada después no hubo cortes cortos. La red wifi sigue pendiente de mejora.

Un corte largo posterior se debió a que los equipos estaban apagados.

### 4.2 Consulta de CPU sin datos

- **Síntoma:** `No data` al consultar `windows_cpu_time_total`.
- **Causa:** en la versión instalada la métrica es `windows_cpu_time_seconds_total`.
- **Solución:** corregir el nombre en la consulta.

## 5. Prueba y evidencias

Se apagó `CLIENTE-W10`, dejando `SRV-AD01` encendido. La regla pasó a Pending y después a Firing, y llegó el correo de aviso. Al encenderlo llegó el correo Resolved y la regla volvió a Normal.

![Alerta en estado Pending](../assets/05-alerta-pending.png)
![Alerta en estado Firing](../assets/05-alerta-firing.png)
![Correo de aviso](../assets/05-correo-firing.png)
![Correo de resolución](../assets/05-correo-resolved.png)
![Regla de nuevo en Normal](../assets/05-alerta-normal.png)

## 6. Pendiente

- Mejorar la conexión del nodo remoto (cable o mejor señal wifi).
- Confirmar la reserva DHCP de `CLIENTE-W10`.
- Añadir alertas de contenedores y de recursos (CPU, memoria y disco).
