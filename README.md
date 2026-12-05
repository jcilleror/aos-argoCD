# Despliegue continuo declarativo con Argo CD

Proyecto de Arquitecturas Orientadas a Servicios (AOS) 2026-2027. Este repositorio contiene una demostracion GitOps para desplegar dos servicios de ejemplo en Kubernetes y observar la sincronizacion, la autorreparacion y el borrado de recursos gestionados por Argo CD.

## Estructura

```text
.
├── README.md
├── argocd/
│   └── app-microservicios.yaml
├── docs/
│   ├── guia_ejercicios_clase.md
│   ├── guia_instalacion_argoCD.md
│   ├── Presentacion_ArgoCD_AOS.pdf 
│   ├── img/
│   │   └── ejercicios/
│   └── objetivos-alcance.md
└── manifests/
    ├── namespace.yaml
    ├── ms-catalogo.yaml
    ├── ms-pedidos.yaml
    └── configmap-entorno.yaml
```

Los documentos de `docs/` recogen la propuesta de objetivos y alcance, la guía de instalación del entorno y la guía paso a paso de los ejercicios prácticos en clase. Los manifiestos de `manifests/` declaran los recursos de Kubernetes; Argo CD observa esa carpeta mediante la aplicacion de `argocd/`.

## Requisitos

- Un clúster Kubernetes accesible mediante `kubectl` (local o en la nube).
- Argo CD instalado en el clúster, normalmente en el namespace `argocd`.
- Este repositorio publicado en Git y accesible desde Argo CD.

## Preparacion y despliegue

1. Publica el contenido en `https://github.com/jcilleror/aos-argoCD`. La aplicacion ya apunta a ese repositorio y a la rama `main`.
2. Si usas un fork, cambias el nombre del repositorio o despliegas desde otra rama, actualiza `repoURL` o `targetRevision` en `argocd/app-microservicios.yaml`.
3. Si el repositorio es privado, configura sus credenciales en Argo CD. No guardes tokens ni contraseñas en este repositorio.
4. Aplica la definicion de la aplicacion:

   ```bash
   kubectl apply -f argocd/app-microservicios.yaml
   ```

5. Comprueba el estado de la aplicacion y los recursos:

   ```bash
   kubectl get applications -n argocd
   kubectl get pods,services -n microservicios-aos
   ```

La aplicacion tiene sincronizacion automatica, `selfHeal` y `prune` activados. `CreateNamespace=true` permite a Argo CD crear `microservicios-aos` si aun no existe; `manifests/namespace.yaml` declara el mismo namespace para que tambien quede gestionado desde Git.

## Pruebas de la demostracion

### Consultar los servicios

En una terminal, abre un port-forward para el catalogo:

```bash
kubectl port-forward -n microservicios-aos service/ms-catalogo 8081:80
```

En otra terminal, consulta `http://localhost:8081/` con un navegador o `curl`. Para pedidos, abre otro port-forward en un puerto local distinto:

```bash
kubectl port-forward -n microservicios-aos service/ms-pedidos 8082:80
```

Consulta `http://localhost:8082/`. Las respuestas proceden de `hashicorp/http-echo` y los textos se configuran en `manifests/configmap-entorno.yaml`.

### Observar autorreparacion

En un entorno de pruebas, cambia manualmente una replica, por ejemplo:

```bash
kubectl scale deployment/ms-catalogo -n microservicios-aos --replicas=2
```

Argo CD debe detectar la diferencia y restaurar el valor declarado en Git. La reconciliacion puede tardar unos instantes.

### Observar Prune

Haz esta prueba en una rama de demostracion: quita de Git un manifiesto de recurso gestionado, confirma y publica el cambio, y observa como Argo CD elimina el recurso del clúster. Al estar `prune` activado, no uses la rama principal para una prueba si no quieres borrar recursos desplegados.

## Configuracion y limites

`manifests/configmap-entorno.yaml` contiene solo parametros no sensibles. No incluyas contraseñas, tokens ni claves privadas en Git; para pruebas que requieran secretos, usa un mecanismo de secretos adecuado y evita versionar sus valores.

Los dos servicios son endpoints HTTP de ejemplo para probar el ciclo GitOps, no implementaciones de negocio ni una plataforma de CI. Argo CD despliega las imagenes declaradas, pero no compila codigo ni construye imagenes. Sustituye `hashicorp/http-echo` por las imagenes de los servicios reales cuando esten disponibles.

## Documentacion del proyecto

- [Objetivos, alcance y organizacion](docs/objetivos-alcance.md)
- [Guia de instalacion de Argo CD y Kubernetes](docs/guia_instalacion_argoCD.md)
- [Guia de ejercicios practicos en clase](docs/guia_ejercicios_clase.md)
- [Documentacion oficial de Argo CD](https://argo-cd.readthedocs.io/)
