# Clusterpedia

This name Clusterpedia is inspired by Wikipedia. It is an encyclopedia of multi-cluster to synchronize, search for, and
simply control multi-cluster resources.

Clusterpedia can synchronize resources with multiple clusters and provide more powerful search features on the basis of
compatibility with Kubernetes OpenAPI to help you effectively get any multi-cluster resource that you are looking for in
a quick and easy way.

## Prerequisites

* [Install Helm version 3 or later](https://helm.sh/docs/intro/install/)

First, add the Clusterpedia chart repo to your local repository.

```bash
$ helm repo add clusterpedia https://clusterpedia-io.github.io/clusterpedia-helm/
$ helm repo list
NAME          	URL
clusterpedia  	https://clusterpedia-io.github.io/clusterpedia-helm/
```

With the repo added, available charts and versions can be viewed.

```bash
helm search repo clusterpedia
```

## Install

### 1. Choose storage components

The Clusterpedia chart provides two storage components such as `bitnami/postgresql` and `bitnami/mysql` to choose from
as sub-charts.

`postgresql` is the default storage component. IF you want to use MySQL, you can
add `--set postgresql.enabled=false --set mysql.enabled=true` in the subsequent installation command.

For specific configuration about storage components,
see [bitnami/postgresql](https://github.com/bitnami/charts/tree/master/bitnami/postgresql)
and [bitnami/mysql](https://github.com/bitnami/charts/tree/master/bitnami/mysql).

**You can also choose not to install any storage component, but use external components. It is already in the charts
directory, so you can directly use [values.yaml](./values.yaml)**

### 2. Choose a installation or management mode for CRDs

Clusterpedia requires proper CRD resources to be created in the retrieval environment. You can choose to manually deploy
CRDs by using YAML, or you can manage it with Helm.

#### Manage manually

```bash
kubectl apply -f https://raw.githubusercontent.com/clusterpedia-io/clusterpedia-helm/main/charts/clusterpedia/_crds/cluster.clusterpedia.io_clustersyncresources.yaml
kubectl apply -f https://raw.githubusercontent.com/clusterpedia-io/clusterpedia-helm/main/charts/clusterpedia/_crds/cluster.clusterpedia.io_pediaclusters.yaml
kubectl apply -f https://raw.githubusercontent.com/clusterpedia-io/clusterpedia-helm/main/charts/clusterpedia/_crds/policy.clusterpedia.io_clusterimportpolicies.yaml
kubectl apply -f https://raw.githubusercontent.com/clusterpedia-io/clusterpedia-helm/main/charts/clusterpedia/_crds/policy.clusterpedia.io_pediaclusterlifecycles.yaml
```

#### Install/Upgrade with Helm

Manually add `--set installCRDs=true` in the subsequent installation command.

### 3. Check if you need to create a local PV

Through the Clusterpedia chart, you can create storage components to use a local PV.

**You need to specify the node where the local PV is located through `--set persistenceMatchNode=<selected node name>`
during installation.**

If you need not create the local PV, you can use `--set persistenceMatchNode=None` to declare it explicitly.

### 4. Install Clusterpedia

After the above procedure is completed, you can run the following command to install Clusterpedia:
> If you want to specify the version, you can install the chart with the `--version` argument.

```bash
helm install clusterpedia clusterpedia/clusterpedia \
--namespace clusterpedia-system \
--create-namespace \
--set persistenceMatchNode= $LOCAL_PV_NODE \
--set installCRDs=true
```

### 5. Create Cluster Auto Import Policy —— ClusterImportPolicy

After 0.4.0, Clusterpedia provides a more friendly way to interface to multi-cloud platforms.

Users can create `ClusterImportPolicy` to automatically discover managed clusters in the multi-cloud platform and
automatically synchronize them as `PediaCluster`,
so you don't need to maintain `PediaCluster` manually based on the managed clusters.

We maintain `PediaCluster` for each multi-cloud platform in
the [Clusterpedia repository](https://github.com/clusterpedia-io/clusterpedia/tree/main/deploy/clusterimportpolicy).
ClusterImportPolicy` for each multi-cloud platform.

**People also submit ClusterImportPolicy to Clusterpedia for interfacing to other multi-cloud platforms.**

After installing Clusterpedia, you can create the appropriate `ClusterImportPolicy`,
or [create a new `ClusterImportPolicy`](https://clusterpedia.io/docs/usage/interfacing-to-multi-cloud-platforms/#new-clusterimportpolicy)
according to your needs (multi-cloud platform).

For details, please refer
to [Interfacing to Multi-Cloud Platforms](https://clusterpedia.io/docs/usage/interfacing-to-multi-cloud-platforms)

```bash
kubectl get clusterimportpolicy
```

### 6. Use a storage layer plugin (optional)

Clusterpedia can load a storage layer plugin (see [sample-storage](https://github.com/clusterpedia-io/sample-storage)) to use a storage
that is not built in, such as a database whose driver can't be included in Clusterpedia.

The plugin image must contain the plugin files in `/plugins/`. An init container copies them into the pods of
apiserver and clustersynchro-manager, and the components load them from `STORAGE_PLUGINS`.
The upstream component images are linked statically and can't load a plugin, they fail with
`fatal error: runtime: no plugin module data`. So apiserver and clustersynchro-manager must use dynamically linked
images, built from the same Clusterpedia version and builder image as the plugin, otherwise the components fail to
load it. controller-manager doesn't load the plugin and can keep the upstream image.

A storage plugin requires `storageInstallMode=external`. The components pass the storage config to the plugin as it is,
so the chart doesn't check `externalStorage.type`, the DSN and the connection fields, they are all optional and
are validated by the plugin. The storage config is generated from `externalStorage` and
`storageConfig`, the fields only known by the plugin can be added with `storageConfig.extraConfig`,
or use your own ConfigMap with `storageConfig.existingConfigMap`, which must have the key `internalstorage-config.yaml`.
The password is passed to the components as the `DB_PASSWORD` environment variable, and a DSN from a Secret as `DB_DSN`.

```yaml
storageInstallMode: external
postgresql:
  enabled: false
externalStorage:
  type: dm   # optional, passed to the plugin as it is
  host: dm8.database.svc.cluster.local
  port: 5236
  user: CLUSTERPEDIA
  password: <password>
  database: CLUSTERPEDIA
storageConfig:
  extraConfig:
    schema: CLUSTERPEDIA
storagePlugin:
  enabled: true
  name: dameng   # passed to --storage-name
  image:
    registry: <registry>
    repository: <plugin image repository>
    tag: <plugin image tag>
# dynamically linked component images, the same Clusterpedia version and builder image as the plugin
apiserver:
  image:
    registry: <registry>
    repository: <apiserver image repository>
    tag: <clusterpedia version>
clustersynchroManager:
  image:
    registry: <registry>
    repository: <clustersynchro-manager image repository>
    tag: <clusterpedia version>
```

The init containers that check or create the database only know mysql and postgres, they are not created with a
storage plugin, and `externalStorage.createDatabase` is not supported. Use `extraInitContainers` to wait for the
database if needed.

## Uninstall

If you have deployed `ClusterImportPolicy` then you need to clean up the `ClusterImportPolicy` resources first.

```bash
kubectl get clusterimportpolicy
```

Before uninstallation, you shall manually clear all `PediaCluster` resources.

```bash
kubectl get pediacluster
```

You can run the command to uninstall it after the `PediaCluster` resources are cleared.

```bash
helm -n clusterpedia-system uninstall clusterpedia
```

You need to delete the crd manually whether or not manually created.

```bash
kubectl delete -f https://raw.githubusercontent.com/clusterpedia-io/clusterpedia-helm/main/charts/clusterpedia/_crds/cluster.clusterpedia.io_clustersyncresources.yaml
kubectl delete -f https://raw.githubusercontent.com/clusterpedia-io/clusterpedia-helm/main/charts/clusterpedia/_crds/cluster.clusterpedia.io_pediaclusters.yaml
kubectl delete -f https://raw.githubusercontent.com/clusterpedia-io/clusterpedia-helm/main/charts/clusterpedia/_crds/policy.clusterpedia.io_clusterimportpolicies.yaml
kubectl delete -f https://raw.githubusercontent.com/clusterpedia-io/clusterpedia-helm/main/charts/clusterpedia/_crds/policy.clusterpedia.io_pediaclusterlifecycles.yaml
```

**Note that PVC and PV will not be deleted. You need to manually delete them.**

If you created a local PV, you need log in to the node and remove all remained data about the local PV.

```bash
# Log in to the node with Local PV
rm /var/local/clusterpedia/internalstorage/<storage type>
```

## Values

### General parameters

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| commonAnnotations | object | `{}` |  |
| commonLabels | object | `{}` |  |
| dashboard.enabled | bool | `false` |  |
| dashboard.labels | object | `{}` |  |
| global.imagePullSecrets | list | `[]` |  |
| global.imageRegistry | string | `""` |  |
| global.postgresql.auth.database | string | `"clusterpedia"` |  |
| global.postgresql.auth.password | string | `""` |  |
| global.postgresql.auth.postgresPassword | string | `"dangerous0"` |  |
| global.postgresql.auth.username | string | `""` |  |
| hookJob.image.pullPolicy | string | `"IfNotPresent"` |  |
| hookJob.image.registry | string | `"ghcr.io"` |  |
| hookJob.image.repository | string | `"cloudtty/cloudshell"` |  |
| hookJob.image.tag | string | `"v0.4.0"` |  |
| installCRDs | bool | `false` |  |
| mysql.auth.database | string | `"clusterpedia"` |  |
| mysql.auth.password | string | `""` |  |
| mysql.auth.rootPassword | string | `"dangerous0"` |  |
| mysql.auth.username | string | `""` |  |
| mysql.enabled | bool | `false` |  |
| mysql.image.pullPolicy | string | `"IfNotPresent"` |  |
| mysql.image.pullSecrets | list | `[]` |  |
| mysql.image.registry | string | `"docker.io"` |  |
| mysql.image.repository | string | `"bitnamilegacy/mysql"` |  |
| mysql.image.tag | string | `"8.0.40-debian-12-r5"` |  |
| mysql.primary.persistence.enabled | bool | `true` |  |
| mysql.primary.persistence.size | string | `"10Gi"` |  |
| networkPolicy.apiserver.from | list | `[]` | Peers of the apiserver's port 443 besides `networkPolicy.metrics.from`. For `NetworkPolicy`, entries of a `from` (`podSelector`, `namespaceSelector`, `ipBlock`); for `CiliumNetworkPolicy`, the source of an ingress rule (`fromEndpoints`, `fromEntities`, `fromCIDRSet`, ...), each entry a rule of its own. The chart sets the ports. Required while the chart installs the APIService (`apiserver.apiService.enabled`, on by default): the kube-apiserver reaches this port through it. With `NetworkPolicy`, admit it with an `ipBlock` of the addresses its traffic comes from; on Cilium that matches node addresses only when `policyCIDRMatchMode` includes `nodes`. With `CiliumNetworkPolicy`, use `fromEntities: [kube-apiserver]`; on AKS and GKE, which tunnel control-plane traffic through the nodes, Cilium suggests `fromEntities: [cluster]`. Behind a control-plane proxy such as Konnectivity, admit the proxy pods. |
| networkPolicy.enabled | bool | `false` | Create an ingress policy for the apiserver and one for the clustersynchro manager. Each admits only the peers listed for its ports below; without peers the clustersynchro manager admits nothing. |
| networkPolicy.kind | string | `"NetworkPolicy"` | `NetworkPolicy`, or `CiliumNetworkPolicy` for a cluster where Cilium does not enforce Kubernetes NetworkPolicy. Peers are written in the shape of this kind, and the render fails on a key the kind does not take as a source. |
| networkPolicy.metrics.from | list | `[]` | Peers that scrape metrics, in the same shape: port 443 of the apiserver, port 8081 of the clustersynchro manager, and its port 8080 when `clustersynchroManager.kubeStateMetrics.enabled` is set. |
| persistenceMatchNode | string | `""` |  |
| postgresql.enabled | bool | `true` |  |
| postgresql.image.pullPolicy | string | `"IfNotPresent"` |  |
| postgresql.image.pullSecrets | list | `[]` |  |
| postgresql.image.registry | string | `"docker.io"` |  |
| postgresql.image.repository | string | `"bitnamilegacy/postgresql"` |  |
| postgresql.image.tag | string | `"11.15.0"` |  |
| postgresql.primary.persistence.enabled | bool | `true` |  |
| postgresql.primary.persistence.size | string | `"10Gi"` |  |
| rbac.create | bool | `true` | Create the ClusterRole and the ClusterRoleBinding of the apiserver, the clustersynchro manager and the controller manager. Set it to false to bind their service accounts to roles of your own. |
| rbac.rules | list | all verbs on all resources, `get` on all non-resource URLs | Rules of the ClusterRole. |
| storageInstallMode | string | `"internal"` |  |

### StorageConfig

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| storageConfig.connPool.connMaxLifetime | string | `"60m"` |  |
| storageConfig.connPool.maxIdleConns | int | `5` |  |
| storageConfig.connPool.maxOpenConns | int | `40` |  |
| storageConfig.existingConfigMap | string | `""` | Name of an existing ConfigMap containing `internalstorage-config.yaml`. The chart mounts this file as-is and ignores `storageConfig.log`, `storageConfig.connPool` and `storageConfig.extraConfig`. In external mode without a plugin, the init containers still require `externalStorage.type`. The Secret also requires `externalStorage.password` in this mode unless `externalStorage.dsn` is set. In internal mode, the file must match the bundled database. |
| storageConfig.extraConfig | object | `{}` | Additional fields to append to the generated storage config, such as plugin-specific settings. |
| storageConfig.log.enabled | bool | `false` |  |
| storageConfig.log.ignoreRecordNotFoundError | bool | `false` |  |
| storageConfig.log.level | string | `"Warn"` |  |
| storageConfig.log.logger.filename | string | `"/var/log/clusterpedia/internalstorage.log"` |  |
| storageConfig.log.logger.maxbackups | int | `0` |  |
| storageConfig.log.logger.maxsize | int | `100` |  |
| storageConfig.log.slowThreshold | string | `"100ms"` |  |
| storageConfig.log.stdout | bool | `false` |  |

### ExternalStorage

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| externalStorage.createDatabase | bool | `false` |  |
| externalStorage.database | string | `""` |  |
| externalStorage.dsn | string/object | `""` | A DSN string or a Secret reference object. For a Secret, set `externalStorage.dsn.secretKeyRef.name` to the Secret name and `externalStorage.dsn.secretKeyRef.key` to the key containing the DSN. For MySQL and PostgreSQL, the DSN takes precedence over the individual connection settings. |
| externalStorage.host | string | `""` |  |
| externalStorage.password | string | `""` |  |
| externalStorage.port | string | `nil` |  |
| externalStorage.type | string | `""` | Storage backend type. For built-in storage, set this to `postgres` or `mysql`. With a plugin, this field is optional and the plugin may support other types. |
| externalStorage.user | string | `""` |  |

### StoragePlugin

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| storagePlugin.enabled | bool | `false` | Load a storage plugin. Requires `storageInstallMode=external`. |
| storagePlugin.image.digest | string | `""` | Plugin image digest (e.g. `sha256:...`). Takes precedence over the tag. |
| storagePlugin.image.pullPolicy | string | `"IfNotPresent"` | Pull policy for the plugin image. |
| storagePlugin.image.pullSecrets | list | `[]` | Names of Secrets used to pull the plugin image. |
| storagePlugin.image.registry | string | `""` | Plugin image registry. |
| storagePlugin.image.repository | string | `""` | Repository of the image containing the plugin files in `/plugins/`. |
| storagePlugin.image.tag | string | `""` | Plugin image tag. Required if no digest is set. |
| storagePlugin.name | string | `""` | Storage name registered by the plugin and passed to `--storage-name`, for example `dameng`. |
| storagePlugin.resources | object | `{}` | Resource requests and limits for the init container that copies the plugin. |

### Apiserver

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| apiserver.affinity | object | `{}` |  |
| apiserver.apiService.enabled | bool | `true` | Register the apiserver with the aggregation layer of the cluster it is installed in. Without it the apiserver is reachable only through its Service. |
| apiserver.enableSHA1Cert | bool | `false` |  |
| apiserver.extraEnv | list | `[]` | Additional environment variables for the apiserver container. |
| apiserver.extraFlags | list | `[]` |  |
| apiserver.extraInitContainers | list | `[]` | Additional init containers to run after storage initialization in the apiserver pod. |
| apiserver.extraVolumeMounts | list | `[]` | Additional volume mounts for the apiserver container. |
| apiserver.extraVolumes | list | `[]` | Additional volumes for the apiserver pod. |
| apiserver.featureGates | object | `{}` |  |
| apiserver.image.pullPolicy | string | `"IfNotPresent"` |  |
| apiserver.image.pullSecrets | list | `[]` |  |
| apiserver.image.registry | string | `"ghcr.io"` |  |
| apiserver.image.repository | string | `"clusterpedia-io/clusterpedia/apiserver"` |  |
| apiserver.image.tag | string | `"v0.9.0"` |  |
| apiserver.labels | object | `{}` |  |
| apiserver.nodeSelector | object | `{}` |  |
| apiserver.podAnnotations | object | `{}` |  |
| apiserver.podLabels | object | `{}` |  |
| apiserver.replicaCount | int | `1` |  |
| apiserver.resources | object | `{}` |  |
| apiserver.telemetry.tracing.addOtelEnv | bool | `false` |  |
| apiserver.telemetry.tracing.endpoint | string | `""` |  |
| apiserver.telemetry.tracing.samplingRatePerMillion | int | `0` |  |
| apiserver.tolerations | list | `[]` |  |

### ClustersynchroManager

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| clustersynchroManager.affinity | object | `{}` |  |
| clustersynchroManager.extraEnv | list | `[]` | Additional environment variables for the clustersynchro-manager container. |
| clustersynchroManager.extraFlags | list | `[]` |  |
| clustersynchroManager.extraInitContainers | list | `[]` | Additional init containers to run after storage initialization in the clustersynchro-manager pod. |
| clustersynchroManager.extraVolumeMounts | list | `[]` | Additional volume mounts for the clustersynchro-manager container. |
| clustersynchroManager.extraVolumes | list | `[]` | Additional volumes for the clustersynchro-manager pod. |
| clustersynchroManager.featureGates | object | `{}` |  |
| clustersynchroManager.image.pullPolicy | string | `"IfNotPresent"` |  |
| clustersynchroManager.image.pullSecrets | list | `[]` |  |
| clustersynchroManager.image.registry | string | `"ghcr.io"` |  |
| clustersynchroManager.image.repository | string | `"clusterpedia-io/clusterpedia/clustersynchro-manager"` |  |
| clustersynchroManager.image.tag | string | `"v0.9.0"` |  |
| clustersynchroManager.kubeStateMetrics.enabled | bool | `false` |  |
| clustersynchroManager.labels | object | `{}` |  |
| clustersynchroManager.leaderElect.leaseDuration | string | `"15s"` |  |
| clustersynchroManager.leaderElect.renewDeadline | string | `"10s"` |  |
| clustersynchroManager.leaderElect.resourceLock | string | `"leases"` |  |
| clustersynchroManager.leaderElect.retryPeriod | string | `"2s"` |  |
| clustersynchroManager.nodeSelector | object | `{}` |  |
| clustersynchroManager.podAnnotations | object | `{}` |  |
| clustersynchroManager.podLabels | object | `{}` |  |
| clustersynchroManager.replicaCount | int | `1` |  |
| clustersynchroManager.resources | object | `{}` |  |
| clustersynchroManager.serviceMonitor.labels | object | `{}` |  |
| clustersynchroManager.tolerations | list | `[]` |  |
| clustersynchroManager.vmrule.enabled | bool | `false` |  |
| clustersynchroManager.vmrule.labels | object | `{}` |  |
| clustersynchroManager.workerNumber | int | `5` |  |

### ControllerManager

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| controllerManager.affinity | object | `{}` |  |
| controllerManager.featureGates | object | `{}` |  |
| controllerManager.image.pullPolicy | string | `"IfNotPresent"` |  |
| controllerManager.image.pullSecrets | list | `[]` |  |
| controllerManager.image.registry | string | `"ghcr.io"` |  |
| controllerManager.image.repository | string | `"clusterpedia-io/clusterpedia/controller-manager"` |  |
| controllerManager.image.tag | string | `"v0.9.0"` |  |
| controllerManager.labels | object | `{}` |  |
| controllerManager.nodeSelector | object | `{}` |  |
| controllerManager.podAnnotations | object | `{}` |  |
| controllerManager.podLabels | object | `{}` |  |
| controllerManager.replicaCount | int | `1` |  |
| controllerManager.resources | object | `{}` |  |
| controllerManager.tolerations | list | `[]` |  |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs](https://github.com/norwoodj/helm-docs)
