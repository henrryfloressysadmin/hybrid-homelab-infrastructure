# 06. Alertas de recursos: disco, memoria y CPU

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
- Falta crear alertas sobre el estado de los contenedores.
