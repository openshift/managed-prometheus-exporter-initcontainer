# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Kubernetes init container designed to populate AWS credentials and cluster information for Prometheus exporters. The container runs before the main application containers and sets up necessary configuration files by:

1. Reading cluster information from OpenShift Machine API objects
2. Extracting AWS region and cluster ID from Machine resources in the `openshift-machine-api` namespace
3. Converting AWS credentials from cloud-credential-operator format to standard AWS ini format
4. Writing configuration files to shared volumes for main containers

## Architecture

### Core Components

- **`src/init.py`**: Main Python script that performs the initialization logic
  - Connects to Kubernetes API using in-cluster configuration
  - Queries Machine objects in `openshift-machine-api` namespace using OpenShift dynamic client
  - Extracts cluster ID from `machine.openshift.io/cluster-api-cluster` label
  - Extracts AWS region from machine spec providerSpec placement
  - Transforms raw AWS credentials into standard ini format

### Key Dependencies

- **OpenShift Dynamic Client**: For accessing Machine API objects
- **Kubernetes Python Client**: For in-cluster API access
- **Machine API**: Requires access to `machine.openshift.io/v1beta1` Machine resources

## Build and Development Commands

### Building the Container
```bash
make build           # Build container image
make docker-build    # Same as above
```

### Pushing Images
```bash
make push           # Push to container registry
make docker-push    # Same as above
```

### Configuration
- Container registry: Defined in `project.mk` (defaults to quay.io)
- Image versioning: Auto-generated from git commit info
- Container engine: Auto-detected (docker/podman)

## File Outputs

The init container writes three types of files to mounted volumes:

1. **AWS Region Config** (`/secrets/aws/config.ini`): Standard AWS config format with region
2. **AWS Credentials** (`/secrets/aws/credentials.ini`): Standard AWS credentials format
3. **Cluster ID** (`/config/env/CLUSTERID`): Shell-sourceable environment variable

## Required RBAC Permissions

The ServiceAccount must have ClusterRole access to:
- `machine.openshift.io` API group
- `machines` resources
- `get` and `list` verbs
- Access to `openshift-machine-api` namespace

## Deployment Context

This init container is designed to run in OpenShift clusters where:
- Machine API is available and populated
- cloud-credential-operator provides AWS credentials
- Exporters need AWS API access with region information
- Cluster ID needs to be available to applications