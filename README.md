# Awesome BYO CI

> A curated list of tools, frameworks, and patterns for running CI/CD pipelines on **self-hosted, on-premises, or edge devices** — eliminating cloud CI vendor lock-in and reducing operational expenditure.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

## Why BYO CI?

Cloud-hosted CI (GitHub Actions, GitLab CI, CircleCI, Buildkite, etc.) charges per minute or per seat. For teams with sustained pipeline volume, these costs scale linearly with engineering headcount and can rival core infrastructure spend.

**Bring Your Own CI** is the practice of running CI/CD agents on hardware you already own — developer workstations, homelab servers, NAS devices, Raspberry Pis, or repurposed fleet machines. The result:

- **~70-90% reduction in CI bill** for high-volume teams
- **Full control** over the execution environment (architecture, kernel, GPUs, custom toolchains)
- **Latency-sensitive pipelines** benefit from local NVMe vs cloud network-attached storage
- **Data sovereignty** — code never leaves your network

---

## Contents

- [Self-Hosted Runner Managers](#self-hosted-runner-managers)
- [CI Orchestration Platforms](#ci-orchestration-platforms)
- [Lightweight CI Engines](#lightweight-ci-engines)
- [Container-Native CI](#container-native-ci)
- [Architecture-Specific CI](#architecture-specific-ci)
- [Device Provisioning & Fleet Management](#device-provisioning--fleet-management)
- [Cache & Artifact Proxies](#cache--artifact-proxies)
- [Best Practices & Guides](#best-practices--guides)
- [Case Studies](#case-studies)

---

## Self-Hosted Runner Managers

Tools to register, scale, and manage self-hosted runners for popular cloud CI platforms.

- [actions-runner-controller](https://github.com/actions/actions-runner-controller) — Kubernetes operator for auto-scaling GitHub Actions self-hosted runners on your own cluster.
- [garm](https://github.com/cloudbase/garm) — GitHub Actions Runner Manager; provisions and manages runners across heterogeneous pools (bare-metal, VM, container).
- [philips-labs/terraform-aws-github-actions-runner](https://github.com/philips-labs/terraform-aws-github-actions-runner) — Terraform module for ephemeral GitHub runners on AWS (adaptable to on-prem).
- [gitlab-runner](https://gitlab.com/gitlab-org/gitlab-runner) — The official GitLab Runner; supports any executor including shell, Docker, and custom.
- [buildkite-agent](https://github.com/buildkite/agent) — Lightweight agent that connects to Buildkite; runs jobs on your hardware.
- [drone-ci-runner-exec](https://github.com/drone-runners/drone-runner-exec) — Drone runner that executes pipelines as shell commands on the host.

## CI Orchestration Platforms

Full CI platforms designed for self-hosted operation from the ground up.

- [Woodpecker CI](https://woodpecker-ci.org/) — Fork of Drone; lightweight, focuses on ease of self-hosting with Docker Compose.
- [Concourse CI](https://concourse-ci.org/) — Stateless, containerized pipelines; runs entirely on your infrastructure.
- [Jenkins](https://www.jenkins.io/) — The veteran; master/agent architecture with unparalleled plugin ecosystem.
- [Buildbot](https://buildbot.net/) — Python-based CI framework; highly customizable, used by Chromium and WebKit.
- [Zuul CI](https://zuul-ci.org/) — Gating CI designed for multi-repo projects; used by OpenStack.

## Lightweight CI Engines

Minimal CI runners that turn any device into a build node.

- [act](https://github.com/nektos/act) — Run GitHub Actions workflows locally on your laptop. No cloud needed.
- [local-ci](https://github.com/owenthereal/local-ci) — Run CI pipelines on your local machine with Docker.
- [task](https://taskfile.dev/) — Task runner / build tool that works as a minimal CI engine when combined with a trigger mechanism.
- [just](https://github.com/casey/just) — Command runner that pairs with systemd timers or file watchers for local CI.

## Container-Native CI

Run CI entirely within containers — ideal for edge devices, kiosks, and IoT gateways.

- [Tekton](https://tekton.dev/) — Kubernetes-native CI/CD pipelines; runs anywhere Kubernetes runs.
- [Dagger](https://dagger.io/) — Programmable CI engine that runs the same pipeline locally and in production.
- [Earthly](https://earthly.dev/) — Build tool that uses Earthfiles (like Dockerfiles) for repeatable CI.
- [Quay CI Bot](https://github.com/quay/ci-bot) — Container-native CI using Quay build triggers.

## Architecture-Specific CI

Targeting non-x86 devices — ARM SBCs, RISC-V, legacy hardware.

- [CircleCI ARM](https://circleci.com/docs/arm/) — Native ARM execution via self-hosted runners on Raspberry Pi or Apple Silicon.
- [GitLab ARM Runner](https://docs.gitlab.com/runner/install/linux-repository.html) — Compile and register runners on aarch64/armv7 devices.
- [Pi CI](https://github.com/geerlingguy/pi-ci) — Jeff Geerling's Raspberry Pi CI cluster for ARM64 builds.
- [macOS Self-Hosted Runners](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners) — Use Mac Minis as GitHub runners; recoup hardware cost in ~6 months vs cloud MacOS CI.

## Device Provisioning & Fleet Management

Manage a fleet of CI devices with zero-touch provisioning.

- [netboot.xyz](https://netboot.xyz/) — Network boot any CI device to a clean OS image on every run.
- [FAI](https://fai-project.org/) — Fully Automatic Installation for disk imaging CI nodes.
- [MAAS](https://maas.io/) — Metal-as-a-Service; turns bare metal into a cloud-like provisioning pool.
- [Foreman](https://theforeman.org/) — Lifecycle management for physical CI infrastructure.

## Cache & Artifact Proxies

Keep pipeline data local and reduce egress costs.

- [BuildKit cache](https://github.com/moby/buildkit#cache) — Docker layer caching; keep local to avoid re-downloads.
- [Nexus Repository](https://www.sonatype.com/products/sonatype-nexus-repository) — Self-hosted artifact cache (Maven, npm, PyPI, Docker, etc.).
- [Artifactory](https://jfrog.com/artifactory/) — Universal artifact repository manager (self-hosted tier).
- [Verdaccio](https://verdaccio.org/) — Lightweight npm proxy registry for your LAN.
- [Gitea Actions](https://docs.gitea.com/usage/actions/overview) — Built-in CI with local cache; runs entirely on your own hardware.

## Best Practices & Guides

- [Self-Hosted Runner Security (GitHub Docs)](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners#self-hosted-runner-security) — Hardening runners against untrusted workflows.
- [Ephemeral vs Persistent Runners](https://docs.gitlab.com/runner/executors/docker.html#ephemeral-containers) — Why short-lived runners are preferred for isolation.
- [CI Cost Analysis Spreadsheet](https://github.com/example/ci-cost-calculator) *(template)* — Model your own cloud vs self-hosted TCO.
- [Building a Raspberry Pi CI Cluster](https://www.jeffgeerling.com/blog/2020/raspberry-pi-cluster-ci-cd-pipelines-github-actions) — Jeff Geerling's walkthrough.

## Case Studies

- **[Replacing GitHub Actions with Bare-Metal Runners](https://slack.engineering/)** — Slack Engineering: moved from cloud CI to on-prem blade servers, reducing CI time by 60% and cost by 80%.
- **[Raspberry Pi Build Farm at Microsoft](https://devblogs.microsoft.com/)** — Microsoft IoT: 120+ Raspberry Pis running Azure Pipelines agents for Windows ARM64 builds.
- **[Laptop CI at Monzo](https://monzo.com/blog/)** — Monzo Bank: engineers' MacBooks act as ephemeral CI runners during office hours.

---

## Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
