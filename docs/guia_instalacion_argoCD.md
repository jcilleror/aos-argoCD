# Guía de Instalación: Argo CD y Kubernetes sobre Contenedores

Esta guía recoge todos los pasos y comandos necesarios para preparar el entorno de trabajo de **Arquitecturas Orientadas a Servicios (AOS)** desplegando **Argo CD** sobre **Kubernetes** mediante **contenedores Docker** (evitando máquinas virtuales pesadas), junto con las variaciones para **KinD**, **K3s** y un clúster **Kubernetes (`k8s`)** estándar.

---

## 1. Requisitos previos y motor de contenedores

Para evitar máquinas virtuales tradicionales pesadas, el flujo recomendado parte de un motor de contenedores activo (**Docker Desktop** en Windows/macOS o **Docker Engine** en Linux).

### 1.1. Instalar y arrancar Docker
- **Windows / macOS:** instala **Docker Desktop** desde la web oficial de Docker, ábrelo y espera a que el estado del motor indique que está en ejecución (*Engine running*).
- **Linux (Ubuntu/Debian):** instala Docker Engine y comprueba el servicio:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker $USER
newgrp docker
```

Comprueba que Docker funciona:

```bash
docker version
docker info
```

---

## 2. Instalación de herramientas CLI (`kubectl`, `kind` y `argocd`)

### 2.1. En Windows (CMD y PowerShell)

1. Crea una carpeta dedicada para ejecutables CLI (por ejemplo, `C:\cli`) y descarga `kubectl` y `kind`:

```cmd
mkdir C:\cli
curl.exe -Lo C:\cli\kubectl.exe "https://dl.k8s.io/release/v1.34.1/bin/windows/amd64/kubectl.exe"
curl.exe -Lo C:\cli\kind.exe "https://kind.sigs.k8s.io/dl/v0.33.0/kind-windows-amd64"
```

2. Abre **PowerShell** (`powershell`) y descarga la última versión de la CLI de `argocd` en `C:\cli\argocd.exe`:

```powershell
$version = (Invoke-RestMethod https://api.github.com/repos/argoproj/argo-cd/releases/latest).tag_name
$url = "https://github.com/argoproj/argo-cd/releases/download/" + $version + "/argocd-windows-amd64.exe"
Invoke-WebRequest -Uri $url -OutFile "C:\cli\argocd.exe"
```

3. Añade `C:\cli` a la variable `Path` de usuario desde **PowerShell**:

```powershell
[Environment]::SetEnvironmentVariable("Path", "$env:Path;C:\cli", "User")
```

4. **Cierra la consola y abre una nueva** para que cargue el `PATH`, y verifica las versiones:

```cmd
kubectl version --client
kind version
argocd version --client
```

### 2.2. En Linux (x86_64 / amd64)

```bash
# 1. Instalar kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# 2. Instalar kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind

# 3. Instalar CLI de Argo CD
ARGOCD_VERSION=$(curl -s https://api.github.com/repos/argoproj/argo-cd/releases/latest | grep '"tag_name":' | sed -E 's/.*"([^"]+)".*/\1/')
curl -sSL -o argocd-linux-amd64 "https://github.com/argoproj/argo-cd/releases/download/${ARGOCD_VERSION}/argocd-linux-amd64"
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64

# Comprobación
kubectl version --client
kind version
argocd version --client
```

### 2.3. En macOS (con Homebrew)

```bash
brew install kubectl kind argocd
kubectl version --client
kind version
argocd version --client
```

---

## 3. Opción principal: Levantar clúster con KinD y desplegar Argo CD

**KinD** (*Kubernetes in Docker*) ejecuta nodos de Kubernetes como contenedores Docker dentro de tu motor Docker actual.

### 3.1. Crear y verificar el clúster KinD

```bash
kind create cluster --name aos-cluster
kubectl cluster-info
kubectl get nodes
```

*(Nota: si ya tienes activado el clúster Kubernetes integrado de Docker Desktop y tu contexto apunta a él, puedes usar ese mismo contexto comprobando `kubectl config current-context` y `kubectl get nodes`).*

### 3.2. Instalar Argo CD en el clúster

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=240s
kubectl get pods -n argocd
```

### 3.3. Obtener contraseña de `admin` y abrir la interfaz web

En **PowerShell** (Windows):

```powershell
$pass = [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String((kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}")))
Write-Output "Password: $pass"
kubectl port-forward svc/argocd-server -n argocd 8443:443
```

En **Linux / macOS**:

```bash
argocd admin initial-password -n argocd
kubectl port-forward svc/argocd-server -n argocd 8443:443
```

Con el `port-forward` activo, abre en el navegador `https://localhost:8443`, inicia sesión con el usuario `admin` y la contraseña obtenida.

---

## 4. Variaciones: K3s y Kubernetes (`k8s`) estándar

El despliegue de **Argo CD** (`namespace argocd` + `install.yaml`) es declarativo y funciona sobre cualquier clúster Kubernetes compatible. Lo que cambia es **cómo se levanta o conecta el clúster** y ciertos detalles de red, contexto o `kubeconfig`.

### 4.1. Variación con K3s (o K3d sobre contenedores)

**K3s** es una distribución ligera de Kubernetes pensada para entornos con pocos recursos, edge o pruebas rápidas. Si quieres ejecutarlo dentro de contenedores Docker sin crear una VM aparte, puedes usar **K3d** (`k3s` en Docker); si lo instalas directamente en un host Linux, usa el instalador oficial de K3s.

#### Opción A: K3s dentro de contenedores Docker usando `k3d`

```bash
# Instalar k3d (Linux/macOS; en Windows puede instalarse vía winget/scoop/descarga directa)
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

# Crear clúster K3s en contenedores
k3d cluster create aos-k3s
kubectl get nodes
```

**Qué cambia respecto a KinD:**
- En lugar de `kind create cluster`, usas `k3d cluster create`.
- `k3d` configura automáticamente tu `KUBECONFIG` para apuntar al nuevo clúster.
- Una vez creado el clúster, los comandos de instalación de Argo CD (`kubectl create namespace argocd`, `kubectl apply ... install.yaml` y `kubectl port-forward ...`) son los mismos.

#### Opción B: K3s nativo en host Linux

```bash
curl -sfL https://get.k3s.io | sh -
sudo kubectl get nodes
```

**Qué cambia respecto a KinD:**
- K3s escribe su archivo de configuración en `/etc/rancher/k3s/k3s.yaml`. Para usar `kubectl` sin `sudo` o sin pasar `--kubeconfig`:

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
export KUBECONFIG=~/.kube/config
kubectl get nodes
```

- A diferencia de KinD, K3s incluye de serie componentes ligeros como **Traefik** (Ingress controller) y **ServiceLB** (balanceador local para servicios `LoadBalancer`), lo que permite exponer servicios si no usas solo `kubectl port-forward`.

### 4.2. Variación con un clúster Kubernetes (`k8s`) ya aprovisionado (ej. `kubeadm`, clúster en laboratorio o nube)

Si ya dispones de un clúster **Kubernetes (`k8s`)** estándar (por ejemplo, desplegado con `kubeadm` o proporcionado en un entorno de prácticas/nube):

**Qué cambia respecto a KinD:**
1. **No ejecutas `kind create cluster`:** en su lugar, copias o configuras el `kubeconfig` válido del clúster de destino:

```bash
export KUBECONFIG=/ruta/a/tu/kubeconfig.yaml
kubectl config get-contexts
kubectl config use-context NOMBRE_DEL_CONTEXTO
kubectl cluster-info
kubectl get nodes
```

2. **Destino en la `Application` de Argo CD (`argocd/app-microservicios.yaml`):**
   - Si despliegas en el mismo clúster donde reside Argo CD, se mantiene `destination.server: https://kubernetes.default.svc`.
   - Si gestionas un clúster `k8s` remoto desde otro clúster donde está Argo CD, primero debes registrar el clúster remoto con `argocd cluster add <CONTEXTO>` y poner la URL/nombre del clúster destino en `destination.server` o `destination.name`.
3. **Acceso a la UI / servicios en `k8s`:** `kubectl port-forward` sigue funcionando en cualquier clúster `k8s` con permisos suficientes; si el clúster dispone de `Ingress` o `LoadBalancer` con IP externa, también puedes exponer `argocd-server` o tus servicios mediante `Ingress` o `NodePort` según la red del clúster.
4. **Recursos y políticas del clúster:** en un clúster `k8s` compartido o más estricto que KinD, asegúrate de tener permisos RBAC suficientes en el clúster para crear el `Namespace` `argocd`, `ClusterRole`/`ClusterRoleBinding` (necesarios para los manifiestos oficiales de Argo CD) y los recursos de `manifests/`.

---

## 5. Despliegue del repositorio de ejemplo y comprobación final

Una vez que Argo CD esté corriendo en tu clúster (`kind`, `k3s` o `k8s`), clona o haz *fork* del repositorio de microservicios, verifica que `argocd/app-microservicios.yaml` apunta a tu repositorio y rama (`main`), y aplica la aplicación:

```bash
git clone https://github.com/jcilleror/aos-argoCD.git
cd aos-argoCD
kubectl apply -f argocd/app-microservicios.yaml
kubectl get applications -n argocd
kubectl get pods,services,configmap -n microservicios-aos
```

Para comprobar uno de los microservicios de ejemplo:

```bash
kubectl port-forward -n microservicios-aos service/ms-catalogo 8081:80
```

Y abre `http://localhost:8081/` en tu navegador o consulta con `curl http://localhost:8081/`.