# Grafana en Kubernetes con Deployment y ReplicaSet

Despliegue de **Grafana** (plataforma de monitoreo y visualización de métricas) en un clúster local de **minikube**, usando un **Deployment** que crea y administra un **ReplicaSet** con 3 réplicas, expuesto fuera del clúster con un **Service NodePort**.

**Autor:** Daniel Díaz
**Tecnologías:** Kubernetes · minikube (driver Docker en Windows) · kubectl · Grafana 11

---

## 1. Conceptos aplicados

| Objeto | Qué hace | En este proyecto |
|---|---|---|
| **Pod** | Unidad mínima de ejecución; envuelve uno o más contenedores. Si muere, nadie lo recrea. | Cada Pod ejecuta un contenedor `grafana/grafana`. |
| **ReplicaSet** | Garantiza que siempre exista un número fijo de Pods idénticos. Si uno muere, crea otro. | Mantiene **3 Pods** con la etiqueta `app=grafana`. |
| **Deployment** | Controla ReplicaSets. Añade actualizaciones progresivas (*rolling update*), historial de versiones y *rollback*. | `grafana-deployment` crea el ReplicaSet y gestiona cambios de versión de la imagen. |
| **Service (NodePort)** | Da una IP/puerto estable y balancea el tráfico entre los Pods. | `grafana-service` expone el puerto 3000 de los Pods en el puerto **30300** del nodo. |
| **ConfigMap / Secret** | Separan la configuración y las credenciales de la imagen. | Datasource y dashboard precargados (ConfigMap) y usuario/clave admin (Secret). |

**Jerarquía:** `Deployment → ReplicaSet → Pods`. Uno no crea el ReplicaSet a mano: el Deployment lo genera y, en cada actualización de imagen, crea un **ReplicaSet nuevo** y va vaciando el anterior.

```
grafana-deployment (Deployment)
        │
        └── grafana-deployment-xxxxxxxxx (ReplicaSet, replicas=3)
                 ├── grafana-deployment-xxxxxxxxx-aaaaa (Pod)
                 ├── grafana-deployment-xxxxxxxxx-bbbbb (Pod)
                 └── grafana-deployment-xxxxxxxxx-ccccc (Pod)
                                  ▲
grafana-service (NodePort 30300) ─┘  balancea entre los 3 Pods
```

## 2. Estructura del repositorio

```
Configuraci-n-de-cluster/
├── README.md
├── images/                        # Capturas de evidencia
└── k8s/
    ├── 00-namespace.yaml          # Namespace grafana-lab
    ├── 01-grafana-secret.yaml     # Usuario y contraseña del admin
    ├── 02-grafana-configmap.yaml  # Datasource + dashboard precargados
    ├── 03-grafana-deployment.yaml # Deployment (3 réplicas, rolling update, probes)
    └── 04-grafana-service.yaml    # Service NodePort 30300
```

## 3. Requisitos

- minikube y kubectl instalados (los mismos del primer Pod con nginx).
- Docker Desktop encendido.

```powershell
minikube start
kubectl get nodes
```

## 4. Despliegue paso a paso

> Todos los comandos se ejecutan en PowerShell desde la carpeta del repositorio.

### 4.1 Aplicar los manifiestos

```powershell
kubectl apply -f k8s/
```

Como los archivos están numerados, primero se crea el Namespace y luego el resto.

### 4.2 Verificar Deployment, ReplicaSet, Pods y Service

```powershell
kubectl get all -n grafana-lab
```

![Captura 1 - kubectl get all](images/image.png)

Debe verse: `deployment.apps/grafana-deployment 3/3`, un `replicaset.apps/grafana-deployment-xxxx` con `DESIRED 3 / CURRENT 3 / READY 3`, tres Pods `Running` y el `service/grafana-service` tipo `NodePort 80:30300/TCP`.

> Los Pods tardan ~30–60 s en quedar `READY 1/1` la primera vez porque descargan la imagen.

### 4.3 Ver la relación Deployment → ReplicaSet → Pod

```powershell
kubectl describe deployment grafana-deployment -n grafana-lab
```

![Captura 2 - describe deployment](images/image-1.png)

```powershell
kubectl get rs -n grafana-lab -o wide
```

![Captura 3 - get rs](images/image-2.png)

```powershell
kubectl get pods -n grafana-lab -o wide --show-labels
```

![Captura 4 - pods con etiquetas](images/image-3.png)

En `describe deployment` aparece `NewReplicaSet: grafana-deployment-xxxx (3/3 replicas created)`.
Para confirmar quién controla al ReplicaSet:

```powershell
kubectl describe rs -n grafana-lab
```

![Captura 5 - describe rs (Controlled By)](images/image-4.png)

Buscar la línea `Controlled By: Deployment/grafana-deployment`.

## 5. Pruebas de las funcionalidades

### 5.1 Auto-recuperación (ReplicaSet)

Se borra un Pod a propósito y el ReplicaSet crea otro automáticamente para volver a 3.

```powershell
$pod = kubectl get pods -n grafana-lab -l app=grafana -o jsonpath="{.items[0].metadata.name}"
```

![Captura 6 - seleccionar pod](images/image-5.png)

```powershell
kubectl delete pod $pod -n grafana-lab
```

![Captura 7 - eliminar pod](images/image-6.png)

```powershell
kubectl get pods -n grafana-lab
```

![Captura 8 - pod recreado por el ReplicaSet](images/image-7.png)

Se ve un Pod nuevo con `AGE` de pocos segundos. Para verlo en vivo: `kubectl get pods -n grafana-lab -w` (salir con `Ctrl + C`).

### 5.2 Escalado horizontal

```powershell
kubectl scale deployment grafana-deployment --replicas=5 -n grafana-lab
```

![Captura 9 - escalar a 5](images/image-8.png)

```powershell
kubectl get deploy,rs,pods -n grafana-lab
```

![Captura 10 - 5 replicas](images/image-9.png)

El mismo ReplicaSet pasa a `DESIRED 5`. Volver a 3:

```powershell
kubectl scale deployment grafana-deployment --replicas=3 -n grafana-lab
```

![Captura 11 - volver a 3](images/image-10.png)

### 5.3 Actualización progresiva (Rolling Update)

Se cambia la versión de Grafana de `11.3.0` a `11.4.0`. El Deployment crea un **ReplicaSet nuevo** y reemplaza los Pods de uno en uno, sin dejar el servicio caído (`maxUnavailable: 0`).

```powershell
kubectl annotate deployment grafana-deployment -n grafana-lab kubernetes.io/change-cause="Version inicial grafana 11.3.0" --overwrite
```

![Captura 12 - anotar version inicial](images/image-11.png)

```powershell
kubectl set image deployment/grafana-deployment grafana=grafana/grafana:11.4.0 -n grafana-lab
```

![Captura 13 - set image 11.4.0](images/image-12.png)

```powershell
kubectl annotate deployment grafana-deployment -n grafana-lab kubernetes.io/change-cause="Actualizacion a grafana 11.4.0" --overwrite
```

![Captura 14 - anotar actualizacion](images/image-13.png)

```powershell
kubectl rollout status deployment/grafana-deployment -n grafana-lab
```

![Captura 15 - rollout status](images/image-14.png)

```powershell
kubectl get rs -n grafana-lab
```

![Captura 16 - dos ReplicaSets](images/image-15.png)

Resultado esperado: **dos ReplicaSets**, el antiguo con `0` Pods y el nuevo con `3`.

### 5.4 Historial y Rollback

```powershell
kubectl rollout history deployment/grafana-deployment -n grafana-lab
```

![Captura 17 - rollout history](images/image-16.png)

```powershell
kubectl rollout undo deployment/grafana-deployment -n grafana-lab
kubectl rollout status deployment/grafana-deployment -n grafana-lab
```

![Captura 18 - rollout undo](images/image-17.png)

```powershell
kubectl get rs -n grafana-lab
```

![Captura 19 - ReplicaSet anterior reactivado](images/image-18.png)

El Deployment reactiva el ReplicaSet antiguo (vuelve a tener 3 Pods) y el nuevo queda en 0. Así se comprueba que el Deployment guarda las versiones anteriores como ReplicaSets.

## 6. Exposición de la plataforma

### 6.1 Service NodePort

```powershell
kubectl get svc -n grafana-lab
kubectl describe svc grafana-service -n grafana-lab
```

![Captura 20 - Service NodePort y Endpoints](images/image-19.png)

En `Endpoints` aparecen las IPs de los 3 Pods: el Service balancea entre todas las réplicas.

### 6.2 Acceso desde el navegador

Con el driver Docker en Windows la IP de minikube no es accesible directamente, por eso se usa el túnel (igual que con nginx):

```powershell
minikube service grafana-service -n grafana-lab
```

> No cierres esa terminal mientras usas Grafana.

1. Se abre la pantalla de login de Grafana.

![Captura 21 - login de Grafana](images/image-20.png)

2. Ingresar con **usuario:** `admin` · **contraseña:** `Grafana2026!` (definidos en el Secret).

![Captura 22 - inicio de Grafana](images/image-21.png)

3. Ir a **Dashboards → Kubernetes Lab → Demo Deployment + ReplicaSet**: dashboard cargado automáticamente desde el ConfigMap.

![Captura 23 - dashboard provisionado](images/image-22.png)

4. Ir a **Connections → Data sources**: aparece `TestData` creado por provisioning.

![Captura 24 - datasource TestData](images/image-23.png)

### 6.3 Logs de la aplicación (opcional)

```powershell
kubectl logs deployment/grafana-deployment -n grafana-lab --tail=20
```

![Captura 25 - logs](images/image-24.png)

## 7. Usos de Grafana

Grafana es una plataforma open source para **visualizar, analizar y alertar** sobre métricas, logs y trazas provenientes de muchas fuentes de datos.

- **Monitoreo de infraestructura:** CPU, memoria, disco y red de servidores, VMs y nodos de Kubernetes (normalmente junto a Prometheus).
- **Observabilidad de aplicaciones:** tiempos de respuesta, errores y tráfico de APIs y microservicios; logs con Loki y trazas con Tempo/Jaeger.
- **Alertas:** reglas que notifican por correo, Slack, Teams o Telegram cuando una métrica supera un umbral.
- **Dashboards de negocio:** ventas, transacciones o KPIs consultando directamente MySQL, PostgreSQL, SQL Server o Google Sheets.
- **IoT y sensores:** series de tiempo de dispositivos (InfluxDB), p. ej. temperatura o consumo energético.
- **Centro de operaciones (NOC/SOC):** pantallas compartidas con el estado de todos los servicios.

**Por qué desplegarlo con Deployment + ReplicaSet:**

- **Alta disponibilidad:** con 3 réplicas, si un Pod o nodo falla el dashboard sigue disponible.
- **Auto-recuperación:** el ReplicaSet recrea Pods caídos sin intervención manual.
- **Escalabilidad:** se aumentan réplicas cuando muchos usuarios consultan dashboards.
- **Actualizaciones sin caída y rollback:** se cambia de versión de Grafana progresivamente y se puede volver atrás con un comando.

## 8. Limitaciones del laboratorio y cómo se haría en producción

- Cada réplica usa su propia base **SQLite** en un `emptyDir`: lo creado desde la interfaz no se comparte entre Pods y se pierde al reiniciarlos. Por eso el dashboard y el datasource se cargan por **provisioning** (ConfigMap) y el Service usa `sessionAffinity: ClientIP` para que el navegador siempre llegue al mismo Pod y no se cierre la sesión.
- En producción se usaría una base externa (**PostgreSQL/MySQL**) compartida por todas las réplicas, un **PersistentVolumeClaim**, un **Ingress** con HTTPS en lugar de NodePort y un Secret gestionado fuera del repositorio.

## 9. Limpieza

```powershell
kubectl delete namespace grafana-lab
```

Elimina el Namespace y todo lo que contiene (Deployment, ReplicaSets, Pods, Service, ConfigMap y Secret).
