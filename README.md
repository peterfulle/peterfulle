# Peter Fulle

Founder at [Neuramorphic](https://neuramorphic.ai). I work on two things: **NeuraTensor**, a model built to run on a chip, and **Kilby**, the cloud it runs on.

San Francisco · Santiago de Chile

[neuramorphic.ai](https://neuramorphic.ai) · [onkilby.com](https://onkilby.com) · [Kilby docs](https://onkilby.com/docs) · [NeuraTensor on PyPI](https://pypi.org/project/neuratensor/)

## What I'm building

**[Kilby](https://onkilby.com)** is a cloud platform for AI apps, agents and models. It runs on AWS (EKS): a Go control plane, Terraform, managed Postgres and an AI gateway with NVIDIA Nemotron models.

**[NeuraTensor](https://github.com/Neuramorphic/neuratensor)** is our own model, a spiking network joined to a state-space model. The SDK is on PyPI. We train it on NVIDIA GPUs with fused kernels we wrote, and the same model runs in integer arithmetic as an FPGA design.

## Upstream work

Running GPU pods inside user namespaces on EKS turned up a few bugs, and serving an out-of-tree model with TensorRT-LLM turned up one more. I reported what I could reproduce and sent fixes where I had one. The documentation fix in NVIDIA/k8s-device-plugin is merged.

| Project | What | Status |
| --- | --- | --- |
| [NVIDIA/k8s-device-plugin](https://github.com/NVIDIA/k8s-device-plugin) | [#2193](https://github.com/NVIDIA/k8s-device-plugin/issues/2193): `volume-mounts` fails with `hostUsers: false` | ![](https://img.shields.io/github/issues/detail/state/NVIDIA/k8s-device-plugin/2193?label=issue) |
| | [#2203](https://github.com/NVIDIA/k8s-device-plugin/pull/2203): document the limitation | ![](https://img.shields.io/github/pulls/detail/state/NVIDIA/k8s-device-plugin/2203?label=pull%20request) |
| [NVIDIA/TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | [#24103](https://github.com/NVIDIA/TensorRT-LLM/issues/24103): `trtllm-serve --custom_module_dirs` fails in the worker when the model has its own `model_type` | ![](https://img.shields.io/github/issues/detail/state/NVIDIA/TensorRT-LLM/24103?label=issue) |
| | [#24104](https://github.com/NVIDIA/TensorRT-LLM/pull/24104): import the external model provider before reading its config | ![](https://img.shields.io/github/pulls/detail/state/NVIDIA/TensorRT-LLM/24104?label=pull%20request) |
| [cncf-tags/container-device-interface](https://github.com/cncf-tags/container-device-interface) | [#379](https://github.com/cncf-tags/container-device-interface/issues/379): idmap requested on bind mounts of device nodes | ![](https://img.shields.io/github/issues/detail/state/cncf-tags/container-device-interface/379?label=issue) |
| | [#380](https://github.com/cncf-tags/container-device-interface/pull/380): skip idmap for device nodes | ![](https://img.shields.io/github/pulls/detail/state/cncf-tags/container-device-interface/380?label=pull%20request) |
| [awslabs/amazon-eks-ami](https://github.com/awslabs/amazon-eks-ami) | [#2907](https://github.com/awslabs/amazon-eks-ami/issues/2907): GPU pods with user namespaces break on the AL2023 NVIDIA AMI | ![](https://img.shields.io/github/issues/detail/state/awslabs/amazon-eks-ami/2907?label=issue) |

## Repositories

- [Neuramorphic/neuratensor](https://github.com/Neuramorphic/neuratensor): the NeuraTensor SDK.
- [Neuramorphic/kilby-nemotron-demo](https://github.com/Neuramorphic/kilby-nemotron-demo): an assistant for Kilby's documentation, running on Kilby with NVIDIA Nemotron.
- [Neuramorphic/kilby-example-node](https://github.com/Neuramorphic/kilby-example-node): a small Node.js service to try a deploy on Kilby.
- [container-device-interface](https://github.com/peterfulle/container-device-interface), [k8s-device-plugin](https://github.com/peterfulle/k8s-device-plugin) and [TensorRT-LLM](https://github.com/peterfulle/TensorRT-LLM): my forks, with the branches behind the pull requests above.

## Programs

Neuramorphic takes part in NVIDIA Inception, AWS Activate and Google for Startups.

## Stack

![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?logo=nvidia&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![FPGA](https://img.shields.io/badge/FPGA-Vitis%20HLS-B1E225)
