# Excalidraw on K3d with UDS + Zarf

This repository is a minimal demo that deploys Excalidraw into the UDS-supported local K3d environment using UDS Core and a custom Zarf package.

Use this to demonstrate:
- How quickly UDS + Zarf can stand up a packaged app
- How to keep deployment artifacts simple and auditable
- How to run fully local

## What is in this repo

- `zarf.yaml`: Defines the custom Zarf package named `excalidraw`
- `uds-bundle.yaml`: Defines the Excalidraw add-on bundle deployed after UDS Core
- `manifests/deployment.yaml`: Kubernetes Deployment for Excalidraw
- `manifests/service.yaml`: Kubernetes Service for Excalidraw
- `manifests/uds-package.yaml`: UDS Package object with namespace-local network allow rules

## Prerequisites

Install the following tools:
- Docker Desktop (running)
- k3d
- uds CLI (which includes zarf commands through `uds zarf ...`)

On macOS, install K3d with Homebrew:

    brew install k3d

If Homebrew is not installed, install it first:

    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

Then install K3d:

    brew install k3d

Helpful checks:

    docker info
    k3d version
    uds version

`docker info` must complete successfully and `k3d version` must print a version before you run the UDS Core deployment. `kubectl` is optional because the UDS CLI includes `uds zarf tools kubectl`.

If `uds` is not installed, follow the official UDS CLI install instructions for your platform.

For the local UDS Core demo, Docker needs at least 4 CPU cores and 10 GiB of RAM available.

## 1) Create the K3d cluster and deploy UDS Core

Verify that K3d is discoverable by the same shell that runs UDS:

    k3d version

Use the UDS-provided K3d demo bundle:

    uds deploy k3d-core-demo:latest

Confirm the prompt when requested. This bundle creates the K3d cluster named `uds` and deploys a local-development UDS Core configuration that is designed for K3d. The first deployment can take 10–15 minutes while images are downloaded.

Confirm that the active context targets the expected local cluster:

    uds zarf tools kubectl config current-context
    kubectl get nodes

Expected context:

    k3d-uds

Do not continue if the context identifies a shared or production cluster.

## 2) Build your Excalidraw Zarf package

From this repository root, run:

    uds zarf package create . --confirm

This should produce a tarball similar to:

    zarf-package-excalidraw-<architecture>-0.1.0.tar.zst

Important:
- `uds-bundle.yaml` currently points to `zarf-package-excalidraw-arm64-0.1.0.tar.zst`
- If your generated filename differs (for example `amd64`), update the `path` value in `uds-bundle.yaml` to match exactly

## 3) Build the UDS bundle artifact

`uds deploy` expects a bundle tarball (or `oci://` reference), not the YAML definition file.

Create the deployable bundle artifact from this directory:

    uds create . --confirm

This produces a file similar to:

    uds-bundle-excalidraw-test-<architecture>-0.1.0.tar.zst

## 4) Deploy Excalidraw

Deploy the generated bundle tarball:

    uds deploy uds-bundle-excalidraw-test-<architecture>-0.1.0.tar.zst --confirm

This installs the local Excalidraw package into the K3d cluster that UDS Core already manages. Zarf is initialized by `k3d-core-demo`; do not run a separate `uds zarf init` step.

For day-to-day manifest iteration, rebuild the artifacts and rerun the same command. The bundle contains only Excalidraw, so it does not reinstall UDS Core.

## 5) Verify everything deployed

Check package deployment:

    uds zarf package list

Check namespace and workloads:

    kubectl get ns excalidraw
    kubectl -n excalidraw get deploy,pod,svc

Wait for readiness if needed:

    kubectl -n excalidraw rollout status deploy/excalidraw

Expected state:
- Deployment `excalidraw` is Available
- Pod is Running/Ready
- Service `excalidraw` exists on port 80

Verify that UDS Core is healthy as well:

    uds zarf tools kubectl get pods -A --no-headers | grep -Ev '(Running|Completed)'

No output means all pods are Running or Completed.

## 6) Access Excalidraw locally

Since the service type is ClusterIP, use port-forward:

    kubectl -n excalidraw port-forward svc/excalidraw 8080:80

Open:

    http://localhost:8080

You should see the Excalidraw UI.

## 7) Why these files are enough

This folder contains the minimum components needed for your goal:
- `manifests/deployment.yaml` runs the Excalidraw container
- `manifests/service.yaml` exposes it internally in-cluster
- `manifests/uds-package.yaml` applies UDS Package network policy intent
- `zarf.yaml` bundles manifests and image into a deployable package
- `uds-bundle.yaml` delivers your app into the K3d UDS Core environment

The UDS-managed `k3d-core-demo` bundle owns K3d cluster creation and UDS Core configuration. Keeping this bundle app-only avoids duplicate Core installations and prevents the KIND LoadBalancer issue.

## Common troubleshooting

1. Bundle deploy fails because tarball is missing

Cause:
- `uds-bundle.yaml` path does not match the built package filename

Fix:
- Rebuild package with `uds zarf package create . --confirm`
- Build the bundle with `uds create . --confirm`
- Deploy the produced `uds-bundle-*.tar.zst` file

2. Pods are not starting

Check:

    kubectl -n excalidraw describe pod -l app.kubernetes.io/name=excalidraw
    kubectl -n excalidraw logs deploy/excalidraw

3. Cannot open the app in browser

Check:
- Port-forward command is still running
- You are opening `http://localhost:8080`

4. Excalidraw pod is `CrashLoopBackOff` with nginx permission errors

Symptom:
- Logs show `mkdir() "/var/cache/nginx/client_temp" failed (13: Permission denied)`

Cause:
- UDS policy enforces non-root execution, and nginx needs writable runtime/cache paths

Fix:
- This repository includes the fix in `manifests/deployment.yaml` by mounting writable `emptyDir` volumes for `/var/cache/nginx`, `/var/run`, and `/tmp` and setting non-root pod security context.
- Rebuild and redeploy the Excalidraw package:

    uds zarf package create . --confirm
    uds create . --confirm
    uds deploy uds-bundle-excalidraw-test-<architecture>-0.1.0.tar.zst --packages excalidraw --confirm

- Verify rollout:

    kubectl -n excalidraw rollout status deploy/excalidraw
    kubectl -n excalidraw get pod -w

5. `namespace "excalidraw" not found` when port-forwarding

Cause:
- The Excalidraw add-on bundle did not deploy or deployment was interrupted.

Check:

    uds list
    uds zarf package list

Deploy the Excalidraw bundle again:

    uds deploy uds-bundle-excalidraw-test-<architecture>-0.1.0.tar.zst --confirm

Then verify:

    kubectl get ns excalidraw
    kubectl -n excalidraw get deploy,pod,svc

6. UDS Core did not complete or the context is not `k3d-uds`

Fix:
- Delete the local demo cluster and redeploy the supported UDS K3d bundle:

    k3d cluster delete uds
    uds deploy k3d-core-demo:latest

- Rebuild and deploy the Excalidraw bundle after Core is healthy.

## Teardown

Delete the demo cluster:

    k3d cluster delete uds

## Optional demo flow (for live presentation)

1. Show repo files and explain intent
2. Run package create command
3. Run `uds create . --confirm`
4. Run `uds deploy k3d-core-demo:latest`
5. Run the Excalidraw bundle deploy command
6. Verify pods/services
7. Port-forward and draw in Excalidraw

This gives a concise demonstration of fast, repeatable, packaged delivery with UDS + Zarf.