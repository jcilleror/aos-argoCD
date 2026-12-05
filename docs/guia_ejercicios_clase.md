# Guía de Ejercicios Prácticos en Clase: GitOps con Argo CD

Esta guía contiene el guion paso a paso de la sesión práctica de **Arquitecturas Orientadas a Servicios (AOS)** sobre despliegue continuo declarativo con **Argo CD**.

El objetivo de la sesión no es solo ejecutar un despliegue ya hecho, sino que **cada participante trabaje sobre su propio repositorio Git** realizando modificaciones declarativas, añadiendo un nuevo microservicio copiando y pegando manifiestos del guion, provocando desviaciones manuales para observar la autorreparación (`Self-Healing`) y comprobando la limpieza automática (`Prune`) y el `Rollback`.

---

## 1. Arquitectura de ejemplo y organización de la sesión

Partimos de una arquitectura ligera de microservicios en Kubernetes declarada en `manifests/` dentro del namespace `microservicios-aos`:
- **`ms-catalogo`** (`Deployment` + `Service`): microservicio HTTP de catálogo.
- **`ms-pedidos`** (`Deployment` + `Service`): microservicio HTTP de pedidos.
- **`entorno-microservicios`** (`ConfigMap`): configuración compartida inyectada como variables de entorno.
- **`ms-usuarios`** (`Deployment` + `Service`): tercer microservicio que **añadirá el alumnado durante la clase** (Ejercicio 3).

### Cronograma orientativo de la clase

| Fase | Actividad | Qué hace el alumnado | Duración aprox. |
| :--- | :--- | :--- | :---: |
| **Introducción** | Conceptos GitOps y arquitectura de Argo CD | Seguimiento de la exposición | 10 min |
| **Paso 0** | Fork del repositorio y conexión con Argo CD | Hace *fork*, actualiza `repoURL` y despliega la `Application` | 5–10 min |
| **Ejercicio 1** | Escalado declarativo de réplicas (`ms-pedidos`) | Cambia `replicas: 1` → `2` en Git y verifica en Argo CD | 5 min |
| **Ejercicio 2** | Desviación manual y autorreparación (`Self-Healing`) | Fuerza `kubectl scale` y `kubectl delete service` y observa la recuperación | 10 min |
| **Ejercicio 3** | Añadir un tercer microservicio (`ms-usuarios`) + `Prune` | Copia y pega `manifests/ms-usuarios.yaml`, lo prueba y luego lo retira de Git | 10–15 min |
| **Ejercicio 4** | Cambio de configuración sin tocar la imagen (`ConfigMap`) | Edita `configmap-entorno.yaml`, sincroniza y verifica el nuevo mensaje | 5–10 min |
| **Ejercicio 5** | Historial de versiones y `Rollback` | Vuelve a una revisión anterior desde la UI de Argo CD / Git | 5–10 min |
| **Cierre** | Conclusiones y turno de preguntas | Discusión sobre CI vs. CD, secretos y buenas prácticas | 5 min |

---

## 2. Requisitos previos (antes de empezar los ejercicios)

Antes de iniciar el Paso 0 debes haber completado la [Guía de instalación de Argo CD](./guia_instalacion_argoCD.md):
- Motor **Docker** en ejecución (*Engine running*).
- Herramientas CLI instaladas: `git`, `kubectl`, `kind` y `argocd`.
- Clúster local creado (`aos-cluster`) y **Argo CD** desplegado en el namespace `argocd`.
- Túnel abierto hacia la interfaz web en una terminal dedicada:
  ```bash
  kubectl port-forward svc/argocd-server -n argocd 8443:443
  ```
- Interfaz web abierta en `https://localhost:8443` con sesión iniciada (`admin`).
- Cuenta activa en **GitHub**.

> **Consejo durante toda la práctica:** por defecto, Argo CD consulta Git cada **3 minutos**. Tras cada `git push`, pulsa el botón **Refresh** en la barra superior de la aplicación en `https://localhost:8443` para forzar la comprobación y ver la sincronización al instante.

---

## 3. Paso 0: Preparación individual (Fork y despliegue inicial)

Como Argo CD lee los manifiestos directamente desde GitHub, cada participante debe trabajar sobre **su propio fork** para poder hacer `git push` sin interferir con el resto de la clase.

1. Abre `https://github.com/jcilleror/aos-argoCD` en GitHub y pulsa **Fork** → **Create fork** en tu cuenta.
2. Clona **tu fork** en local (sustituye `<TU_USUARIO>` por tu usuario de GitHub):
   ```bash
   git clone https://github.com/<TU_USUARIO>/aos-argoCD.git
   cd aos-argoCD
   ```
3. Abre `argocd/app-microservicios.yaml` y cambia la línea `repoURL` para que apunte a tu fork:
   ```yaml
   spec:
     project: default
     source:
       repoURL: https://github.com/<TU_USUARIO>/aos-argoCD.git
       targetRevision: main
       path: manifests
   ```
4. Aplica la definición de la `Application` en tu clúster:
   ```bash
   kubectl apply -f argocd/app-microservicios.yaml
   ```
5. Comprueba en `https://localhost:8443` que la aplicación `microservicios-aos` aparece en estado **Healthy** y **Synced** con los servicios `ms-catalogo` y `ms-pedidos`.

---

## 4. Ejercicio 1: Escalado declarativo de réplicas (`ms-pedidos`)

**Objetivo:** escalar el microservicio `ms-pedidos` de `1` a `2` réplicas exclusivamente mediante Git (sin usar `kubectl scale`) y comprobar cómo Argo CD reconcilia el clúster automáticamente.

### Pasos

1. Abre el archivo `manifests/ms-pedidos.yaml`, localiza la línea `replicas: 1` (línea 10) y cámbiala a `2`:
   ```yaml
   spec:
     replicas: 2
   ```

   ![Cambio de replicas en manifests/ms-pedidos.yaml](img/ejercicios/ej1_01_cambio_yaml.png)

2. Guarda el archivo, crea un commit y súbelo a tu repositorio en GitHub:
   ```bash
   git add manifests/ms-pedidos.yaml
   git commit -m "feat: escalar ms-pedidos a 2 replicas"
   git push origin main
   ```
3. Entra en la interfaz web de Argo CD (`https://localhost:8443` → `microservicios-aos`) y pulsa **Refresh**.
4. Observa cómo el estado se sincroniza con tu nuevo commit y aparecen **2 Pods** verdes bajo el `ReplicaSet` de `ms-pedidos`:

   ![Árbol de Argo CD con dos pods de ms-pedidos](img/ejercicios/ej1_02_argocd_2pods.png)

5. Verifica también desde la terminal que hay dos Pods de `ms-pedidos` en estado `Running`:
   ```bash
   kubectl get pods -n microservicios-aos
   ```

   ![Salida de kubectl get pods confirmando las dos réplicas](img/ejercicios/ej1_03_kubectl_pods.png)

**Qué hemos comprobado:** cualquier cambio de infraestructura o escalado queda versionado y trazado en Git (autor, fecha y mensaje de commit) y Argo CD se encarga de llevar el clúster a ese estado deseado.

---

## 5. Ejercicio 2: Desviación manual y autorreparación (`Self-Healing`)

**Objetivo:** introducir cambios manuales directamente sobre el clúster con `kubectl` (fuera de Git) y comprobar cómo la política `selfHeal: true` de Argo CD detecta la desviación (*configuration drift*) y restaura el estado declarado en Git.

> **Nota técnica importante:** si borras únicamente un Pod con `kubectl delete pod`, quien lo recrea es el propio `ReplicaSet` de Kubernetes (incluso sin Argo CD). Para demostrar de verdad el `selfHeal` de **Argo CD**, debemos alterar recursos declarados en los manifiestos de Git, como el número de réplicas de un `Deployment` o la existencia de un `Service`.

### Parte 2A: Escalado manual fuera de Git

1. Escala manualmente `ms-catalogo` a `3` réplicas desde la terminal y observa el estado del `Deployment`:
   ```bash
   kubectl scale deployment/ms-catalogo -n microservicios-aos --replicas=3
   kubectl get deployment ms-catalogo -n microservicios-aos -w
   ```
   *(Pulsa `Ctrl+C` cuando confirmes que ha vuelto a `1/1`.)*

   ![Escalado manual revertido automáticamente por Argo CD](img/ejercicios/ej2_01_selfheal_scale.png)

2. En la interfaz web de Argo CD, haz clic sobre el nodo **`ms-catalogo` (`deploy`)** y abre la pestaña **`EVENTS`**. Verás el escalado manual (`from 1 to 3`) seguido inmediatamente en el mismo minuto por la reversión automática de Argo CD (`from 3 to 1`):

   ![Eventos del Deployment ms-catalogo mostrando la autorreparación](img/ejercicios/ej2_03_argocd_events.png)

### Parte 2B: Borrado manual de un `Service`

1. Elimina el `Service` `ms-catalogo` a mano, espera unos segundos y vuelve a listar los servicios:

   **En PowerShell (Windows):**
   ```powershell
   kubectl delete service/ms-catalogo -n microservicios-aos
   Start-Sleep -Seconds 5
   kubectl get services -n microservicios-aos
   ```

   **En Linux / macOS:**
   ```bash
   kubectl delete service/ms-catalogo -n microservicios-aos
   sleep 5
   kubectl get services -n microservicios-aos
   ```

2. Comprueba que `ms-catalogo` reaparece automáticamente con un `AGE` de apenas unos segundos (frente a los minutos que lleva activo `ms-pedidos`). Kubernetes nunca recrea un `Service` borrado por sí solo: ha sido Argo CD quien lo ha restaurado desde Git.

   ![Borrado manual del Service ms-catalogo y recreación automática por Argo CD](img/ejercicios/ej2_02_selfheal_service.png)

**Qué hemos comprobado:** con `selfHeal: true`, el repositorio Git actúa como única fuente de verdad y evita desviaciones manuales no registradas en el clúster.

---

## 6. Ejercicio 3: Añadir un tercer microservicio (`ms-usuarios`) y comprobar `Prune`

**Objetivo:** ampliar la arquitectura añadiendo un nuevo microservicio desde cero copiando y pegando su manifiesto en Git, verificar su despliegue automático y su respuesta HTTP, y posteriormente retirarlo de Git para comprobar la política de limpieza automática (`prune: true`).

### Parte 3A: Añadir `ms-usuarios` al repositorio

1. Abre `manifests/configmap-entorno.yaml` y añade la clave `USUARIOS_MENSAJE` al bloque `data`:
   ```yaml
   data:
     ENTORNO: desarrollo
     CATALOGO_MENSAJE: Servicio de catalogo disponible
     PEDIDOS_MENSAJE: Servicio de pedidos disponible
     USUARIOS_MENSAJE: Servicio de usuarios disponible
   ```

2. Crea un archivo nuevo llamado `manifests/ms-usuarios.yaml` y **copia y pega** este contenido completo:
   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: ms-usuarios
     namespace: microservicios-aos
     labels:
       app.kubernetes.io/name: ms-usuarios
       app.kubernetes.io/part-of: aos-argocd
   spec:
     replicas: 1
     selector:
       matchLabels:
         app.kubernetes.io/name: ms-usuarios
     template:
       metadata:
         labels:
           app.kubernetes.io/name: ms-usuarios
           app.kubernetes.io/part-of: aos-argocd
       spec:
         automountServiceAccountToken: false
         containers:
           - name: usuarios
             image: hashicorp/http-echo:1.0.0
             imagePullPolicy: IfNotPresent
             args:
               - -listen=:5678
               - -text=$(USUARIOS_MENSAJE) | entorno=$(ENTORNO)
             envFrom:
               - configMapRef:
                   name: entorno-microservicios
             ports:
               - name: http
                 containerPort: 5678
                 protocol: TCP
             readinessProbe:
               httpGet:
                 path: /
                 port: http
               initialDelaySeconds: 2
               periodSeconds: 5
             livenessProbe:
               httpGet:
                 path: /
                 port: http
               initialDelaySeconds: 5
               periodSeconds: 10
             resources:
               requests:
                 cpu: 25m
                 memory: 32Mi
               limits:
                 cpu: 100m
                 memory: 64Mi
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: ms-usuarios
     namespace: microservicios-aos
     labels:
       app.kubernetes.io/name: ms-usuarios
       app.kubernetes.io/part-of: aos-argocd
   spec:
     type: ClusterIP
     selector:
       app.kubernetes.io/name: ms-usuarios
     ports:
       - name: http
         port: 80
         targetPort: http
         protocol: TCP
   ```

3. Sube los cambios a GitHub:
   ```bash
   git add manifests/configmap-entorno.yaml manifests/ms-usuarios.yaml
   git commit -m "feat: añadir microservicio ms-usuarios"
   git push origin main
   ```

4. Ve a la UI de Argo CD (`https://localhost:8443` → `microservicios-aos`) y pulsa **Refresh**. Comprueba que el árbol muestra ahora los **3 microservicios** (`ms-catalogo`, `ms-pedidos` y el nuevo `ms-usuarios`) en estado **Synced** y **Healthy**:

   ![Árbol de Argo CD con los tres microservicios desplegados](img/ejercicios/ej3_01_argocd_usuarios.png)

5. Abre un `port-forward` al nuevo servicio y pruébalo en el navegador en `http://localhost:8083/`:
   ```bash
   kubectl port-forward -n microservicios-aos service/ms-usuarios 8083:80
   ```
   *(Cuando veas la respuesta, pulsa `Ctrl+C` en la terminal para liberar el puerto.)*

   ![Respuesta HTTP del nuevo microservicio ms-usuarios](img/ejercicios/ej3_02_navegador_usuarios.png)

### Parte 3B: Eliminación automática (`Prune`) al retirar el manifiesto de Git

1. Elimina el archivo `manifests/ms-usuarios.yaml` de tu repositorio local, haz commit y sube el cambio:

   **En PowerShell (Windows):**
   ```powershell
   Remove-Item manifests/ms-usuarios.yaml
   git add -A
   git commit -m "chore: retirar ms-usuarios para comprobar prune"
   git push origin main
   ```

   **En Linux / macOS:**
   ```bash
   rm manifests/ms-usuarios.yaml
   git add -A
   git commit -m "chore: retirar ms-usuarios para comprobar prune"
   git push origin main
   ```

2. Pulsa **Refresh** en la UI de Argo CD y verifica en la terminal que tanto el `Deployment` como el `Service` de `ms-usuarios` han desaparecido automáticamente del clúster:
   ```bash
   kubectl get deployments,services -n microservicios-aos
   ```

   ![Terminal confirmando la eliminación automática de ms-usuarios tras el push](img/ejercicios/ej3_03_prune_terminal.png)

   ![Árbol de Argo CD tras aplicar Prune sobre ms-usuarios](img/ejercicios/ej3_03_prune_arbol.png)

**Qué hemos comprobado:** gracias a `prune: true`, cuando un recurso deja de estar declarado en Git, Argo CD lo elimina del clúster automáticamente evitando recursos huérfanos.

---

## 7. Ejercicio 4: Cambio de configuración sin tocar la imagen (`ConfigMap`)

**Objetivo:** modificar un parámetro de configuración en `manifests/configmap-entorno.yaml` (`CATALOGO_MENSAJE` o `ENTORNO`) sin cambiar la imagen del contenedor y comprobar que `ms-catalogo` refleja el nuevo texto mediante `port-forward`.

1. Abre `manifests/configmap-entorno.yaml` y modifica el valor de `CATALOGO_MENSAJE` (o `ENTORNO`) con el texto nuevo, sin modificar la imagen del contenedor en el manifiesto del `Deployment`:
   ```yaml
   data:
     CATALOGO_MENSAJE: Catalogo actualizado via GitOps sin tocar imagen
   ```

   ![Edición de CATALOGO_MENSAJE en manifests/configmap-entorno.yaml](img/ejercicios/ej4_img1.png)

2. Guarda el archivo, haz `commit` y sube el cambio al repositorio remoto ejecutando:
   ```bash
   git add manifests/configmap-entorno.yaml
   git commit -m "feat(config): actualizar mensaje de catalogo en ConfigMap"
   git push
   ```

3. Entra en la interfaz web de Argo CD (`https://localhost:8443` -> `microservicios-aos`), pulsa **Refresh** y comprueba que la aplicación sincroniza el nuevo commit y queda en **Synced** y **Healthy**:

   ![Aplicación sincronizada y saludable en Argo CD tras actualizar el ConfigMap](img/ejercicios/ej4_img2.png)

4. Dado que los Pods cargan las variables de entorno del `ConfigMap` al arrancar, reinicia el `Deployment` de `ms-catalogo` para que los nuevos Pods tomen el valor actualizado:
   ```bash
   kubectl rollout restart deployment/ms-catalogo -n microservicios-aos
   kubectl rollout status deployment/ms-catalogo -n microservicios-aos
   ```

5. Abre un `port-forward` hacia el servicio `ms-catalogo` y comprueba en el navegador (`http://127.0.0.1:8081/` o `http://localhost:8081/`) que el microservicio devuelve el nuevo mensaje:
   ```bash
   kubectl port-forward -n microservicios-aos service/ms-catalogo 8081:80
   ```

   ![Respuesta del microservicio en el navegador reflejando el nuevo mensaje del ConfigMap](img/ejercicios/ej4_img3.png)

**Qué hemos comprobado:** es posible actualizar de forma declarativa la configuración de un microservicio vía `ConfigMap` y GitOps sin reconstruir ni cambiar la imagen del contenedor.

---

## 8. Ejercicio 5: Historial de versiones y `Rollback`

**Objetivo:** revisar el historial de despliegues sincronizados en Argo CD tras varios commits consecutivos y restaurar una revisión anterior.

### Pasos

1. Abre `manifests/configmap-entorno.yaml` y modifica el valor de `ENTORNO` a `V1-ROLLBACK`:
   ```yaml
   data:
     ENTORNO: V1-ROLLBACK
   ```
   Guarda el archivo y sube este primer cambio ejecutando:
   ```bash
   git add manifests/configmap-entorno.yaml
   git commit -m "test: cambio v1 rollback"
   git push
   ```

2. Vuelve a abrir `manifests/configmap-entorno.yaml`, cambia el valor de `ENTORNO` a `V2-ROLLBACK`, guarda el archivo y sube este segundo cambio ejecutando:
   ```bash
   git add manifests/configmap-entorno.yaml
   git commit -m "test: cambio v2 rollback"
   git push
   ```

3. Entra en la aplicación `microservicios-aos` en Argo CD (`https://localhost:8443`), pulsa **Refresh** si es necesario y haz clic en **History and Rollback** para ver las revisiones desplegadas en el historial:

   ![Historial de despliegues y revisiones en Argo CD](img/ejercicios/ej5_img1.png)

4. Si haces clic sobre el enlace de una de las revisiones del historial, se abrirá en GitHub el detalle del commit correspondiente con los cambios realizados en el archivo:

   ![Detalle del commit en GitHub correspondiente a la revisión](img/ejercicios/ej5_img2.png)

5. Regresa a la pestaña de Argo CD, entra en **History and Rollback**, localiza la revisión a la que quieres volver, haz clic en su menú de tres puntos (`⋮`) y selecciona **Rollback** (confirmando la desactivación temporal de la sincronización automática cuando Argo CD lo pida):

   ![Menú de tres puntos con la opción Rollback en la revisión seleccionada](img/ejercicios/ej5_img3.png)

6. Comprueba en la vista principal de la aplicación que el estado pasa a `OutOfSync` respecto al último commit del repositorio y que `Auto sync is not enabled` tras aplicar el `Rollback`:

   ![Estado de la aplicación tras hacer Rollback en Argo CD](img/ejercicios/ej5_img4.png)

7. Haz clic en **Details** y, dentro del apartado **Sync Policy**, comprueba que **Prune Resources** y **Self Heal** están activados pero **Enable Auto-Sync** está desmarcado; marca **Enable Auto-Sync** para reactivar la sincronización automática:

   ![Apartado Sync Policy en Details para activar Enable Auto-Sync](img/ejercicios/ej5_img5.png)

**Qué hemos comprobado:** podemos revisar el historial de despliegues en Argo CD, ejecutar un `Rollback` a una revisión anterior y reactivar **Enable Auto-Sync** en **Details** -> **Sync Policy** para que la aplicación vuelva a sincronizarse automáticamente con el repositorio.

---

## 9. Limpieza del entorno al terminar la clase (opcional)

Si quieres eliminar el clúster local de pruebas al finalizar la sesión:

```bash
kind delete cluster --name aos-cluster
```
