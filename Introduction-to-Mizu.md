Mizu is a Kubernetes-aware network sniffer that consists of two separate programs: one program is CLI, and the other program is Agent.

![Architecture](https://i.ibb.co/HhFj6Kz/Untitled-2021-11-09-1330-white.png)

## CLI

Mizu CLI is responsible for the deployment of Mizu Agent to the Kubernetes cluster which your `kubectl`
points to. Mizu CLI also configures the Mizu Agent according to the parameters supplied through the Mizu CLI.

It can be built using the `make cli` command, which is a `Makefile` rule.

Mizu CLI is the program that's published under the [latest release](https://github.com/up9inc/mizu/releases/latest) section. The supported operating systems are Windows, macOS(darwin) and Linux (64-bit only).

Mizu CLI automatically establishes a proxy to the Mizu Agent as soon as it's deployed, so the user can effortlessly access the web UI.

Automatic deployment through a CLI program is required because a network sniffer(tapper) per node needs to be deployed.

## Agent

Mizu Agent is a Docker image that's pulled into the subject Kubernetes cluster. Mizu CLI is the software that orchestrates this deployment.
The default image of Mizu Agent is `gcr.io/up9-docker-hub/mizu/main:latest` but it can be changed to a custom image
using the `--set agent-image=<IMAGE>` CLI option, or setting `agent-image: <IMAGE>` in `~/.mizu/config.yaml`.

The repository hosts a Docker image in the root directory. A simple Docker build and push is enough to have your own
custom Mizu Agent version in Docker Hub, like below:

```bash
docker build . -t username/mizuagent:latest && docker push username/mizuagent:latest
```

Mizu Agent consists of at least two pods, and while it is a single Docker image, it actually has two main modes with two fundamental purposes:

- **Tapper:** Listens to the Linux network interface of a given Kubernetes namespace.
- **API Server:** Acts as a hub for the tappers and provide a REST API and WebSocket connections to monitor the traffic.

### Tapper

Tapper pod is the heart of Mizu. It listens to network traffic (TCP packets), dissects them. and streams them to the API server.
It listens to all active ports and tries to analyze the incoming TCP streams and identify the protocols.

Mizu currently supports these TCP-based protocols:

- HTTP 1.1
- gRPC (HTTP/2)
- AMQP
- Kafka
- Redis

Mizu aims to understand the traffic above the Transport layer in the OSI Model. It's currently only capable of
recognizing Application and Presentation layer. The UDP in the Transport layer is out-of-scope for Mizu.

In a Kubernetes cluster, there can be one or many tappers. The number of tappers scales with the number of nodes in
a given Kubernetes namespace. Nodes mean machines, so each machine needs its own network sniffer.

Tapper is an extremely parallel software thanks to the Goroutines and it's able to keep up with high traffic loads, but just like any other software, it's limited by physical resources like CPU and memory. It's not a disk intensive program.

### API Server

If the tapper is a highway, the API server is a freeway. It's the road all the other roads connect into.

The API server pod communicates with the tappers through a series of WebSocket pipelines and eventually streams
the dissected traffic into the web UI. It's essentially a web application, such that it provides a REST API, a server
for the React app (web UI) and lets you do a bunch of other things that can be done after the traffic analysis step.

#### Entries

- `GET /ws` is the WebSocket endpoint for streaming the results to the client.
- `GET /entries/:entryId` is the endpoint to fetch an individual entry.

#### Metadata

- `GET /metadata/version` returns the Mizu version.

#### Status

- `GET /status/health` health check endpoint.
- `POST /status/tapperPods` the endpoint for updating the properties of tapper pods.
- `GET /status/tappersCount` returns the number of tapper pods that are deployed.
- `GET /status/tap` returns the tapping status.
- `GET /status/auth` returns the UP9 authentication status.
- `GET /status/analyze` returns the stats of UP9 traffic upload(`--analysis` option).
- `GET /status/general` returns the general stats.
- `GET /status/recentTLSLinks` returns the recent TLS links.
- `GET /status/resolving` returns the current solving information.