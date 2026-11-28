# Grafana en Kubernetes con Deployment y ReplicaSet

Despliegue de **Grafana** (plataforma de monitoreo y visualizaciÃƒÂ³n de mÃƒÂ©tricas) en un clÃƒÂºster local de **minikube**, usando un **Deployment** que crea y administra un **ReplicaSet** con 3 rÃƒÂ©plicas, expuesto fuera del clÃƒÂºster con un **Service NodePort**.

**Autor:** Daniel DÃƒÂ­az
**TecnologÃƒÂ­as:** Kubernetes Ã‚Â· minikube (driver Docker en Windows) Ã‚Â· kubectl Ã‚Â· Grafana 11

---

## 1. Conceptos aplicados

| Objeto | QuÃƒÂ© hace | En este proyecto |
|---|---|---|
| **Pod** | Unidad mÃƒÂ­nima de ejecuciÃƒÂ³n; envuelve uno o mÃƒÂ¡s contenedores. Si muere, nadie lo recrea. | Cada Pod ejecuta un contenedor `grafana/grafana`. |
| **ReplicaSet** | Garantiza que siempre exista un nÃƒÂºmero fijo de Pods idÃƒÂ©nticos. Si uno muere, crea otro. | Mantiene **3 Pods** con la etiqueta `app=grafana`. |
| **Deployment** | Controla ReplicaSets. AÃƒÂ±ade actualizaciones progresivas (*rolling update*), historial de versiones y *rollback*. | `grafana-deployment` crea el ReplicaSet y gestiona cambios de versiÃƒÂ³n de la imagen. |
| **Service (NodePort)** | Da una IP/puerto estable y balancea el trÃƒÂ¡fico entre los Pods. | `grafana-service` expone el puerto 3000 de los Pods en el puerto **30300** del nodo. |
| **ConfigMap / Secret** | Separan la configuraciÃƒÂ³n y las credenciales de la imagen. | Datasource y dashboard precargados (ConfigMap) y usuario/clave admin (Secret). |

**JerarquÃƒÂ­a:** `Deployment Ã¢â€ â€™ ReplicaSet Ã¢â€ â€™ Pods`. Uno no crea el ReplicaSet a mano: el Deployment lo genera y, en cada actualizaciÃƒÂ³n de imagen, crea un **ReplicaSet nuevo** y va vaciando el anterior.

```
grafana-deployment (Deployment)
        Ã¢â€â€š
        Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ grafana-deployment-xxxxxxxxx (ReplicaSet, replicas=3)
                 Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ grafana-deployment-xxxxxxxxx-aaaaa (Pod)
                 Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ grafana-deployment-xxxxxxxxx-bbbbb (Pod)
                 Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ grafana-deployment-xxxxxxxxx-ccccc (Pod)
                                  Ã¢â€“Â²
grafana-service (NodePort 30300) Ã¢â€â‚¬Ã¢â€Ëœ  balancea entre los 3 Pods
```

## 2. Estructura del repositorio

```
k8s-grafana-deployment/
Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ README.md
Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ k8s/
    Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ 00-namespace.yaml          # Namespace grafana-lab
    Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ 01-grafana-secret.yaml     # Usuario y contraseÃƒÂ±a del admin
    Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ 02-grafana-configmap.yaml  # Datasource + dashboard precargados
    Ã¢â€Å“Ã¢â€â‚¬Ã¢â€â‚¬ 03-grafana-deployment.yaml # Deployment (3 rÃƒÂ©plicas, rolling update, probes)
    Ã¢â€â€Ã¢â€â‚¬Ã¢â€â‚¬ 04-grafana-service.yaml    # Service NodePort 30300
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

Como los archivos estÃƒÂ¡n numerados, primero se crea el Namespace y luego el resto.

### 4.2 Verificar Deployment, ReplicaSet, Pods y Service

```powershell
kubectl get all -n grafana-lab
```
![Captura1](images/image.png)

Debe verse: `deployment.apps/grafana-deployment 3/3`, un `replicaset.apps/grafana-deployment-xxxx` con `DESIRED 3 / CURRENT 3 / READY 3`, tres Pods `Running` y el `service/grafana-service` tipo `NodePort 80:30300/TCP`.

> Los Pods tardan ~30Ã¢â‚¬â€œ60 s en quedar `READY 1/1` la primera vez porque descargan la imagen.

### 4.3 Ver la relaciÃƒÂ³n Deployment Ã¢â€ â€™ ReplicaSet Ã¢â€ â€™ Pod

```powershell
kubectl describe deployment grafana-deployment -n grafana-lab

![Captura2](images/image-1.png)

kubectl get rs -n grafana-lab -o wide

![captura3](images/image-2.png)

kubectl get pods -n grafana-lab -o wide --show-labels

![Captura4](images/image-3.png)
```

En `describe deployment` aparece `NewReplicaSet: grafana-deployment-xxxx (3/3 replicas created)`.
Para confirmar quiÃƒÂ©n controla al ReplicaSet:

```powershell
kubectl describe rs -n grafana-lab

![Captura5](images/image-4.png)
```

Buscar la lÃƒÂ­nea `Controlled By: Deployment/grafana-deployment`.

## 5. Pruebas de las funcionalidades

### 5.1 Auto-recuperaciÃƒÂ³n (ReplicaSet)

Se borra un Pod a propÃƒÂ³sito y el ReplicaSet crea otro automÃƒÂ¡ticamente para volver a 3.

```powershell
$pod = kubectl get pods -n grafana-lab -l app=grafana -o jsonpath="{.items[0].metadata.name}"

![Captura6](images/image-5.png)

kubectl delete pod $pod -n grafana-lab

![Captura7](images/image-6.png)

kubectl get pods -n grafana-lab

![Captura8](images/image-7.png)
```

Se ve un Pod nuevo con `AGE` de pocos segundos. Para verlo en vivo: `kubectl get pods -n grafana-lab -w` (salir con `Ctrl + C`).

### 5.2 Escalado horizontal 

```powershell
kubectl scale deployment grafana-deployment --replicas=5 -n grafana-lab

![Captura9](images/image-8.png)

kubectl get deploy,rs,pods -n grafana-lab

![Captura10](images/image-9.png)

```

El mismo ReplicaSet pasa a `DESIRED 5`. Volver a 3:

```powershell
kubectl scale deployment grafana-deployment --replicas=3 -n grafana-lab

![Captura11](images/image-10.png)

```

### 5.3 ActualizaciÃƒÂ³n progresiva (Rolling Update)

Se cambia la versiÃƒÂ³n de Grafana de `11.3.0` a `11.4.0`. El Deployment crea un **ReplicaSet nuevo** y reemplaza los Pods de uno en uno, sin dejar el servicio caÃƒÂ­do (`maxUnavailable: 0`).

```powershell
kubectl annotate deployment grafana-deployment -n grafana-lab kubernetes.io/change-cause="Version inicial grafana 11.3.0" --overwrite

![Captura12](images/image-11.png)

kubectl set image deployment/grafana-deployment grafana=grafana/grafana:11.4.0 -n grafana-lab

![Captira13](images/image-12.png)

kubectl annotate deployment grafana-deployment -n grafana-lab kubernetes.io/change-cause="Actualizacion a grafana 11.4.0" --overwrite

![Captuta14](images/image-13.png)

kubectl rollout status deployment/grafana-deployment -n grafana-lab

![Captura15](images/image-14.png)

kubectl get rs -n grafana-lab

![Captura16](images/image-15.png)

```

Resultado esperado: **dos ReplicaSets**, el antiguo con `0` Pods y el nuevo con `3`.

### 5.4 Historial y Rollback 

```powershell
kubectl rollout history deployment/grafana-deployment -n grafana-lab

![Captura17](images/image-16.png)

kubectl rollout undo deployment/grafana-deployment -n grafana-lab
kubectl rollout status deployment/grafana-deployment -n grafana-lab

![Captura18](images/image-17.png)

kubectl get rs -n grafana-lab

![Capura19](images/image-18.png)

```

El Deployment reactiva el ReplicaSet antiguo (vuelve a tener 3 Pods) y el nuevo queda en 0. AsÃƒÂ­ se comprueba que el Deployment guarda las versiones anteriores como ReplicaSets.

## 6. ExposiciÃƒÂ³n de la plataforma

### 6.1 Service NodePort  

```powershell
kubectl get svc -n grafana-lab
kubectl describe svc grafana-service -n grafana-lab

![Captura20](images/image-19.png)

```

En `Endpoints` aparecen las IPs de los 3 Pods: el Service balancea entre todas las rÃƒÂ©plicas.

### 6.2 Acceso desde el navegador

Con el driver Docker en Windows la IP de minikube no es accesible directamente, por eso se usa el tÃƒÂºnel (igual que con nginx):

```powershell
minikube service grafana-service -n grafana-lab
```

> No cierres esa terminal mientras usas Grafana.

1. Se abre la pantalla de login de Grafana.

![Captura21](images/image-20.png)

2. Ingresar con **usuario:** `admin` Ã‚Â· **contraseÃƒÂ±a:** `Grafana2026!` (definidos en el Secret).

![Captura22](images/image-21.png)

3. Ir a **Dashboards Ã¢â€ â€™ Kubernetes Lab Ã¢â€ â€™ Demo Deployment + ReplicaSet**: dashboard cargado automÃƒÂ¡ticamente desde el ConfigMap.

![Captura23](images/image-22.png)

4. Ir a **Connections Ã¢â€ â€™ Data sources**: aparece `TestData` creado por provisioning.

![Captura24](images/image-23.png)

### 6.3 Logs de la aplicaciÃƒÂ³n (opcional)

```powershell
kubectl logs deployment/grafana-deployment -n grafana-lab --tail=20

![Captura25](images/image-24.png)

```

## 7. Usos de Grafana

Grafana es una plataforma open source para **visualizar, analizar y alertar** sobre mÃƒÂ©tricas, logs y trazas provenientes de muchas fuentes de datos.

- **Monitoreo de infraestructura:** CPU, memoria, disco y red de servidores, VMs y nodos de Kubernetes (normalmente junto a Prometheus).
- **Observabilidad de aplicaciones:** tiempos de respuesta, errores y trÃƒÂ¡fico de APIs y microservicios; logs con Loki y trazas con Tempo/Jaeger.
- **Alertas:** reglas que notifican por correo, Slack, Teams o Telegram cuando una mÃƒÂ©trica supera un umbral.
- **Dashboards de negocio:** ventas, transacciones o KPIs consultando directamente MySQL, PostgreSQL, SQL Server o Google Sheets.
- **IoT y sensores:** series de tiempo de dispositivos (InfluxDB), p. ej. temperatura o consumo energÃƒÂ©tico.
- **Centro de operaciones (NOC/SOC):** pantallas compartidas con el estado de todos los servicios.

**Por quÃƒÂ© desplegarlo con Deployment + ReplicaSet:**

- **Alta disponibilidad:** con 3 rÃƒÂ©plicas, si un Pod o nodo falla el dashboard sigue disponible.
- **Auto-recuperaciÃƒÂ³n:** el ReplicaSet recrea Pods caÃƒÂ­dos sin intervenciÃƒÂ³n manual.
- **Escalabilidad:** se aumentan rÃƒÂ©plicas cuando muchos usuarios consultan dashboards.
- **Actualizaciones sin caÃƒÂ­da y rollback:** se cambia de versiÃƒÂ³n de Grafana progresivamente y se puede volver atrÃƒÂ¡s con un comando.

## 8. Limitaciones del laboratorio y cÃƒÂ³mo se harÃƒÂ­a en producciÃƒÂ³n

- Cada rÃƒÂ©plica usa su propia base **SQLite** en un `emptyDir`: lo creado desde la interfaz no se comparte entre Pods y se pierde al reiniciarlos. Por eso el dashboard y el datasource se cargan por **provisioning** (ConfigMap) y el Service usa `sessionAffinity: ClientIP` para que el navegador siempre llegue al mismo Pod y no se cierre la sesiÃƒÂ³n.
- En producciÃƒÂ³n se usarÃƒÂ­a una base externa (**PostgreSQL/MySQL**) compartida por todas las rÃƒÂ©plicas, un **PersistentVolumeClaim**, un **Ingress** con HTTPS en lugar de NodePort y un Secret gestionado fuera del repositorio.

## 9. Limpieza

```powershell
kubectl delete namespace grafana-lab
```

Elimina el Namespace y todo lo que contiene (Deployment, ReplicaSets, Pods, Service, ConfigMap y Secret).
