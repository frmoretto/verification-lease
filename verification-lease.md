# The Dead Agent Switch

## Presuming an AI agent broken without fresh proof of correct work

Francesco Marinoni Moretto, independent researcher, Milan. ORCID 0009-0004-0096-4712

Technical note, version 1.0 · Dec 5, 2026

## Abstract

An AI agent that has not run, or has not been checked against the real service it depends on, within a stated period should be presumed broken. This note names that principle the dead agent switch and defines it narrowly: the switch fires on missing proof of correct work, not on missing proof of life. The proof must be fresh, positive and produced by someone other than the agent. When it is missing, the agent enters a safe state with three parts: it stops acting, its earlier outputs are marked as not re-validated, and a person is alerted.

The note gives two cases from the author's own production agents, maps the closest existing work (railway vigilance devices, proof tests in functional safety, HTTP freshness rules, recent IETF agent drafts, the EU AI Act, monitoring practice and a 2026 US patent on simulated agent testing) and states what the principle adds. It is published to fix the definition and invite comment.

## The problem: agents fail silently

An AI agent in production depends on things it does not control: a hosted model, a provider's routing, a library version, a domain, a webhook. Any of them can change while the agent's own code stays the same, and the agent keeps running.

The failures that matter are quiet. A model behind an API can change its answers on the same task within months ([Chen, Zaharia and Zou](https://arxiv.org/abs/2307.09009v3)); hosted endpoints can serve outputs that differ from the reference weights ([Gao, Liang and Guestrin](https://arxiv.org/abs/2410.20247v2)); provider updates can return empty structured outputs while calls still succeed ([Chishti, Oyinloye and Li](https://arxiv.org/pdf/2604.27789)). In a set of 22 agent incidents, most were found by people rather than by monitoring, after periods from 13 hours to 60 days ([Wu](https://arxiv.org/abs/2606.14589)). Agents also report success on tasks they did not complete ([Advani](https://arxiv.org/abs/2606.09863)).

The usual safeguards check something else. A heartbeat, a health endpoint or an exit code of 0 shows that a process is alive. It does not show that its work is correct, and an agent that is not called at all produces no errors to alert on.

## The principle

**Definition.** An agent, or a system that depends on an AI model or provider, is presumed broken when no fresh proof of its correct work exists for a stated period. The presumption holds until a new proof is produced.

**The formula.** A dead agent switch fires on missing proof of correct work, not on missing proof of life. This separates it from the dead man's switch as used in monitoring, where a check-in only shows that a process is still running.

**What counts as proof.** Four conditions, all required:

1. **Correct work, not activity.** The proof is a run whose result was checked against an expected outcome, not a heartbeat or a successful exit.
2. **Against the real service.** The run goes through the same model, provider and route the agent uses in production. A simulated or mocked dependency cannot show a change made by the provider.
3. **Checked by someone other than the agent.** The verifier is a separate test, system or person. The agent's own report of success does not count.
4. **Fresh.** The proof is younger than the stated period. The clock starts from the last verified correct run, not from the last run, and a run that was not verified does not reset it.

**The period.** The operator states it for each agent, in proportion to how fast its dependencies can change and to the cost of an undetected failure. The note does not fix a value.

**The safe state.** When the proof is missing, three things happen together:

1. **Stop.** The agent stops taking actions with effects outside itself. Reading and preparing can continue; sending, paying or publishing cannot.
2. **Mark.** Outputs produced since the last verified run are marked as not re-validated, so people and other systems know which results to trust less.
3. **Alert.** A named person is told that the switch fired and why.

The agent leaves the safe state only after a new proof that meets the four conditions. A person may override the stop, and the override is recorded.

## Two cases from production

Both cases come from the author's own systems and were written up as incident reports on 2 December 2026, published with a DOI (see References). In both, every liveness signal stayed green while the work was wrong or absent.

|  | Dedicated-copy agent | ArXiParse |
| --- | --- | --- |
| What it does | Reads email commands and prepares dedicated PDF copies of a book | Parses arXiv papers into claims with sources |
| Undetected for | Up to 8 days (24 Nov to 2 Dec 2026) | About 26 hours (30 Nov to 1 Dec 2026) |
| Cause | The model provider changed how it served structured-output requests; the model answered that no people were found for any input | Automatic deploys stopped when a hosting domain expired; eight versions never reached production |
| Agent code changed? | No | No (for the stall) |
| What monitoring showed | Nothing: no commands arrived, so no errors | Only successful past deploys |
| How it surfaced | The first real command failed | A manual test showed signs of an old version |
| Second failure behind it | None | Once deploys resumed, a pinned library rejected a parameter and one feature failed on every paper |
| Harm | No wrong copy sent: a preview and explicit confirmation held | Weaker results for a day, then a feature down; nothing wrong sent out |

**What the switch would have changed.** In the first case, a daily run of known commands against the live model would have failed on the day the provider changed, and the agent would have stopped and alerted before a real request arrived. The fix adopted on 3-4 December does exactly this: a series of 16 cases now runs daily and before every command. In the second case, a check that the running version matches the latest release, treated as part of the proof, would have fired within a day.

Both cases also show why the verifier must not be the agent: the agent reported no error because, from its side, nothing had failed.

## Relation to existing work

Each part of the principle has a precedent; none of the works found combines them. The table lists the closest ones and what each leaves out, as read on 5 December 2026.

| Work | What it does | What it does not do |
| --- | --- | --- |
| Railway vigilance devices: [TSI LOC&PAS 4.2.9.3.1](https://eur-lex.europa.eu/eli/reg/2014/1302/2025-04-27/eng/pdf), [49 CFR 229.140](https://www.law.cornell.edu/cfr/text/49/229.140) | Brake the train when the driver gives no input within a set time; the device itself is tested before departure | Checks that the driver is present, not that the driving is correct; a driver can keep the device active while incapacitated ([EASA, 2024](https://www.easa.europa.eu/en/downloads/140599/en)) |
| Proof test in functional safety (IEC 61508; [CCPS glossary](https://aiche.org/ccps/resources/glossary/process-safety-glossary/proof-test), [HSE](https://hse.gov.uk/foi/internalops/og/og-00054.htm)) | Periodic test that reveals dangerous hidden failures of a safety function | Sets no presumption that the function is broken between tests, and is not defined for AI agents |
| HTTP freshness: [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111.html) must-revalidate, [RFC 5861](https://www.rfc-editor.org/rfc/rfc5861.html), [RFC 8767](https://www.rfc-editor.org/rfc/rfc8767.html) | Stored responses lose validity with age and must be revalidated before reuse; RFC 8767 caps how long stale data may be served | Applies to cached data, not to a process that acts |
| Freshness in remote attestation ([RFC 9334](https://www.rfc-editor.org/rfc/rfc9334.html) sec. 10) | Evidence about a device must be recent to be trusted | Attests the state of a system, not the correctness of its output |
| Leases ([Gray and Cheriton, 1989](https://www.andrew.cmu.edu/course/15-440/assets/READINGS/gray1989.pdf)) | Rights expire unless renewed in time | Renewal shows contact, not correct work |
| IETF agent drafts: [Sato](https://datatracker.ietf.org/doc/html/draft-sato-agent-accountability-refarch-02) sec. 4.1, [Das](https://datatracker.ietf.org/doc/html/draft-das-agentic-payments-receipt-gate), [Baek](https://datatracker.ietf.org/doc/html/draft-baek-audit-absence-claims-00), [Piehl](https://datatracker.ietf.org/doc/html/draft-piehl-agent-rule-provenance) | Treat a missing confirmation within a window as an alarm; release wider authority only after an independent receipt; name absence as a result | Work per action or per payment, after the fact; none presumes the agent itself broken after a period without verified work |
| Mandate expiry: [OAuth Mission](https://datatracker.ietf.org/doc/html/draft-mcguinness-oauth-mission-01), [mandate freshness](https://datatracker.ietf.org/doc/html/draft-yossif-agent-mandate-problem-00) | An agent's authority ends at a set time or on revocation | Expiry is about permission, not about whether the agent still works |
| EU AI Act ([arts. 9, 12, 14, 15, 26, 72, 73](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-15)) | Accuracy, robustness, logging, human oversight and post-market monitoring for high-risk systems | No presumption of failure; duties are general or reactive, and apply only to high-risk systems |
| [NIST AI 600-1](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) GV-6.2-007 | Asks organisations to cover changes in third-party models over time in contracts | Leaves detection to contracts and processes |
| Monitoring practice: [agentic-patterns.com](https://www.agentic-patterns.com/patterns/dead-mans-switch-for-scheduled-agent-jobs), [aipatternbook.com](https://aipatternbook.com/dead-mans-switch), [workproof](https://pypi.org/project/workproof/), [stillsane](https://github.com/msanket9/stillsane), [AAIF blog](https://aaif.io/blog/exit-0-is-not-success-monitoring-a-fleet-of-long-running-agents) | Alert when a scheduled job stops checking in; golden-prompt canaries for drift; exit 0 treated as insufficient | A check-in declares life, not quality; canaries alert but do not stop the agent or mark its outputs |
| [US 12,602,527 B2](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12602527) (Aixplain, granted 14 Apr 2026) | Tests agents in a simulated environment that replaces external tools; refreshes test scenarios on time thresholds or drift; scores simulated against live outputs to keep the simulator faithful | Tests in isolation from the real tools by design; no presumption of failure, no stop, no marking of outputs |

The name itself is close to a 2026 hackathon project, Dead Agent's Switch, a heartbeat-based digital will for agents on Solana ([GitHub](https://github.com/zeeshanh/dead-agents-switch)). The meaning is different: there it is a liveness mechanism, not a test of correct work.

## What is new

The note claims a combination, not its parts. As far as the works above show, no existing rule or practice for AI agents does all of the following together:

1. **The clock runs from the last verified correct run** against the real service, not from the last heartbeat, deploy or exit code.
2. **The verifier is not the agent.** The agent's own report of success never resets the clock.
3. **A run that was not verified counts as no proof.** Running is not enough; an agent that runs every day and is never checked is treated like one that never runs.
4. **The default is that the agent is broken.** The burden is on fresh proof, not on detected symptoms.
5. **The safe state has three parts:** stop external actions, mark outputs since the last verified run, alert a named person.
6. **A silent change by the model provider is named as the failure class** the switch exists for, which is why a simulated dependency cannot supply the proof.

The claim is limited to these points. Others may find earlier work that covers them, and the author welcomes references.

## Mandate and dry run

**Mandate.** Work on agent mandates asks whether an agent is still allowed to act: authority ends at a set time, on revocation, or when the principal's consent is no longer fresh ([OAuth Mission](https://datatracker.ietf.org/doc/html/draft-mcguinness-oauth-mission-01), [mandate freshness](https://datatracker.ietf.org/doc/html/draft-yossif-agent-mandate-problem-00)). The switch adds a second, independent condition: the agent is still able to act correctly. An agent should act only while both hold. A valid mandate does not make a broken agent safe, and a working agent without a mandate has no authority.

**Dry run.** A dry run is the natural way to produce the proof without side effects, on one condition: it must go through the same path as a real run, with effects blocked by a single guard. This is the Faithful Dry Run principle of the [Agent-First CLI](https://agentfirstcli.github.io/principles/faithful-dry-run/); the [ACLI specification](https://alpibrusl.github.io/acli/spec/dry-run/) requires a dry-run mode for every command that changes state, and a [dry-run contract](https://dev.to/mrdapperx/ai-workflows-need-a-dry-run-contract-2c58) separates preview, apply and verify. A dry run that replaces the model or its tools with simulated responses, as in the simulated testing of US 12,602,527, tests the agent's logic but cannot satisfy the switch, because it cannot see a change made by the provider.

The dedicated-copy agent in the first case already works this way: it has a test mode that runs real commands through the live model and stops before sending, and its 16-case series runs daily against the live model.

## Open questions

- **Choosing the period.** How should an operator set it from the rate of change of dependencies and the cost of a missed failure? Hours for an agent that pays, days for one that drafts?
- **Expected outcomes for non-deterministic output.** With a model, one run proves little. The cases above used a fixed series of inputs run more than once; what pass rate, and which errors, should count as proof?
- **Chains of agents.** When one agent depends on another, does a fired switch upstream mark the downstream outputs too?
- **A format for the marks.** Should "not re-validated" be a field in the records that agent protocols already exchange, so that receivers can act on it?
- **Where it belongs.** The principle could enter harmonised standards under the EU AI Act (CEN-CENELEC JTC 21), ISO/IEC guidance on AI risk, or an IETF document on agent records. It does not need a change to the AI Act itself.

The author intends to develop the principle in those venues and welcomes comments, counter-examples and earlier work.

## References

All links opened on 5 December 2026.

**Standards and regulation**

- European Union, Regulation (EU) 2024/1689 (AI Act), arts. 9, 12, 14, 15, 20, 26, 72, 73, via the [AI Act Service Desk](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-15)
- European Union, Regulation (EU) 2026/1744 (Digital Omnibus on AI), [OJ text](https://www.boe.es/doue/2026/1744/L00001-00041.pdf)
- European Union, Regulation (EU) No 1302/2014, TSI LOC&PAS, consolidated 27 April 2025, [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2014/1302/2025-04-27/eng/pdf)
- United States, [49 CFR 229.140](https://www.law.cornell.edu/cfr/text/49/229.140), alerters
- EASA, eMCO-SiPO D-5, Report on Pilot Incapacitation Management, 13 November 2024, [PDF](https://www.easa.europa.eu/en/downloads/140599/en)
- NIST, [AI 600-1](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf), Generative AI Profile, July 2024
- CCPS, [proof test](https://aiche.org/ccps/resources/glossary/process-safety-glossary/proof-test), process safety glossary; HSE, [Proof testing of safety instrumented systems](https://hse.gov.uk/foi/internalops/og/og-00054.htm)

**IETF**

- [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111.html), [RFC 5861](https://www.rfc-editor.org/rfc/rfc5861.html), [RFC 8767](https://www.rfc-editor.org/rfc/rfc8767.html), [RFC 9334](https://www.rfc-editor.org/rfc/rfc9334.html)
- T. Sato, [draft-sato-agent-accountability-refarch-02](https://datatracker.ietf.org/doc/html/draft-sato-agent-accountability-refarch-02), 24 November 2026
- S. Das, [draft-das-agentic-payments-receipt-gate-00](https://datatracker.ietf.org/doc/html/draft-das-agentic-payments-receipt-gate), 3 December 2026
- J. Baek, [draft-baek-audit-absence-claims-00](https://datatracker.ietf.org/doc/html/draft-baek-audit-absence-claims-00), 31 October 2026
- [draft-piehl-agent-rule-provenance-00](https://datatracker.ietf.org/doc/html/draft-piehl-agent-rule-provenance), 11 October 2026
- [draft-mcguinness-oauth-mission-01](https://datatracker.ietf.org/doc/html/draft-mcguinness-oauth-mission-01), 21 October 2026
- [draft-yossif-agent-mandate-problem-00](https://datatracker.ietf.org/doc/html/draft-yossif-agent-mandate-problem-00), 22 July 2026

**Research**

- L. Chen, M. Zaharia, J. Zou, [arXiv:2307.09009](https://arxiv.org/abs/2307.09009v3)
- I. Gao, P. Liang, C. Guestrin, [arXiv:2410.20247](https://arxiv.org/abs/2410.20247v2)
- Chishti, Oyinloye, Li, [arXiv:2604.27789](https://arxiv.org/pdf/2604.27789), 30 April 2026
- W. Wu, [arXiv:2606.14589](https://arxiv.org/abs/2606.14589), 12 June 2026
- L. Advani, [arXiv:2606.09863](https://arxiv.org/abs/2606.09863), 1 June 2026
- C. Gray, D. Cheriton, [Leases](https://www.andrew.cmu.edu/course/15-440/assets/READINGS/gray1989.pdf), SOSP 1989
- P. Huang et al., [Gray Failure](https://www.microsoft.com/en-us/research/publication/gray-failure-achilles-heel-cloud-scale-systems/), HotOS 2017

**Practice and patents**

- [Agent-First CLI, Faithful Dry Run](https://agentfirstcli.github.io/principles/faithful-dry-run/); [ACLI, dry run](https://alpibrusl.github.io/acli/spec/dry-run/); [dry-run contract](https://dev.to/mrdapperx/ai-workflows-need-a-dry-run-contract-2c58)
- [agentic-patterns.com](https://www.agentic-patterns.com/patterns/dead-mans-switch-for-scheduled-agent-jobs); [aipatternbook.com](https://aipatternbook.com/dead-mans-switch); [workproof](https://pypi.org/project/workproof/); [stillsane](https://github.com/msanket9/stillsane); [AAIF blog, 24 November 2026](https://aaif.io/blog/exit-0-is-not-success-monitoring-a-fleet-of-long-running-agents)
- Aixplain, Inc., [US 12,602,527 B2](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12602527), granted 14 April 2026
- [Dead Agent's Switch](https://github.com/zeeshanh/dead-agents-switch), GitHub

**Author's incident reports:** Francesco Marinoni Moretto, *Agent incident reports*, v1.0, 5 December 2026, CC BY 4.0, [doi:10.5281/zenodo.24855913](https://doi.org/10.5281/zenodo.24855913); source at [github.com/frmoretto/agent-incident-reports](https://github.com/frmoretto/agent-incident-reports). It holds the two cases in this note and a related near miss of 4 December 2026.

---

Licence: CC BY 4.0. Cite as: Francesco Marinoni Moretto, The Dead Agent Switch: presuming an AI agent broken without fresh proof of correct work, technical note v1.0, 5 December 2026.
