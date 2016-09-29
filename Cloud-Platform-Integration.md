Ephemeral instances can be launched on any cloud platform that supports our Deployment Providers.

## Google Container Engine (GKE)

Google's Cloud Platform GKE (container engine) uses Kubernetes to manage containers cluster-wide.

In order to integrate Ephemerals with GKE, you will first need setup a new container cluster using a Google Cloud account. For more details on how to setup the cluster, refer to following [instructions](http://kubernetes.io/docs/hellonode/) from Kubernetes documentation.

Once a container cluster is ready, we need to get details about its Kubernetes host and then initialize KubernetesDeploymentHandler with Kubernetes host details.

```java
DeploymentHandler handler = new KubernetesDeploymentHandler.Builder(
                new KubernetesService.Builder()
                        .withHost(KUBERNETES_HOST)
                        .withTrustCerts(KUBERNETES_TRUSTCERTS)
                        .withUsername(KUBERNETES_USERNAME)
                        .withPassword(KUBERNETES_PASSWORD)
                        .withNamespace(KUBERNETES_NAMESPACE)
                        .build())
                .build())
```

Ephemeral instances will now be deployed to Google's Container Engine cluster.