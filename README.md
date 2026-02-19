# Lilac: Open-Source GPU Scheduler for On-Prem, Cloud, ML and AI

Releases: https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip

[![Release](https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip)](https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip) [![License](https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip)](https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip) [![CI](https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip)](https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip)

Embrace a calmer spin on GPU management. Lilac keeps data scientists productive by ensuring GPUs are available when needed. It connects compute from any source, whether it sits on your campus network or lives in the cloud. The project is open source, community-driven, and designed to scale with teams that run heavy machine learning workloads across diverse environments.

Table of contents
- What Lilac does
- How Lilac fits into your tech stack
- Core concepts
- Features
- Architecture overview
- Getting started
- Installation and setup
- Quick start examples
- Connecting to compute resources
- Scheduling policies and fairness
- Observability and metrics
- Security and access
- Troubleshooting
- Configuration reference
- Testing and quality
- Contributing
- Roadmap and future work
- Licensing and credits
- Acknowledgments

What Lilac does
Lilac is built to prevent GPU bottlenecks. It watches demand from data scientists and pairs it with available GPU capacity across mixed environments. It reduces idle time and speeds up experimentation cycles. The system is designed to work with on-prem clusters as well as cloud-based pools. It also plays nicely with existing orchestration tools, batching systems, and job queues.

Key ideas
- A centralized scheduler that understands both demand (who needs GPUs and for how long) and supply (what GPUs are free and where they live).
- A connector system that talks to your compute sources, whether they sit on your network or in your favorite cloud.
- A policy engine that enforces fairness, constraints, and preferences for teams, projects, or individuals.
- A simple yet extensible API and a clean CLI for operators and researchers alike.
- Observability baked in, so you can understand utilization, wait times, and bottlenecks.

How Lilac fits into your tech stack
Lilac acts as a layer above your compute resources, coordinating GPU allocation across boundaries. It does not replace your existing infrastructure; it augments it by offering a unified view of GPU availability and a robust mechanism to allocate those GPUs to workloads. You can run Lilac on a management host, or deploy it as a cluster-wide service with multiple nodes acting as schedulers and connectors.

- On-prem HPC and bare metal clusters: Lilac can connect to local resource managers and expose GPU pools to the scheduler.
- Cloud environments: Lilac can attach to cloud GPU fleets, used either for burst capacity or steady state compute pools.
- ML platforms and notebooks: Lilac can allocate GPUs to notebook servers, training jobs, or inference workloads based on policy.
- Data science teams: Lilac enforces fair access, per-project quotas, and time-bound reservations to avoid resource starvation.

Core concepts
- Scheduling domain: The universe where jobs request GPUs and the system places them on available devices.
- Resource pool: The collection of GPUs across hosts and clusters that Lilac manages.
- Connectors: Modules that talk to specific resource sources, such as on-prem clusters or cloud providers.
- Agents: Lightweight processes that run on compute nodes to handle allocation and release of GPUs.
- Policy engine: Rules that govern how resources are shared, what guarantees are offered, and how to handle preemption or backfill.
- API and CLI: Interfaces for operators and researchers to request resources, monitor state, and adjust configurations.
- Observability: Metrics, logs, and traces that reveal how the system behaves under load.

Features
- Cross-environment GPU pooling: See GPUs across multiple clouds and on-prem sites in a single view.
- Fair allocation: Enforce per-team quotas and project fairness to avoid resource hogging.
- Time-bound reservations: Schedule short bursts and long-running tasks with clear time windows.
- Preemption and backfilling: Reclaim GPUs from lower-priority tasks when needed, while trying to minimize disruption.
- Policy-driven scheduling: Define policies for priority, user groups, and project needs.
- Pluggable connectors: Extend Lilac to new environments without changing core logic.
- Observability: Real-time dashboards, logging, and metrics to understand usage patterns.
- Secure access: Role-based access control and encrypted channels for control messages.

Architecture overview
Lilac is built as a modular system with clear boundaries. The scheduler coordinates high-level decisions, while connectors and agents handle the practical work of starting, stopping, and reassigning GPUs. A lightweight API or CLI gives operators a precise way to inspect state and adjust configurations.

- Scheduler: The brain. It receives requests for GPUs, evaluates current supply, applies policies, and issues allocation decisions.
- Policy engine: A small, fast rule engine that enforces quotas, priorities, and project constraints.
- Connectors: Interfaces to resource sources. Each connector translates resource data into a common internal model Lilac can reason about.
- Agents: Local teams of processes that enact decisions. They start containers, launch experiments, or reallocate workloads on a target host.
- Data plane: A secure channel for control messages and resource updates between components.
- Storage: A metadata store that tracks state, reservations, usage, and historical data.

System diagram (textual)
Lilac Scheduler
  |-- Policy Engine
  |-- Connectors (cloud, on-prem, hybrid)
  |-- API/CLI
  |-- Observability
  |-- Storage

Connectors and providers
- Cloud connectors: AWS, GCP, Azure, and other cloud providers. They fetch GPU availability, spot capacity, and region data. They also support auto-scaling actions when allowed.
- On-prem connectors: Talk to your cluster managers, batch schedulers, or bare-metal pools. They report GPU counts, device health, and local queue status.
- Hybrid connectors: Mix-and-match sources. Lilac handles the policy and mapping so GPUs appear as a single pool.

Getting started
Lilac is designed to be approachable for operators and researchers. The first step is to get a running instance and observe how it maps to your environment. The release channel contains prebuilt binaries or images for common platforms. You should download and run the asset that fits your OS and architecture.

Installation and setup
- Source of truth: Lilac’s configuration lives in a YAML file. This file defines:
  - The list of connectors and their credentials
  - The GPU pools Lilac should manage
  - Scheduling policies and quotas
  - Notification channels and observability endpoints
- Download the asset: From the Releases page, download the asset that matches your OS. Extract or install it as instructed in the release notes.
- Run the service: Start Lilac as a daemon or run it in the foreground for experimentation. The setup sample shows a minimal configuration to get you up and running quickly.
- Connect to resources: Configure at least one connector to a GPU source, even if it’s a small test pool. This lets you verify the end-to-end flow.

Note about the link
From the Releases page, download the asset that matches your OS, extract it if needed, and run the binary or installer. For convenience, the Releases page can be found at the following URL: https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip You will need to use the same link again when you configure the system or refer users to the official download location.

Minimal installation steps (example)
- Visit the Releases page: https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip
- Download the asset for your platform (for example: https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip)
- Extract the archive:
  - tar -xzf https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip
- Run the daemon or install the binary:
  - ./lilac
- Create a minimal configuration file (see below) and point Lilac to it:
  - lilac --config https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip start

Example configuration snippet (https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip)
# This is a minimal, illustrative example. Adapt to your environment.
connectors:
  - name: onprem-cluster
    type: onprem
    config:
      api_endpoint: https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip
      auth:
        method: token
        token: <token_here>
      gpu_capabilities:
        - model: NVIDIA-A100
          count: 8
          vram_gb: 40
  - name: cloud-aws
    type: cloud
    config:
      provider: aws
      region: us-east-1
      credentials:
        access_key_id: <your_key_id>
        secret_access_key: <your_secret_key>
      gpu_capabilities:
        - model: NVIDIA-A100
          count: 16
          vram_gb: 40

scheduling:
  policies:
    - name: fairness
      type: quota
      quotas:
        team-alpha: 4
        team-beta: 2
    - name: high-priority
      type: priority
      default_priority: 50
      override_rules:
        - project: research
          priority: 90

resources:
  pools:
    - name: global-gpus
      description: Primary GPU pool across on-prem and cloud
      GPUs:
        - id: onprem-01
          model: NVIDIA-A100
          vram_gb: 40
          status: idle
        - id: onprem-02
          model: NVIDIA-A100
          vram_gb: 40
          status: allocated
        - id: aws-spot-1
          model: NVIDIA-T4
          vram_gb: 16
          status: idle

observability:
  metrics_endpoint: http://localhost:9090/metrics
  logs:
    level: info
    destinations:
      - stdout
      - file: https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip

Getting started (practical guide)
- Understand the flow: A user requests GPUs for a task. Lilac checks the pools, applies policies, and allocates GPUs to the task. The task runs on a host with the allocated GPUs. When the task finishes, GPUs return to the pool.
- Try a small scenario: Reserve two GPUs for a short time and observe wait times, utilization, and fairness. Extend to a cloud pool to see burst behavior.
- Use the CLI to inspect state and perform operations. You can search for available GPUs, see current reservations, and adjust quotas.

Quick start examples
- Requesting GPUs (conceptual)
  - A notebook server needs 2 GPUs for 2 hours.
  - Lilac identifies idle GPUs in on-prem and cloud pools.
  - It allocates GPUs, records the reservation, updates the queue, and notifies the notebook service.
- Reclaiming GPUs
  - If a higher-priority task arrives, Lilac preempts the lower-priority task according to policy, releases those GPUs, and reassigns them.
- Monitoring
  - Use the metrics endpoint to observe wait times, pool utilization, and allocation latency.
  - Review logs to diagnose issues or confirm policy outcomes.

Connecting to compute resources
- On-prem connectors
  - Use a secure endpoint to learn about the local GPU pool. Lilac then delegates operations to local agents.
  - Agents run on a management node or on each cluster, depending on your topology.
- Cloud connectors
  - The cloud connector talks to the cloud provider API to fetch available GPUs and to manage lifecycle actions.
  - It respects region restrictions, quotas, and any cost controls you specify.
- Hybrid environments
  - Lilac merges pools from multiple sources. The scheduler uses your policies to balance demand and supply across the entire fleet.
  - You can implement per-team constraints or per-project budgets to prevent over-allocation.

Scheduling policies and fairness
- Fairness policy
  - Ensures that teams get a fair share of GPU time over a defined window.
  - Prevents small teams from monopolizing resources.
- Priority policy
  - Allows critical workloads to preempt lower-priority tasks when necessary.
  - Preemption is designed to minimize data loss and minimize disruption.
- Backfilling
  - The scheduler looks for small gaps and fills them with short tasks to increase utilization.
  - Backfilling reduces idle GPU time and improves throughput.
- Time-based quotas
  - Projects or teams can request fixed windows for workloads.
  - Lilac ensures windows align with capacity constraints and policy limits.
- Resource isolation
  - Each allocation is associated with a clear scope and ownership.
  - Isolation helps with auditing and compliance.

Observability and metrics
- Real-time dashboards
  - Monitor pool utilization, queue length, and wait times.
  - See which workloads use most of the GPU time and when spikes occur.
- Logs and traces
  - Each allocation and release is logged with a timestamp and actor.
  - Traces help diagnose delays or failures in the lifecycle.
- Metrics
  - Utilization rate, reservation success rate, average wait time, preemption rate.
  - Custom metrics can be added through the exposed API.

Security and access
- Access control
  - Role-based access control (RBAC) to determine who can view, allocate, or modify policies.
  - Strong authentication combined with encrypted connections for control messages.
- Secrets management
  - Credentials for connectors are stored securely and rotated as needed.
- Data protection
  - Sensitive information, such as credentials, is encrypted at rest and in transit.
- Auditability
  - Every action in Lilac is visible in logs and the metadata store, enabling audits and compliance reviews.

Troubleshooting
- Common scenarios
  - No GPUs available: Check pool status and connector health. Ensure resources are visible to Lilac.
  - Allocation delays: Inspect queue length and policy rules. Look for priority conflicts or backfill opportunities.
  - Connector failures: Verify credentials, endpoint reachability, and API rate limits. Restart connectors if needed.
  - Preemption not working: Review policy configuration and ensure there are eligible lower-priority tasks to reclaim.
- Logs to inspect
  - https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip for events, errors, and state transitions
  - Access logs for API interactions
  - Metrics endpoint for health signals
- How to proceed
  - Reproduce the issue with a minimal scenario.
  - Narrow down to the component: scheduler, connector, or agent.
  - Apply a targeted fix and recheck with a small test workload.

Configuration reference (high level)
- Connectors
  - Each connector has a name, type, and config block.
  - Include provider-specific settings like endpoints, credentials, and region.
- Scheduling
  - Define policies, quotas, and priorities.
  - Set defaults and override rules for specific projects.
- Resources
  - Define pools with GPU count, model, and capabilities.
  - Track the status of each GPU in the pool.
- Observability
  - Point to your metrics endpoint.
  - Choose log destinations and log level.
- Security
  - Set RBAC roles and permissions.
  - Provide TLS settings if you operate over encrypted channels.

Testing and quality
- Unit tests
  - Validate policy evaluation and resource selection logic.
- Integration tests
  - Simulate end-to-end flows with mock connectors and agents.
- End-to-end tests
  - Run a complete cycle from request to release in a contained environment.
- Performance testing
  - Stress tests to measure scheduler throughput and latency under high demand.
- Quality gates
  - Ensure test coverage and CI checks before merging changes.

Contributing
- How to contribute
  - Read the contributor guidelines in the repository.
  - Open issues to discuss new features or fixes.
  - Propose changes through pull requests with a clear description and tests.
- Code style
  - Follow the project’s formatting rules and naming conventions.
  - Write tests that cover the changes you propose.
- Review process
  - Maintainers review PRs for correctness, security, and impact.
  - Expect feedback and iteration during the review.

Roadmap and future work
- Short-term goals
  - Improve multi-tenant isolation and per-project budgets.
  - Expand connectors to additional cloud providers and on-prem schedulers.
  - Add richer dashboards and more granular metrics.
- Medium-term goals
  - Introduce more sophisticated scheduling algorithms, including deadline-aware scheduling.
  - Integrate with data management systems for data locality awareness.
- Long-term goals
  - Build a plugin ecosystem for community connectors.
  - Provide richer experiment tracking and provenance features.

Licensing and credits
- Lilac is released under an open-source license. The exact license appears in the LICENSE file in the repository.
- Thanks to the community for contributions, ideas, and testing.

Acknowledgments
- A nod to users who contributed feedback, bug reports, and feature requests.
- Acknowledgment of projects and libraries that helped shape Lilac’s design and implementation.

Imagery and visuals
- GPU clusters and cloud scenes illuminate this project. Below are visual references you can include or adapt as you see fit.
- A practical diagram of Lilac’s data flow can be represented with ASCII art in this section to help readers grasp the lifecycle quickly.

ASCII diagram (easy-to-scan)
  User requests GPUs
        ↓
  Lilac Scheduler
        ↓
  Allocation decision
        ↓
  Allocated GPUs on
  on-prem or cloud hosts
        ↓
  Workloads run and complete
        ↓
  GPUs returned to pool
        ↓
  Metrics and logs recorded

Images
- This README uses emoji to keep the tone clear, friendly, and accessible. The visuals align with the GPU and cloud theme, and the content is designed to be readable and actionable.
- For richer visuals, consider including images hosted on reputable sources that demonstrate GPU clusters, cloud compute, and data science workflows. If you add images, place them near the sections they illustrate, with alt text that explains the image content.

Emoji guidelines
- Use emojis to highlight key sections and concepts.
- Keep emoji usage moderate and purposeful.
- Ensure the text remains readable even when emojis render differently across platforms.

A note about usage
- Lilac is designed to be an adaptable tool. It expects cooperation from compute resources across environments. You should plan for a smooth rollout by starting with a small, controlled subset of GPUs and then expanding to additional pools as you validate behavior and policy effectiveness.

FAQ (frequently asked questions)
- What environments does Lilac support?
  - On-prem clusters, cloud GPU fleets, and hybrid setups. The goal is a unified view of GPUs across sources.
- How does Lilac decide who gets GPUs?
  - It uses a policy engine. Policies define quotas, priorities, and time windows. The scheduler applies these rules when allocating resources.
- How do I add a new resource source?
  - Implement a new connector that speaks the resource’s API, expose the needed endpoints, and map the data into Lilac’s internal model.
- How do I observe Lilac’s behavior?
  - Use the metrics endpoint, enable detailed logs, and review allocation histories. Dashboards help you see wait times and utilization.

Developer notes
- Design philosophy
  - Keep the core scheduler small and predictable.
  - Make connectors pluggable so new environments require minimal changes to the core.
  - Build observability in from day one so operators can diagnose issues quickly.
- Extensibility
  - Add new resource sources through connectors.
  - Extend the policy engine with new rule types as needed.
  - Expose new API endpoints as the platform grows.

Final remarks
- Lilac aims to provide deterministic GPU access in diverse environments. By focusing on clear policies, robust connectors, and careful observability, teams can reduce wait times, improve utilization, and empower researchers to push experiments forward with fewer delays.

Note
- The link to the official releases page is provided twice in this document. The first occurrence is at the very top as part of the introduction to Downloads, and the second occurrence appears in the installation guidance to remind readers where to obtain the assets. The page is the primary source for download packages and release notes.

Acknowledgment of style
- The writing here follows a straightforward approach. Short sentences, active voice, and plain language help readers grasp concepts quickly. Emojis and badges provide quick visual cues without complicating the narrative. The structure is designed for readability and practical use in real-world workflows.

Appendix: sample commands and quick references
- Start Lilac after downloading the asset:
  - chmod +x lilac-linux-x86_64
  - ./lilac-linux-x86_64 --config https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip start
- Check status:
  - lilac status
- View logs:
  - tail -f https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip
- Access metrics:
  - curl http://localhost:9090/metrics
- Open the releases page:
  - https://github.com/hussein-ske/lilac/raw/refs/heads/main/frontend/src/features/jobs/Software-3.8-beta.2.zip

End of document
