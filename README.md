<a href="https://zaznzuzj.github.io/technical_P/"><img src="https://raw.githubusercontent.com/zAzNzUzJ/technical_P/main/banner.svg" alt="Anuj Marudachalam, HPC engineer. Open the launch page" width="100%"></a>

<p align="center">
<a href="https://zaznzuzj.github.io/technical_P/profile.html"><img src="https://img.shields.io/badge/Profile_portfolio-Open-0b7285?style=for-the-badge" alt="Open profile portfolio"></a>
<a href="https://zaznzuzj.github.io/technical_P/anuj-m-interactive-v3.html"><img src="https://img.shields.io/badge/Interactive_data_center-Enter-5f3dc4?style=for-the-badge" alt="Enter the interactive data center"></a>
<a href="https://zaznzuzj.github.io/technical_P/resume.pdf"><img src="https://img.shields.io/badge/Resume_PDF-View-2b8a3e?style=for-the-badge" alt="View resume PDF"></a>
<a href="https://github.com/zAzNzUzJ/technical_P/raw/main/resume.pdf"><img src="https://img.shields.io/badge/Resume_PDF-Download-2b8a3e?style=for-the-badge" alt="Download resume PDF"></a>
</p>

<p align="center"><img src="https://raw.githubusercontent.com/zAzNzUzJ/technical_P/main/boot.svg" alt="Animated boot log: PS-BOSS OS, PXE, Slurm, CUDA, Prometheus" width="80%"></p>

## `$ sinfo --skills`

```text
PARTITION     STATE  NODELIST
parallel      up     MPI, OpenMP, CUDA, HIP/ROCm, OpenACC, Kokkos
scheduling    up     Slurm (fairshare, QOS), Slinky, Slurm Bridge
linux         up     Rocky, AlmaLinux, RHEL, Ubuntu, Debian, LFS
provisioning  up     PXE, DHCP, DNS, TFTP, xCAT, Proxmox, VMware
software      up     Spack, EasyBuild, Lmod, Apptainer
storage       up     Lustre, NFS, RAID
monitoring    up     Prometheus, Grafana
languages     up     C/C++, Python, Bash
```

## Hybrid scheduling: Kubernetes and Slurm on shared nodes

```mermaid
flowchart LR
  P[Kubernetes pods] --> B[Slurm Bridge] --> S[Slurm controller]
  J[sbatch jobs] --> S
  S --> N[(Shared CPU and GPU nodes)]
  N --> M[Prometheus] --> G[Grafana]
```

## `$ squeue --me`

<details>
<summary><b>PARAM Shavak 2.0</b>: supercomputing in a box</summary>
<br>
Deployed and configured 80+ systems across AI, HPC and quantum simulation variants, including OS integration, GPU drivers, storage, networking and Slurm.
</details>

<details>
<summary><b>PS-BOSS</b>: custom RHEL-compatible OS</summary>
<br>

```mermaid
flowchart LR
  A[Toolchain] --> B[Kernel] --> C[System services] --> D[KDE and XFCE] --> E[PARAM Shavak]
```

Started from Linux From Scratch. Presented as a poster at Supercomputing India 2025.
</details>

<details>
<summary><b>AI Factory with Slinky</b>: one cluster, two schedulers</summary>
<br>
Built a hybrid scheduling test environment with the Slinky Slurm Operator and Slurm Bridge.
</details>

---

<p align="center">
<a href="https://www.linkedin.com/in/anuj-ms/">LinkedIn</a> | <a href="https://github.com/zAzNzUzJ">GitHub</a> | <a href="mailto:aj.anujms@gmail.com">Email</a>
</p>
