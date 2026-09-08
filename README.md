# Intent-Driven Orchestration —  CPU Profiling Actuator

> **Reviewer note:** This repository contains the CPU-profiling actuator described in the associated paper submission.
---

## Overview

This repository introduces the **CPU-profiling actuator**, the component responsible for selecting and applying CPU configuration profiles at runtime in response to declared SLOs.

- **Location:** `plugins/cpu_profile/, pkg/planner/actuators/profiling/`

The actuator plugs into the existing Intent-Driven Orchestration (IDO) MAPE-K loop at three points:
 
| MAPE-K phase | Actuator interface operation | Role |
|---|---|---|
| Analyze | `NextState` | Given current telemetry and the set of available CPU profiles, selects the next target profile using a prediction model and filtering logic. |
| Execute | `Perform` | Applies the selected profile by updating the pod's node-affinity configuration so the workload runs under the new CPU profile. |
| Knowledge | `Effect` | Optional retraining trigger invoked by the planner periodically or on-demand to update the underlying prediction models based on new observations. |
 
CPU profiles are defined in the actuator configuration file (`plugins/cpu_profile/cpu-profile-actuator-plugin.yaml`). Each profile specifies an identifier, a CPU manager strategy, a node affinity mode, and a set of key-value pairs mapping to Kubernetes node labels.

---

## Examples
 
An example manifest demonstrating how to deploy an application including CPU profile assignment is provided at:
 
```
examples/example_deployment_cpu_profile_actuator.yaml
```
 
 This assumes the CPU profiling actuator is enabled. 

---
 

## Usage


### 1. Cluster Setup

CPU profiles represent distinct node configurations within the cluster, arising from differences in hardware, CPU manager policy, or system settings. Before deploying the actuator, nodes must be labeled in Kubernetes according to their CPU profile. Each node carries exactly one profile; multiple nodes may share the same profile.

The actuator uses these labels to enforce profile transitions at runtime through Kubernetes node-affinity rules. No modifications to the Kubernetes scheduler or core control-plane components are required.


### 2. Configuration

The actuator is configured via `plugins/cpu_profile/cpu-profile-actuator-plugin.yaml`, which defines the set of CPU profiles available in the cluster alongside standard actuator settings.

| Key | Value | Description |
|---|---|---|
| `id` | `<int>` | IDs start from 1 and must be sequential (no gaps). Lower IDs indicate more cost-effective profiles. |
| `name` | `<string>` | Optional. Used for identification purposes only. |
| `cpu_manager` | `0` | CPU manager identifier. Currently supports vanilla Kubernetes CPU manager only (value: 0). |
| `affinity` | `0` \| `1` | Node affinity mode: `1` (required) enforces hard placement constraints; `0` (preferred) allows flexible scheduling to avoid resource blocking. |
| `settings` | `{<string>: <string>}` | Key-value pairs matching Kubernetes node labels. Must be unique across all profiles to avoid conflicts. |

**Example profile definition:**
 
```yaml
{
  "id": 1,
  "name": "default",
  "cpu_manager": 0,
  "affinity": 1,
  "settings": {}
}
```

---

> **Note on prediction models:** The actuator interface operations
> `NextState`, `Perform`, and `Effect` are included in this repository.
> The workload-specific scripts implementing model training and inference
> — called by `NextState` and `Effect` — are not included in this public
> release, as they are coupled to the experimental hardware
> configuration and workload used in the evaluation. Adapting the actuator
> to a new setting requires implementing these scripts for the target
> workload and hardware profiles, following the interface contract defined
> in the codebase.


---

## About Intent-Driven Orchestration (IDO)

This actuator is designed as a plugin for the Intent-Driven Orchestration (IDO) framework. IDO implements a planner-actuator architecture realizing a MAPE-K autonomic control loop in which users declare high-level performance objectives (intents) and the orchestration stack determines the infrastructure actions required to satisfy them.

### Running the planning component

**Step 1)** Add the CRDs:

```
$ k apply -f artefacts/intents_crds_v1alpha1.yaml
```

**Step 2)** Deploy the planner (adapt configs to your environment; do not
use the default namespace):

```
$ k create ns ido
$ k apply -n ido -f artefacts/deploy/manifest.yaml
```

**Step 3)** Deploy the actuators of interest, e.g. the CPU profiling
actuator:

```
$ k apply -n ido -f plugins/cpu_profile/cpu-profile-actuator-plugin.yaml
```

These steps should be followed by setting up your default CPU profiles
(see [Configuration](#2-configuration) above).

We recommend using a service mesh (e.g. Linkerd or Istio) for robust
authentication, encryption, and monitoring across the planning framework's
subcomponents. After creating the namespace, enable auto-injection — for
Linkerd:

```
$ k annotate ns ido linkerd.io/inject=enabled
```

or for Istio:

```
$ k label namespace ido istio-injection=enabled --overwrite
```

### Internals

There are three key packages enabling the Intent-Driven Orchestration
model:

- The **framework**, which runs the continuous feedback loop monitoring
  workload resources and matching current to desired objective states.
- The **planning component**, which actively tunes resource requirements
  to bring the current state of the objectives closer to the desired
  states.
- A set of **actuators**, which enable the planner to predict the effect
  an orchestration activity will have, perform that action if required,
  and (optionally) re-calculate/re-train the underlying prediction model via the `Effect` operation.

