# Despliegue continuo declarativo con Argo CD

## Resumen

Se estudiara Argo CD como plataforma de entrega continua declarativa para servicios en Kubernetes. GitOps utiliza Git para describir y mantener el estado deseado de las aplicaciones. El proyecto observara la sincronizacion de recursos, la deteccion de desviaciones y la trazabilidad de cambios mediante una implementacion acotada y pruebas en un entorno controlado.

## Objetivo general

Desplegar y analizar una solucion basada en Argo CD para gestionar declarativamente servicios en un clúster Kubernetes.

## Objetivos especificos

- Preparar un entorno local o en la nube e instalar Argo CD.
- Definir en Git la configuracion de una arquitectura representativa de servicios mediante manifiestos, Helm o Kustomize.
- Evaluar la sincronizacion automatica, la autorreparacion (`selfHeal`), la eliminacion de recursos retirados (`prune`) y la gestion de parametros y secretos.

## Alcance y limites

El alcance incluye configurar Argo CD, definir servicios de forma declarativa y probar la sincronizacion y recuperacion ante cambios en el clúster. El repositorio proporciona dos endpoints HTTP de ejemplo para hacer reproducibles esas pruebas.

No se construira una plataforma de integracion continua, no se implementara logica de negocio para los microservicios y no se pretende sustituir Kubernetes ni validar un entorno de produccion de alta disponibilidad. Argo CD despliega imagenes ya construidas; la compilacion y publicacion de imagenes corresponden a herramientas de CI, que pueden complementar este flujo.

## Plan de validacion

- Confirmar que Argo CD detecta la aplicacion declarada en Git y que sus recursos llegan al estado sincronizado.
- Modificar un recurso desde el clúster y comprobar si `selfHeal` restablece el estado definido en Git.
- En una rama de pruebas, retirar de Git un recurso gestionado y observar el efecto de `prune`.
- Revisar como proporcionar parametros y secretos sin versionar valores sensibles en texto plano.

## Comparacion de plataformas

Jenkins es una plataforma general de automatizacion que puede ejecutar etapas de integracion y despliegue; Argo CD se especializa en reconciliar el estado de Kubernetes con lo declarado en Git. Ambos pueden complementarse: una canalizacion puede construir y publicar artefactos, mientras Argo CD aplica la configuracion declarativa.

Flux CD es otra alternativa GitOps para Kubernetes. La propuesta selecciona Argo CD para estudiar su reconciliacion y observar de forma directa el estado de las aplicaciones mediante su interfaz.

## Organizacion inicial

- **Justo Cilleros Rodriguez:** infraestructura y orquestacion; preparacion del clúster, instalacion y configuracion de Argo CD, conectividad y RBAC.
- **Julian Nieto Medina:** GitOps; preparacion de manifiestos, comprobacion de sincronizacion y autorreparacion, y redaccion de la memoria.

Ambos integrantes participan en la integracion y validacion del trabajo.

## Referencias base

1. Argo Project, [Argo CD Documentation](https://argo-cd.readthedocs.io/).
2. A. Karuppiah, *GitOps and Kubernetes: Continuous Deployment with Argo CD, Jenkins X, and Flux*, 1.ª ed., Manning Publications, 2021.
3. Cloud Native Computing Foundation, [Argo Project Overview and Architecture](https://www.cncf.io/projects/argo/).
