# Ioannis Loutsis

**Incident response · AI agent security**

I work in incident response and maintain open-source tooling for investigating what AI coding agents do on developer machines.

## Agentmetry

[**Agentmetry**](https://github.com/blitzcrieg1/agentmetry) is a local-first security sensor for AI coding agents. It records tool activity reported by supported hooks and wrapped MCP servers, detects risky sequences, and keeps a verifiable audit trail you can forward to your SIEM.

[Website & demo](https://agentmetry.ai/) · [Install from PyPI](https://pypi.org/project/agentmetry/) · [Release notes](https://github.com/blitzcrieg1/agentmetry/releases)

<a href="https://github.com/sponsors/blitzcrieg1"><img src="https://img.shields.io/github/sponsors/blitzcrieg1?style=for-the-badge&label=Sponsor&color=ea4aaa" alt="Sponsor on GitHub"></a> · [Sponsor my open-source work](https://github.com/sponsors/blitzcrieg1) — funds releases, security review and detection-rule bounties; the core stays Apache-2.0.

## Spoor

[**Spoor**](https://github.com/blitzcrieg1/spoor) is an experimental Rust policy broker and audit bridge for instrumented ARTEX tool calls. It links an allowed call’s policy decision to its exit code and can forward both events to Agentmetry for investigation.

[Run the synthetic trace](https://github.com/blitzcrieg1/spoor#try-a-synthetic-trace) · [Explore the detection rules](https://github.com/blitzcrieg1/spoor#detection-rules)

## Selected open-source contributions

- **Tenzir** · Extended the Agentmetry package’s OCSF mapping to preserve detection evidence. [Merged PR](https://github.com/tenzir/library/pull/227)
- **AiSOC** · Preserved investigation context, including supporting events and reported account provenance. [Merged PR](https://github.com/beenuar/AiSOC/pull/1826)
- **Hugging Face SafeAgents** · Proposed the opt-in sink for guard observations, including blocked calls; the RFC was adopted upstream and shipped in [huggingface/safeagents#30](https://github.com/huggingface/safeagents/pull/30)

[Connect on LinkedIn](https://www.linkedin.com/in/ioannis-l-074439194/)
