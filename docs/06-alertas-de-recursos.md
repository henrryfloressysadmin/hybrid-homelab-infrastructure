# 06. Alertas de recursos y contenedores

## 1. Objetivo

El documento [05](05-monitorizacion-y-alertas.md) avisa cuando un equipo Windows deja de responder. Estas reglas avisan cuando responde pero le faltan recursos.

## 2. Reglas

Todas en la carpeta `homelab`, grupo `windows` (evaluación cada minuto), con contacto `correo-homelab`.

| Regla | Condición | Periodo pendiente |
|---|---|---|
| `disco-windows` | Disco C: ocupado por encima del 85 % | 10 min |
| `memoria-windows` | Memoria usada por encima del 90 % | 10 min |
| `cpu-windows` | CPU (media de 5 min) por encima del 85 % | 10 min |

### Disco

```promql
100 - (windows_logical_disk_free_bytes{job="windows",volume="C:"} / windows_logical_disk_size_bytes{job="windows",volume="C:"}) * 100
```

### Memoria

```promql
100 - (windows_memory_available_bytes{job="windows"} / windows_memory_physical_total_bytes{job="windows"}) * 100
```

### CPU

```promql
100 - avg by (equipo) (rate(windows_cpu_time_seconds_total{job="windows",mode="idle"}[5m])) * 100
```

## 3. Pruebas

### Disco (umbral reducido)

Umbral al 80 % y pendiente de 1 minuto. `CLIENTE-W10` (83 %) pasó a Firing y `SRV-AD01` (42 %) siguió en Normal. Al restaurar el 85 % llegó el correo Resolved. El texto del correo dice 85 % porque es fijo, aunque la prueba usó 80 %.

![Disco en Firing](../assets/06-disco-firing.png)
![Correo de aviso de disco](../assets/06-correo-disco-firing.png)
![Disco en Normal](../assets/06-disco-normal.png)
![Correo de resolución de disco](../assets/06-correo-disco-resolved.png)

### Memoria (umbral reducido)

Umbral al 65 %. `SRV-AD01` (70 %) pasó a Firing y `CLIENTE-W10` siguió en Normal. Después se restauró el 90 %.

![Memoria en Firing](../assets/06-memoria-firing.png)
![Memoria en Normal](../assets/06-memoria-normal.png)

### CPU (carga real)

Con el umbral sin cambios, se cargaron todos los procesadores de `CLIENTE-W10`. La CPU llegó al 100 % y la regla pasó a Firing; al terminar la carga volvió a Normal. `SRV-AD01` estaba apagado durante esta prueba.

```powershell
1..$env:NUMBER_OF_PROCESSORS | ForEach-Object {
  Start-Job { $fin = (Get-Date).AddMinutes(10); while ((Get-Date) -lt $fin) {} }
}
```

Para detener la carga:

```powershell
Get-Job | Stop-Job
Get-Job | Remove-Job
```

![CPU en Firing](../assets/06-cpu-firing.png)
![CPU en Normal](../assets/06-cpu-normal.png)

## 4. Observaciones y pendientes

- `CLIENTE-W10` tiene el disco C: al 83 %, cerca del umbral.
- En las gráficas de memoria aparecen huecos cortos en los dos equipos a la vez. La causa probable es la red wifi; no está confirmada.

## 5. Contenedores

### 5.1 cAdvisor

Servicio añadido a `docker-compose.yml`, sin puertos publicados. Necesita `privileged: true`, que le da un acceso amplio al sistema anfitrión.

```yaml
  cadvisor:
    image: ghcr.io/google/cadvisor:0.60.6
    container_name: cadvisor
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/kmsg
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /run/containerd/containerd.sock:/run/containerd/containerd.sock:ro
      - /sys:/sys:ro
      - /var/lib/docker:/var/lib/docker:ro
      - /dev/disk:/dev/disk:ro
```

Trabajo añadido a `prometheus.yml`:

```yaml
  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']
```
Comprobación en Grafana Explore:

```promql
count by (name) (container_last_seen{job="cadvisor",name!=""})
```

Devolvió los siete contenedores, cada uno con valor 1: `cadvisor`, `grafana_dashboard`, `nginx_landing_page`, `nginx_proxy_manager`, `node_exporter`, `portainer_management` y `prometheus_db`.
### 5.2 Regla `contenedor-caido`

Carpeta `homelab`, grupo `contenedores` (cada minuto), pendiente 2 minutos, sin datos = Normal, contacto `correo-homelab`. Condición: mayor que 0.

```promql
group by (name) (present_over_time(container_last_seen{job="cadvisor",name!=""}[24h]))
unless
group by (name) (present_over_time(container_last_seen{job="cadvisor",name!=""}[2m]))
```

Devuelve los contenedores vistos en las últimas 24 horas que no aparecen en los últimos 2 minutos.

### 5.3 Prueba

Se detuvo `nginx_landing_page` con `docker stop`. La regla pasó a Firing y llegó el correo. Nginx Proxy Manager seguía mostrando **Online**, porque ese estado no comprueba que el destino responda, y `miweb.local` devolvía 502. Tras `docker start`, la web volvió a cargar.

![Contenedor en Firing](../assets/06-contenedor-firing.png)
![Correo de aviso](../assets/06-contenedor-correo.png)
![Proxy Manager en Online](../assets/06-npm-online.png)
![Error 502](../assets/06-miweb-502.png)
![Web recuperada](../assets/06-miweb-recuperado.png)
![Consulta tras la recuperación](../assets/06-contenedor-recuperado.png)

### 5.4 Limitaciones

- Un contenedor parado más de 24 horas sale de la consulta y la alerta se cierra.
- Si se detienen Prometheus o Grafana, no hay aviso.
