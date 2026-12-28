<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Peter Fulle, founder at Neuramorphic. NeuraTensor, a model built to run on a chip, and Kilby, the cloud it runs on." src="./assets/header-dark.svg" width="100%">
</picture>

<p align="center">
  <a href="https://neuramorphic.ai"><img alt="neuramorphic.ai" src="https://img.shields.io/badge/website-neuramorphic.ai-B1E225?style=for-the-badge&labelColor=000000"></a>
  <a href="https://onkilby.com"><img alt="onkilby.com" src="https://img.shields.io/badge/kilby-onkilby.com-B1E225?style=for-the-badge&labelColor=000000"></a>
  <a href="https://pypi.org/project/neuratensor/"><img alt="NeuraTensor on PyPI" src="https://img.shields.io/pypi/v/neuratensor?style=for-the-badge&label=pip%20install%20neuratensor&labelColor=000000&color=B1E225"></a>
</p>

## New: NeuraTron X

<a href="https://github.com/Neuramorphic/neuratron-x">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/neuratron-x-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/neuratron-x-light.svg">
  <img alt="NeuraTron X: linear-attention language models with integer shift-and-add gates. 23 forget-gate values, applied with one shift or one shift and one subtraction." src="./assets/neuratron-x-dark.svg" width="100%">
</picture>
</a>

Language models whose gates are integer shifts and adds. Trained this way from the first step, a 131M-parameter model stays within 0.3% validation perplexity of its floating-point twin on every seed. The paper, the code, every run log and the preregistrations are open, under Apache 2.0.

[![GitHub stars](https://img.shields.io/github/stars/Neuramorphic/neuratron-x?style=for-the-badge&logo=github&label=Star%20on%20GitHub&labelColor=000000&color=B1E225)](https://github.com/Neuramorphic/neuratron-x)

**[Code and results](https://github.com/Neuramorphic/neuratron-x)** · [Paper (PDF)](https://github.com/Neuramorphic/neuratron-x/blob/main/paper/neuratron-x.pdf)

## What I'm building

<table>
<tr>
<td width="50%" valign="top">

### Kilby

A cloud platform for AI apps, agents and models.

A Go control plane on AWS EKS, Terraform, managed Postgres and an AI gateway with NVIDIA Nemotron models.

![Go](https://img.shields.io/badge/Go-18181B?style=flat-square&logo=go&logoColor=00ADD8)
![AWS EKS](https://img.shields.io/badge/AWS_EKS-18181B?style=flat-square)
![Terraform](https://img.shields.io/badge/Terraform-18181B?style=flat-square&logo=terraform&logoColor=844FBA)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18181B?style=flat-square&logo=postgresql&logoColor=4169E1)
![NVIDIA Nemotron](https://img.shields.io/badge/NVIDIA_Nemotron-18181B?style=flat-square&logo=nvidia&logoColor=76B900)

**[onkilby.com](https://onkilby.com)** · [Docs](https://onkilby.com/docs) · [Nemotron demo](https://github.com/Neuramorphic/kilby-nemotron-demo) · [Node example](https://github.com/Neuramorphic/kilby-example-node)

</td>
<td width="50%" valign="top">

### NeuraTensor

Our own model: a spiking network joined to a state-space model.

Trained on NVIDIA GPUs with fused kernels we wrote. The same model runs in integer arithmetic as an FPGA design.

![Python](https://img.shields.io/badge/Python-18181B?style=flat-square&logo=python&logoColor=FFD43B)
![PyTorch](https://img.shields.io/badge/PyTorch-18181B?style=flat-square&logo=pytorch&logoColor=EE4C2C)
![CUDA](https://img.shields.io/badge/CUDA-18181B?style=flat-square&logo=nvidia&logoColor=76B900)
![FPGA · Vitis HLS](https://img.shields.io/badge/FPGA_%C2%B7_Vitis_HLS-18181B?style=flat-square)

```bash
pip install neuratensor
```

**[SDK on GitHub](https://github.com/Neuramorphic/neuratensor)** · [PyPI](https://pypi.org/project/neuratensor/)

</td>
</tr>
</table>

## Upstream work

Running GPU pods inside user namespaces on EKS turned up a few bugs, and serving an out-of-tree model with TensorRT-LLM turned up one more. I reported what I could reproduce and sent fixes where I had one. The documentation fix in NVIDIA/k8s-device-plugin is merged.

| Project | Problem | Fix |
|:--|:--|:-:|
| <img src="https://github.com/NVIDIA.png?size=40" width="20" alt="NVIDIA"> [NVIDIA/k8s-device-plugin](https://github.com/NVIDIA/k8s-device-plugin) | `volume-mounts` fails with `hostUsers: false`<br>[![#2193](https://img.shields.io/github/issues/detail/state/NVIDIA/k8s-device-plugin/2193?style=flat-square&label=%232193)](https://github.com/NVIDIA/k8s-device-plugin/issues/2193) | [![#2203](https://img.shields.io/github/pulls/detail/state/NVIDIA/k8s-device-plugin/2203?style=flat-square&label=%232203)](https://github.com/NVIDIA/k8s-device-plugin/pull/2203)<br><sub>document the limitation</sub> |
| <img src="https://github.com/NVIDIA.png?size=40" width="20" alt="NVIDIA"> [NVIDIA/TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | `trtllm-serve --custom_module_dirs` fails in the worker when the model has its own `model_type`<br>[![#24103](https://img.shields.io/github/issues/detail/state/NVIDIA/TensorRT-LLM/24103?style=flat-square&label=%2324103)](https://github.com/NVIDIA/TensorRT-LLM/issues/24103) | [![#24104](https://img.shields.io/github/pulls/detail/state/NVIDIA/TensorRT-LLM/24104?style=flat-square&label=%2324104)](https://github.com/NVIDIA/TensorRT-LLM/pull/24104)<br><sub>import the external model provider before reading its config</sub> |
| <img src="https://github.com/cncf-tags.png?size=40" width="20" alt="CNCF"> [cncf-tags/container-device-interface](https://github.com/cncf-tags/container-device-interface) | idmap requested on bind mounts of device nodes<br>[![#379](https://img.shields.io/github/issues/detail/state/cncf-tags/container-device-interface/379?style=flat-square&label=%23379)](https://github.com/cncf-tags/container-device-interface/issues/379) | [![#380](https://img.shields.io/github/pulls/detail/state/cncf-tags/container-device-interface/380?style=flat-square&label=%23380)](https://github.com/cncf-tags/container-device-interface/pull/380)<br><sub>skip idmap for device nodes</sub> |
| <img src="https://github.com/awslabs.png?size=40" width="20" alt="AWS Labs"> [awslabs/amazon-eks-ami](https://github.com/awslabs/amazon-eks-ami) | GPU pods with user namespaces break on the AL2023 NVIDIA AMI<br>[![#2907](https://img.shields.io/github/issues/detail/state/awslabs/amazon-eks-ami/2907?style=flat-square&label=%232907)](https://github.com/awslabs/amazon-eks-ami/issues/2907) | — |

<sub>The branches behind these pull requests live in my forks of [container-device-interface](https://github.com/peterfulle/container-device-interface), [k8s-device-plugin](https://github.com/peterfulle/k8s-device-plugin) and [TensorRT-LLM](https://github.com/peterfulle/TensorRT-LLM).</sub>

## Programs

Neuramorphic takes part in:

![NVIDIA Inception](https://img.shields.io/badge/NVIDIA-Inception-76B900?style=flat-square&logo=nvidia&logoColor=white&labelColor=18181B)
![AWS Activate](https://img.shields.io/badge/AWS-Activate-FF9900?style=flat-square&labelColor=18181B)
![Google for Startups](https://img.shields.io/badge/Google-for_Startups-4285F4?style=flat-square&logo=google&logoColor=white&labelColor=18181B)
