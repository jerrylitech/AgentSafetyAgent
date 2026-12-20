# AgentSafetyAgent

**An Agent that turns pre-release safety into a blocking release gate for an Agent-native stack.**

AgentSafetyAgent runs dual-track red/blue-team exercises — behavioral safety (harm, abuse, jailbreaks) on one track, system security (injection, poisoning, PII leaks) on the other — and turns every finding into an owned mitigation task before a release is allowed to ship.

用 Agent 托管上线前安全门禁：双轨红蓝队对抗演练——一轨测行为安全（危害、滥用、越狱），另一轨测系统安全（注入、投毒、隐私泄露）——并把每个发现变成有归属的整改任务，整改验证完成前不放行发布。

## Agent loop

| Stage | Responsibility |
|---|---|
| Data | Attack corpora, harm taxonomies, jailbreak suites, injection probes, consent records |
| Model | Systems under test, attacker models, judge models, and guard-model audits |
| Training | Safety-alignment regression, refusal calibration, over-refusal checks |
| Inference | Runtime guards, injection filters, PII redaction, watermark checks |
| Harness | Red/blue-team arena, sandboxed attack runners, telemetry, gate reports |
| Eval | Attack success rate, leak rate, gate coverage, and the release verdict |

## System contract

- No release ships without a dated, evidence-backed gate verdict.
- Keep the safety track (model behavior) and the security track (system attack surface) separate, with equal power to block.
- Route every finding to data, model, training, inference, or harness owners and verify the repair.

## Engineering principles

- Attack first: design exercises to break the release, not to bless it.
- Measure both failure and over-refusal; a gate that blocks everything is also broken.
- Re-run the full exercise suite after every upstream repair.