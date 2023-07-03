This document summarizes main and fixes changes published in stable (aka `main`) branch of this project. Ongoing work and development releases are under `develop` branch.

**NOTE**: please note the version numbering change - after 0.25.0 the next stable release is 26.0. From now on Kubeshark (fka Mizu) use will `Version.Patch` form for stable releases, and development builds are numbered `Version.Patch-devBUILDNUM`

https://github.com/kubeshark/kubeshark/wiki/CHANGELOG


# 4X.X (2023-07-04)

## Release Highlights
**Keywords**: Traffic Retention, Offline View, Release Namespace, IRSA, kube2iam, config merge

In addition to numerous bug fixes, new support for offline retained traffic viewing using AWSS3. Support for kube2iam and IRSA mechanisms. Annotations and IngressClass and more.

## Breaking Changes
- Default deployment namespace is now `default and not `kubeshark`
- Configuration attribute `selfnamespace` was changed to `releasenamespace` to comply with Helm best practices

### Additional Enhancements and Changes

- `kubeshark config -r` can now merge existing config properties into a new config structure (https://github.com/kubeshark/kubeshark/issues/1372)
- S3 helper now supports IRSA and kube2iam configurations. (https://github.com/kubeshark/kubeshark/issues/1376)
- Use Kubeshark to view an offline S3 bucket / folder (https://github.com/kubeshark/kubeshark/issues/1374)
- Support adding  annotations and setting an ingressClass (https://github.com/kubeshark/kubeshark/issues/1371)
- Changed `selfnamespace` to `releasenamespace` to comply with Helm best practices
- Changes Kubeshark's default deployment namespace to `default` with the option of setting a different deployment namespace

### Fixes
- Support for --debug / -d functionality
- https://github.com/kubeshark/kubeshark/issues/1375
- https://github.com/kubeshark/kubeshark/issues/1361

## 40.0

### changes

 - All namespaces are now tapped by default and there's no need to use the `-A` flag. The `-n` flag can be used to specify a certain namespaces.
 - Starting to use node-level persistent volumes to ensure no data loss. As a result of this change, certain changes follow:
 - Added a `PersistentVolumeClaim` that the worker DaemonSet mounts.
 - Changed the `storagelimit` option's format from `200MB` to `200Mi` for complying with Kubernetes' internal quantity parser.
 - Added `storageclass` option to set the `StorageClass` in `PersistentVolumeClaim`. Default value is `standard`.
 - The above is a breaking change: You need to run `kubeshark config -r` to regenerate the `~/.kubeshark/config.yaml` incase of an existing configuration file.

## 38.4

### changes

 - If `tap` command fails to establish a proxy/port-forward, the deployment is not canceled. So, one can re-try the proxy/port-forward with `proxy` command or establish a port-forward manually using the commands below:

```
kubectl port-forward -n kubeshark service/kubeshark-hub 8898:80
kubectl port-forward -n kubeshark service/kubeshark-front 8899:80
```

## 38.3

### fixes

- Fixed the issues in port-forward.

## 38.2

### fixes

- Fixed the `targetted` typo.
- Fixed the parsing of `--proxy-front-port` and `--proxy-hub-port` options.

### improvements

- Added a command-line option to set `ImagePullSecrets`.

## 38.1

### fixes

- The annoyingly long `file:line` section in the logs of CLI is fixed.

## 38.0

### changes

- The [kubeshark/kubeshark](https://hub.docker.com/r/kubeshark/kubeshark/tags) Docker image splitted into 3 different images to achieve
faster pulls and ease of maintenance:
  - [kubeshark/front](https://hub.docker.com/r/kubeshark/front/tags)
  - [kubeshark/hub](https://hub.docker.com/r/kubeshark/hub/tags)
  - [kubeshark/worker](https://hub.docker.com/r/kubeshark/worker/tags)
- The images were version locked to a specific tag, instead now CLI pulls the `latest` tag of all the 3 images above by default.
The tag of all images can be changed by setting `--docker-tag` option of `tap` command.
- Similar to Docker tag, the Docker registry can be changed by setting `--docker-registry` option of `tap` command now.
- The fields of Kubeshark's `config.yaml` and the CLI options are drastically changed to follow a certain convention and
to comply with the new architecture of Docker images. See the outputs of `kubeshark tap --help` and `kubeshark config` commands.
- The names of API server and tapper pods are changed to `kubeshark-hub` and `kubeshark-worker` respectively.
- A new pod named `kubeshark-front` is introduced that serves the React app (web UI).
- Kubeshark now proxies two ports instead of one. `8899` for the React app, NGINX server (`kubeshark-front` pod) and `8898` for the Hub, Go Gin server.
- The RESTful API provided by Hub is drastically different than the old API server.
- When you apply a filter, the `q` query parameter is set to your filter in the front-end. Similarly, if the `q` query parameter is present, Kubeshark uses that value as the filter.
- Migrated from Basenine database server to a PCAP-based distributed storage for storing the traffic. The encrypted/TLS traffic is also converted to a
regular TCP stream and stored as a PCAP file. We're storing raw packets for unencrypted TCP connections. Workers store the each TCP stream in a separate PCAP file. A PCAP file
can contain one or more items.
- A button with "Diskette icon" added to left-pane to download/export a merged PCAP snapshot that matching your filter.
- Exported/download PCAP snapshots can be viewed using `kubeshark tap --pcap <TAR_GZ_PATH>` command.
- A new section added to right-pane that contains various information like Node IP, port, Worker IP, port, TCP stream ID and item index.
This section enables you to download the individual PCAP file of the TCP streams and see the dissected JSON structure of each index.
- The replay functionality is re-engineered to replay the payloads of all client packets to the destination host and port by establishing a brand new
TCP connection. The older version was not really replaying the packets but rather working based on the dissection result and using `net/http` while
the new version is not HTTP specific. Also it allows you to replay N number of times and lets you set the packet delay.
- The experimental feature OAS generator (Service Catalog) is removed.
- The experimental feature Traffic Stats is removed.
- The items on the left-pane are now updated with 500 milliseconds tick rate.
- The Service Map is now automatically updated with 500 milliseconds tick rate. The refresh and restart buttons are removed.
- Kubeshark's UI starts with `timestamp >= now()` filter by default to prevent throttling.
- The filtering starts from the very beginning, it's like a scan of all the captured traffic. In the old versions
you had to do infinite scroll to up direction for fetching the results.
- We have now a better logging system in CLI program and Hub and Worker pods.
- `UTC.now()` is displayed under the left-pane.
- The version check against updates of CLI can be now disabled by setting `KUBESHARK_DISABLE_VERSION_CHECK` environment variable to a non-empty value.


## 37.0
### changes
- Mizu is now Kubeshark

## 28.0
### improvements
- added support for sniffing encrypted traffic (TLS) in the cluster (currently support OpenSSL only)
- new command "check": which should validate user has sufficient requirements to run mizu 

## 27.2
### fixes
- fixed typo in `helm` command quoted in `mizu install`

## 27.1
### improvements
- service map is enabled by default

## 27.0
### improvements
- added support for Rancher-managed kubernetes clusters
- all captured traffic entries are now associated with namespaces

## 26.0
### improvements
- multiple improvements in OAS module (*experimental*):
  - it now tracks traffic entries count
  - improves URL clustering
  - better handling urlencoded and multipart data
- upgraded to basenine 0.4.16
- UI improvements for Service Map (*experimental*)

### notable bug fixes
- fixes in request/response matching for protocol extensions
- fix in handling of `--gui-port` CLI flag

## 0.25.0
### notable bug fixes
- more fixes in the Redis protocol parser

## 0.24.0

### main features
* ARM64 support -- Mizu is now available for ARM 64bit architecture
  * Now you can run Mizu with `minikube` on your Apple M1 laptop or any other ARM-based hosts
* New command helps user verify Mizu deployment
  * Run `mizu check` to verify Mizu was deployed successfully
  * `mizu check` verifies version compatibility, resources and permissions required by Mizu
* EXPERIMENTAL: Service Map - graph of all service interactions
  * Arrow direction show client to server connection
  * Graph edge width reflects volume of traffic captured between the services
  * to enable this experimental feature use `--set service-map=true` flag

### improvements
* Mizu container images are now served from [Docker Hub](https://hub.docker.com/r/up9inc/mizu), as multi-architecture images (arm64, amd64)
* in Mizu GUI the filter query can now be applied by pressing CONTROL/COMMAND + ENTER
* try port-forwarding if http-proxy connection to Mizu API server is not available

### notable bug fixes
* Fixed HTTP/1.0 presentation which was shown as HTTP/1.1
* Fixed handling of long-living TCP connections, improves capturing gRPC and HTTP/2 traffic, and helps in service-mesh setups (istio, linkerd)


## 0.23.0
### notable bug fixes
* fixed errors in Redis protocol parser (better handling of Array and Bulk String message types)



## 0.22.0

### main features
* Service Mesh support -- mizu is now capable to tap mTLS traffic between pods connected by Istio service mesh
  * Use `--service-mesh` option to enable this feature
* New installation option - have the same Mizu functionality as long living pods in your cluster, with password protection
  * To install use `mizu install` command
  * To access use `mizu view` or `kubectl -n mizu port-forward svc/mizu-api-server`
  * To uninstall run `mizu clean`
* At first login
  * Set admin password as prompted, use it to login to mizu later on.
  * After login, user should select cluster namespaces to tap: by default all namespaces in the cluster are selected, user can select/unselect according to their needs. These settings are retained and can be modified at any time via Settings menu (cog icon on the top-right)


### improvements
* improved Mizu permissions/roles logic to support clusters with strict PodSecurityPolicy (PSP) -- see [PERMISSIONS](PERMISSIONS.md) doc for more details
 
### notable bug fixes
* mizu now works properly when API service is exposed via HTTPS url
* mizu now properly displays KAFKA message body 




## 0.21.0

### main features
* New traffic search & stream exprience
* Rich query language with full-text search capabilities on headers & body
* Distinct live-streaming vs paging/browsing modes, all with filter applied

### improvements
* GUI - source and destination IP addresses & service names for each traffic item
* GUI - Mizu health - display warning sign in top bar when not all requested pods are successfully tapped
* GUI - pod tapping status reflected in the list (ok or problem)
* Mizu telemetry - report platform type

### fixes
* Request duration and body size properly shown in GUI (instead of -1)
