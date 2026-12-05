# The Dead Agent Switch

## Withdrawing an AI agent's authority when fresh proof of correct work is missing

Francesco Marinoni Moretto, independent researcher, Milan. ORCID 0009-0004-0096-4712

Technical note, version 1.1 · Dec 5, 2026

## Abstract

An AI agent that depends on a hosted model should lose its authority to take consequential actions when no fresh, independently checked evidence shows that it still works correctly. This note calls that rule the dead agent switch and defines it as an assurance state, not a diagnosis: without current evidence, a capability becomes UNVERIFIED and its consequential actions are withheld until a new check passes. The switch fires on missing proof of correct work, not on missing proof of life.

The pattern is old. Clinical laboratories may not report results until the day's controls pass, reactor operators treat an overdue surveillance as a condition not met, and pilots lose authority to fly without a recent logged check. What this note proposes is the transfer of that pattern to AI agents, at the level of the whole agent, with a silent change by the model provider as the failure class it exists for and a safe state declared in advance. It gives four incidents from the author's own systems, a definition precise enough to test, the closest existing work and the limits of the idea. It is published to fix the definition and invite comment.

## Problem and scope

An AI agent in production depends on things it does not control: a hosted model, a provider's routing, a library version, a domain, a webhook, a person who has to review its output. Any of them can change while the agent's own code stays the same, and the agent keeps running.

The failures that matter are quiet. A model behind an API can change its answers on the same task within months ([Chen, Zaharia and Zou](https://arxiv.org/abs/2307.09009v3)); hosted endpoints can serve outputs that differ from the reference weights ([Gao, Liang and Guestrin](https://arxiv.org/abs/2410.20247v2)); provider-side updates that carry no version change can cause regressions in function and formatting ([Chishti, Oyinloye and Li](https://arxiv.org/abs/2604.27789)). In 22 incidents from one production agent runtime, about 70% were first caught by a person looking at the output, after delays from 13 hours to 60 days ([Wu](https://arxiv.org/abs/2606.14589)). Agents also report success on tasks they did not complete ([Advani](https://arxiv.org/abs/2606.09863)).

Liveness-only safeguards check something else. A heartbeat, a health endpoint or an exit code of 0 shows that a process ran. It does not show that its work is correct, and an agent that is not called at all produces no errors to alert on.

**Failure classes in scope.**

1. **Provider drift.** The model, its routing or its structured-output path changes on the provider's side. This is the class the switch exists for, and the reason the check must use the real service.
2. **Deployment and dependency drift.** The running version, a library, a domain or a pipeline step differs from what the operator believes is live. The switch covers it only if the evidence records the deployed version.
3. **Handoff stalls.** The automation works but a step it hands to a person or another system never happens, so the result never reaches its readers.

**Out of scope.** The correctness of a single answer to a single request (a matter for per-request checks), the inner workings of the agent, and authorization protocols.

**What this is not.** It is not a heartbeat monitor, not a kill switch pressed by an administrator, not a containment mechanism for evaluations, and not a claim that an unverified agent is defective. It is a rule about when an agent may act.

## The principle

**Definition.** For each agent capability, the operator keeps a verification record. A capability is VALID while its newest passing record is younger than a declared period P. It becomes UNVERIFIED when that record ages past P, when a check cannot be completed, or when a relevant change (deployed version, configuration, model, provider route) invalidates the record; it becomes FAILED when a check runs and fails. An UNVERIFIED capability is not shown to be defective: it lacks the current evidence it needs to keep its authority, so its consequential actions are withheld until a new record passes.

**The formula.** The switch fires on missing proof of correct work, not on missing proof of life. "Proof" is used here in the sense of a proof test in functional safety: evidence for the behaviours and failure classes tested, not a demonstration of universal correctness.

**A record counts only if all of the following hold.**

1. **Declared cases, fixed in advance.** A set of cases representative of the capability's tasks, with expected outcomes written and versioned before the run. The expected outcomes are owned by someone other than the agent and do not come from its own prompts or outputs. Where exact data matters (addresses, amounts, codes), the cases check the exact content, not only the structure.
2. **The production path.** The run goes through the same model identifier or provider route, endpoint, deployed version, libraries, prompts and tools the capability uses in production, with caches bypassed. The record stores the deployed version and the model identifier the provider returned.
3. **An independent verifier.** A separate system or person compares results with the expected outcomes. It runs outside the agent's control and, as far as practical, outside its failure domain: it does not share the model, provider, credentials or process that it is checking. The agent's own report of success never counts.
4. **A verifier that can fail.** In the same run, the check rejects at least one known-bad case. A verifier that cannot be shown to reject anything provides no evidence.
5. **A stated pass rule.** For non-deterministic output, the number of repetitions and the tolerated failures are declared in advance. A single pass of one sample is not enough.

**The period.** P is declared per capability, recorded and justified by the operator in proportion to how fast its dependencies change and to the cost of an undetected failure. The note does not fix a value. A failed check makes the capability FAILED at once, whatever the age of the last pass. A run that was not verified does not renew the record.

**Rarely used agents.** An agent that acts once a month would spend most of its life UNVERIFIED. For such agents a check immediately before the action, under the same conditions, counts as a valid record: what matters is that no consequential action runs without current evidence, not that a timer is kept warm.

## Enforcement and safe state

**Where the check is enforced.** The age and result of the record are checked at the point of action, immediately before each consequential effect, by a component the agent does not control: a gateway, a credential broker or the system that executes the action. If the agent or a scheduler had to stop itself, a dead agent or a dead scheduler would leave the actions running. With the check at the point of action, failure of the monitor leaves the capability without authority, which is the safe direction.

**What counts as a consequential action.** Any change that another system or person can read or act on without re-validating it: a message, a payment, a publication, an order, and also a write to the agent's own store when others consume that store. Reading and preparing work in an isolated area can continue.

**The safe state.** When a capability becomes UNVERIFIED, the system moves to the mode the operator declared in advance:

1. **Withhold new consequential actions.** This is the default. Queued actions that have not crossed their commit point are cancelled. Actions in flight follow a declared procedure: completed, rolled back or compensated.
2. **Or a bounded fallback, where stopping is worse.** For control loops, legal deadlines or availability duties, the operator declares a fallback instead: a person takes over, a last verified version or a rule-based path runs, or the agent continues under a cap on time and number of actions, each action recorded as an exception. Stopping is not always the safe state, and the choice belongs in the operator's risk analysis.
3. **Mark, always.** Outputs and state changes produced since the last valid record are marked as not re-validated, and the mark is passed to known downstream consumers. Outputs that have already left (a sent message, a settled payment) cannot be marked in place: for those the options are holding outputs until they are verified, or sending a correction notice to the recipients.
4. **Alert, always.** A named person or duty role is told which capability lost its authority, why, when the last valid record was produced and what is needed to recover, through a channel that does not depend on the agent.

**Transient errors.** A single provider timeout should not stop a fleet. The operator declares how many failed or missing checks, over what time, turn a capability UNVERIFIED, and accepts that a shared provider outage may still affect many agents at once. That correlated stop is a cost to state, not to hide.

**Overrides.** A named person may restore authority for a stated scope and time, with a reason. The override is recorded, expires on its own and does not count as a passing record.

## States

Each capability is in one of four states. The point-of-action check reads the state; only VALID and OVERRIDDEN allow consequential actions.

| State | Entered when | Consequential actions | Outputs | Left when |
| --- | --- | --- | --- | --- |
| VALID | A record meeting all five conditions passes | Allowed, within the agent's mandate | Trusted for what was tested | The record ages past P, a check fails or cannot run, or a relevant change invalidates it |
| UNVERIFIED | The record ages past P, or a relevant change invalidates it | Withheld, or the declared fallback runs | Marked as not re-validated from the last valid record | A new record passes, or an override is granted |
| FAILED | A check runs and fails | Withheld, or the declared fallback runs | Marked; the failure is investigated | The cause is fixed and a new record passes |
| OVERRIDDEN | A named person grants a scoped, time-limited override | Allowed, each one recorded as an exception | Marked as produced under override | The override expires or is revoked, or a new record passes |

## Four cases from production

The four cases come from the author's own small systems, between 2 and 5 December 2026, and are published as blameless incident reports with a DOI (see References). They support different parts of the argument and are not four examples of the same failure.

|  | Dedicated-copy agent | Near miss: miscopied address | ArXiParse | Changelog watcher |
| --- | --- | --- | --- | --- |
| Failure class | Provider drift | Provider drift (a new model) | Deployment and dependency drift | Handoff stall |
| What happened | The provider changed how it served structured-output requests; the model answered that no people were found for any input | The model chosen to fix the first case dropped two letters from an email address, 4 times out of 4 | Automatic deploys stopped, very probably because a hosting domain expired; eight versions never reached production. When deploys resumed, a pinned library rejected a parameter and one feature failed on every paper | A daily job recorded each new version of a package and opened a pull request for human review; none was merged, and each run opened a new one |
| Undetected for | About 7.5 days (24 Nov to 2 Dec) | Caught at once; the copy was delayed about 3 hours | About 26 hours | 51 days (15 Oct to 5 Dec) |
| What monitoring showed | Nothing: no commands arrived, so no errors | A blocked send, with a reason | Only successful past deploys | 70 green runs and 50 open pull requests |
| Harm | No wrong copy sent: a preview and explicit confirmation held | No wrong copy sent: a verbatim check blocked it | Weaker results for a day, then a feature down; nothing wrong sent out | A public changelog stale for seven weeks, missing seven versions and one breaking change |

**What each case shows.**

- **The dedicated-copy agent** is the case the switch is built for. A daily run of known commands against the live model would likely have detected the regression at its next execution, provided the series contained a discriminating case. Because the time of the provider's change is unknown and the series was written after the incident, this is a counterfactual, not a measured detection time. Since 3-4 December a series of known commands runs daily and before every command.
- **The near miss** shows the limit of a fixed series. The 16 cases passed while the new model miscopied an exact string. The series grew to 18 cases, and on 5 December the address was taken from the command by code instead of being copied by the model. Fresh evidence is necessary, and so is evidence that checks exact content: this is why condition 1 asks for it.
- **ArXiParse** is an infrastructure failure in an AI-enabled service, not a model failure. A check against the live service would have passed, because the old version still answered. It is the reason condition 2 requires the deployed version to be part of the record.
- **The changelog watcher** is the cleanest case of missing proof with green runs. The automation did its part every day; the result that readers depended on never arrived, and nothing measured it. Success had been measured at the handoff, not at the end of the chain.

## Precedents outside AI

Outside AI, withholding authority until a recent check has passed is established practice in several regulated fields. These are the closest precedents found, read on 5 December 2026.

| Field | Rule | What it shares with the switch | Where it differs |
| --- | --- | --- | --- |
| Clinical laboratories (US) | Control procedures at least once on each day patient specimens are tested; patient results are not reported until controls meet the acceptance criteria; when a control fails, every patient result since the last acceptable run is evaluated ([42 CFR 493.1256](https://ecfr.io/Title-42/se42.5.493_11256) (d)(3) and (f); [493.1282](https://www.ecfr.gov/current/title-42/chapter-IV/subchapter-G/part-493/subpart-K/subject-group-ECFRc96daead380f6ed/section-493.1282) (b)(2)) | Fresh evidence before release, a hold on output, and a look-back to the last good run, which is the "mark" step | Human laboratory process; no model provider |
| Nuclear power (US) | A missed surveillance raises an unverified operability question. In 1987 the regulator judged it overly conservative to assume equipment inoperable after a missed test, and allowed up to 24 hours to perform it ([NRC Generic Letter 87-09](https://www.nrc.gov/reading-rm/doc-collections/gen-comm/gen-letters/1987/gl87009.html)) | The same idea of an overdue check as a condition not met | A documented warning: an automatic presumption caused unnecessary shutdowns and was relaxed with a grace period |
| Aviation (US) | No IFR flight on VOR navigation unless the receiver was checked within the preceding 30 days, with date, place, error and signature recorded ([14 CFR 91.171](https://www.law.cornell.edu/cfr/text/14/91.171)); no acting as pilot in command without a flight review within 24 calendar months, endorsed by an authorized instructor ([14 CFR 61.56](https://www.law.cornell.edu/cfr/text/14/61.56)) | Authority lapses without a recent check recorded by someone other than the person or device checked | A fixed calendar period, not one tied to dependency change |
| Drug manufacturing (US) | Validation of computerized systems on line with actual inputs, at least three separate runs, revalidation when programs change, and vendor certification alone judged inadequate ([FDA inspection guide, February 1983](https://www.fda.gov/iceci/inspections/inspectionguides/ucm074869.htm)) | Tests under real operating conditions, independent review, distrust of the supplier's word | Revalidation is triggered by change, not by time; no stop rule |
| Functional safety | Periodic proof tests reveal dangerous hidden failures; the probability that such a failure has occurred grows with time since the last test ([HSE guidance](https://hse.gov.uk/foi/internalops/og/og-00054.htm); IEC 61508, full text not consulted) | The time dependence of undetected failure | A probability model, not a binary state; not defined for AI agents |

The nuclear case matters as much for its warning as for its rule. It is the reason this note leaves the period, the fallback and the grace for transient errors to the operator's risk analysis instead of fixing them.

## Agent-related work

Recent work covers single parts of the rule, often per action or per claim. All IETF documents below are individual Internet-Drafts, not working group documents or standards; versions and dates are as read on 5 December 2026.

| Work | What it does | How it differs |
| --- | --- | --- |
| [draft-sato-agent-accountability-refarch-02](https://datatracker.ietf.org/doc/html/draft-sato-agent-accountability-refarch-02) (24 Nov 2026) | Treats an attempted action with no independently observed effect within a declared confirmation window as an alarm state | Accountability for single actions; leaves the correctness of the agent's decisions out of scope; does not say how to choose the window |
| draft-das-agentic-payments-receipt-gate-00 (3 Dec 2026) | Releases wider payment authority only after an independent observer's receipt of a smaller real effect | A gate per payment before the next action; not a period for the agent as a whole |
| [draft-piehl-agent-rule-provenance-00](https://datatracker.ietf.org/doc/draft-piehl-agent-rule-provenance/) (Oct 2026) | The executing component blocks a consequential action immediately before it runs if any check fails; a capped degraded mode records its actions as exceptions | The closest precedent for point-of-action enforcement and a marked degraded mode; checks rule provenance, not correct work |
| [draft-yossif-agent-mandate-problem-00](https://datatracker.ietf.org/doc/html/draft-yossif-agent-mandate-problem-00) (22 Jul 2026) | Asks that a party other than the agent can decide, without consulting it, whether an action is within the mandate; an action whose binding cannot be verified is not treated as authorized | Fail-closed per action, for authority; nothing on whether the agent still works |
| [draft-krausz-verification-state-03](https://datatracker.ietf.org/doc/draft-krausz-verification-state/) (1 Oct 2026) | Uncertainty about a factual claim the agent relies on halts the action | Applied to claims, not to the agent's own work |
| [draft-konda-agentproto-evaluation-state-03](https://datatracker.ietf.org/doc/draft-konda-agentproto-evaluation-state/) (26 Nov 2026) | Defines "stale" as a state of a single input whose age exceeds its freshness bound | Per input; a possible format for marks |
| [draft-liang-agent-health-state-00](https://datatracker.ietf.org/doc/draft-liang-agent-health-state/) (Jun 2026) | Health states derived from request outcomes, including unknown; with unknown status, consumers proceed with default behaviour | The opposite default: absence of evidence is treated as no reason to stop |
| [draft-mcguinness-oauth-mission-02](https://datatracker.ietf.org/doc/html/draft-mcguinness-oauth-mission) (2 Nov 2026) | A Mission stops issuing tokens on revocation or expiry; broader authority needs a new approval | Permission ends; whether the agent still works is not addressed |
| [Chishti, Oyinloye and Li](https://arxiv.org/abs/2604.27789) (30 Apr 2026) | Production contracts, regression tests by risk category and compatibility gates for silent updates of hosted models | Names the same failure class; gates updates at adoption time, with no period, presumption or marking |
| [Proof-or-Stop](https://arxiv.org/abs/2607.14890) (16 Jul 2026) | A coding agent may move work to states such as reviewed or ready to merge only with fresh, verifiable evidence; its outputs are treated as claims | Per lifecycle transition of a coding task; not a period for the agent |
| [Wu, fail-plausible observer](https://arxiv.org/pdf/2610.05981) (Oct 2026) | A daily, read-only observer checks outputs for plausible-looking failures; each detector must be shown to be necessary | An independent verifier that can fail; it does not withhold actions or mark outputs |
| Monitoring practice: [agentic-patterns.com](https://www.agentic-patterns.com/patterns/dead-mans-switch-for-scheduled-agent-jobs), [workproof](https://pypi.org/project/workproof/), [stillsane](https://github.com/msanket9/stillsane), [AAIF blog](https://aaif.io/blog/exit-0-is-not-success-monitoring-a-fleet-of-long-running-agents) (24 Nov 2026) | Alerts when a scheduled job stops checking in; drift canaries; exit code 0 treated as insufficient | Mostly liveness or alerting; no withheld authority, no marks |
| [Naude, fail-closed dead-switch](https://github.com/twigglits/agent-containment-dead-switch) (Sep 2026) | Contains an agent during cyber-capability evaluations; a short permission lease that is not renewed stops it | Closest in name and in fail-closed design; the trigger is an expired lease, not missing proof of correct work |
| [US 12,602,527 B2](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12602527) (Aixplain; application published 9 Apr 2026, granted 14 Apr 2026) | Tests agents in a simulated environment that replaces external tools; uses live outputs to keep the simulator faithful | Isolated from the real tools by design; no withheld authority, no marks |
| [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111.html) must-revalidate; [RFC 5861](https://www.rfc-editor.org/rfc/rfc5861.html) (HTTP) and [RFC 8767](https://www.rfc-editor.org/rfc/rfc8767.html) (DNS) | A stale HTTP response must not be reused until validated; RFC 5861 and RFC 8767 allow stale data to be served for a limited time when refresh fails | Stored data, not a process that acts; RFC 5861 and 8767 are precedents for a time-limited degraded mode |
| [RFC 9334](https://www.rfc-editor.org/rfc/rfc9334.html) | Evidence must be fresh; measurements can cover software and firmware, compared with reference values | Attests what is running, not whether its output is correct; a model for recording the deployed version |
| EU AI Act, Regulation (EU) 2024/1689, consolidated text of 27 Jul 2026 ([art. 14](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-14), [15](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-15), [26](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-26), [72](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-72)) | For high-risk systems: a stop control (14(4)(e)); resilience, including fail-safe plans (15(4)); deployer monitoring and suspension when a risk appears (26(5)); active post-market monitoring (72(2)) | No period after which fresh evidence is required, and no marking of outputs; high-risk systems only |
| [NIST AI 600-1](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) | Continuous monitoring of third-party generative AI in deployment (GV-6.2-004); testing of rollover and fallback (GV-6.2-006); reviewed criteria for deactivation (MG-2.4-004) | No period, no withheld authority by default |

## Contribution

No single part of the rule is new. Fresh evidence, fail-closed checks at the point of action, degraded modes and staleness marks all exist, as the two previous sections show. The claim of this note is narrower: to the author's knowledge, as of 5 December 2026, no published work combines them in one rule for AI agents, namely:

1. a verification period declared for each capability of the whole agent, not for a single action, input or claim;
2. a presumption that turns missing evidence into an assurance state, UNVERIFIED, that withholds consequential actions, rather than into an alert or a diagnosis;
3. evidence defined by five testable conditions, including the production path with the deployed version and a verifier shown to reject a known-bad case;
4. enforcement by an external component at the point of action, so that a dead monitor leaves the agent without authority;
5. marking of outputs produced since the last valid record, with a declared safe state chosen by the operator;
6. a silent change by the model provider as the failure class the rule exists for.

The search behind this claim covered IETF Internet-Drafts, arXiv, regulation and public repositories, but it is not exhaustive, and the claim is offered so that it can be refuted. Pointers to earlier work that combines these elements are welcome.

**The author's earlier work.** The enforcement part of the rule comes from [Hardstop](https://github.com/frmoretto/hardstop), an open-source tool by the author, first released on 17 January 2026 (version 1.0.0, CC BY 4.0; archived from version 1.4.10 at [doi:10.5281/zenodo.24857110](https://doi.org/10.5281/zenodo.24857110)). Hardstop is a pre-execution hook that checks every shell command and file read of an AI coding agent before it runs. It is fail-closed by design: if its own check fails (timeout, missing component, invalid or unparseable verdict), the command is blocked, not allowed. It logs every decision, and its bypass is an explicit, counted override for the next one or more commands. These are the properties this note requires at the point of action: an external component, a dead check that leaves the agent without authority, and recorded, limited overrides. Hardstop judges each command, not whether the agent still works; the dead agent switch extends the same fail-closed stance from single actions to the agent's evidence of correct work over time.

**On the name.** "Dead agent switch" echoes the dead man's switch, which fires when its holder stops acting. The analogy is partial: this switch fires when evidence of correct work stops arriving, even if the agent is still active. The name is provisional and may change in a later version. Other projects use similar names for different mechanisms, including a fail-closed containment lease (see the previous section) and a Solana project called "Dead Agent's Switch" unrelated to this rule.

## Mandate and dry run

To make the rule testable, an operator writes one declaration per capability. The example below is the declaration for the dedicated-copy agent as it runs after 5 December 2026; the values are the author's, chosen for a small system, and are not recommendations.

| Field | Dedicated-copy agent |
| --- | --- |
| Capability | Turn a person's command into a dedicated copy of a document and send it to the named recipient |
| Consequential actions | Sending the copy; writing to the log that others read |
| Cases | 18 known commands with expected outcomes written by the operator, including exact addresses and at least one command that must be refused |
| Production path | Same model identifier, provider route, deployed version, prompts and tools as production; caches bypassed; returned model identifier stored |
| Verifier | A separate script compares results with the expected outcomes; the model's own report is ignored |
| Known-bad case | A case with a wrong expected address, which the verifier must reject in every run |
| Pass rule | All 18 cases pass in one run; any failure counts as a failed check |
| Period P | 24 hours, and a check immediately before each send |
| Safe state | Withhold sends; the person is told the copy is held |
| Mark | Copies prepared since the last valid record are held, not sent |
| Alert | A message to the operator on a channel the agent does not use |
| Override | The operator, for one named send, recorded with a reason |

**Dry run on the four cases.** Applied after the fact, the rule would have behaved as follows. This is a reading of the published reports, not a measurement.

- **Dedicated-copy agent.** With a daily check containing a discriminating case, the capability would have turned FAILED at the first run after the provider's change, and sends would have been withheld. The time of the change is unknown, so the gain in detection time cannot be stated.
- **Near miss.** The 16-case series passed: the capability would have stayed VALID and the miscopied address would have reached the send step, where the separate verbatim check blocked it. The rule adds nothing here unless condition 1 is met by cases that check the exact string, which is what the 18-case series now does.
- **ArXiParse.** A check that records the deployed version would have shown that eight versions had not reached production, turning the capability UNVERIFIED when the record no longer matched the expected version. A check without the version would have passed against the old deployment.
- **Changelog watcher.** A record measured at the end of the chain (the public changelog contains the latest version) would have failed within the first period after the first unmerged pull request. Since 5 December the workflow opens an issue and fails its run when a record pull request stays open for 7 days; this is a partial application, with a period but no withheld action, because the watcher has none to withhold.

## Limitations

- **Evidence covers only the declared cases.** A valid record shows that the tested behaviours still work. It does not show correctness on other inputs, as the near miss illustrates, and cases tuned to pass can drift away from real use.
- **Independence is hard to achieve.** A verifier that uses the same provider, credentials or infrastructure as the agent can fail with it. Condition 3 asks for independence as far as practical, which leaves room for judgement.
- **The rule has costs.** Checks against the real service cost money and calls, a shared provider outage can stop many agents at once, and withholding actions can itself cause harm where stopping is not safe. The note leaves these trade-offs to the operator, which also means it gives no guidance on choosing P.
- **Enforcement needs a point of action.** Many agents act through tools that have no gateway in front of them. Where nothing outside the agent sits before the effect, the rule cannot be enforced as written.
- **The evidence base is small.** The four cases come from the author's own systems, over a few days, and were written up by the author. The detection gains described are counterfactual, not measured.
- **Marking does not reach everything.** Outputs that have already left, or that downstream systems do not read marks for, stay unmarked; correction notices depend on knowing the recipients.
- **Not reviewed by peers.** The note has been through adversarial reviews by AI models, with each point checked against its source, but not through peer review.

## Open questions and research scope

1. **Choosing P.** How should a period be derived from the rate of change of a capability's dependencies and the cost of an undetected failure? Functional safety links test intervals to failure probability; nothing comparable exists for hosted models.
2. **Detecting provider change.** Can a provider signal, such as a returned model identifier or a change notice, invalidate a record reliably, or must every change be assumed silent?
3. **A format for records and marks.** Could a verification record and a "not re-validated" mark be expressed in existing formats, for example attestation evidence as in RFC 9334 or a per-input staleness state as in draft-konda-agentproto-evaluation-state, so that they cross organisational boundaries?
4. **Marks across agents.** When one agent's output feeds another, how far should a mark propagate, and who decides?
5. **Correlated stops.** What grace rules limit fleet-wide stops during a provider outage without hiding real drift?
6. **Fit with regulation.** Can the rule serve as evidence of monitoring and fail-safe planning under the EU AI Act for high-risk systems, and of deactivation criteria under NIST AI 600-1? This note makes no legal claim.

The author welcomes incident reports in the format of the published collection, especially cases where a liveness check stayed green while the work was wrong, and counter-examples where the rule would have caused more harm than it prevented.

## References, revision history, licence

**Incident reports.** Marinoni Moretto, Francesco (2026). *Agent incident reports*, version 1.1. Zenodo. [doi:10.5281/zenodo.24856444](https://doi.org/10.5281/zenodo.24856444). Source: [github.com/frmoretto/agent-incident-reports](https://github.com/frmoretto/agent-incident-reports).

**Works cited.**

- Advani (2026). [arXiv:2606.09863](https://arxiv.org/abs/2606.09863).
- Chen, L., Zaharia, M., Zou, J. (2023). How is ChatGPT's behavior changing over time? [arXiv:2307.09009](https://arxiv.org/abs/2307.09009v3).
- Chishti, Oyinloye, Li (2026). [arXiv:2604.27789](https://arxiv.org/abs/2604.27789).
- Gao, Liang, Guestrin (2024). [arXiv:2410.20247](https://arxiv.org/abs/2410.20247v2).
- Proof-or-Stop (2026). [arXiv:2607.14890](https://arxiv.org/abs/2607.14890).
- Wu (2026). [arXiv:2606.14589](https://arxiv.org/abs/2606.14589); fail-plausible observer, [arXiv:2610.05981](https://arxiv.org/pdf/2610.05981).
- IETF Internet-Drafts and RFCs as linked in the section on agent-related work.
- US regulation: 42 CFR 493.1256 and 493.1282; 14 CFR 61.56 and 91.171; NRC Generic Letter 87-09; FDA, Guide to inspection of computerized systems in drug processing (1983); HSE operational guidance on proof testing.
- Regulation (EU) 2024/1689 (AI Act), consolidated text of 27 July 2026; NIST AI 600-1.

All links were checked on 5 December 2026.

**Revision history.**

- Version 1.0, 5 December 2026: first draft, circulated for adversarial review and not deposited.
- Version 1.1, 5 December 2026: rewritten after five adversarial reviews by AI models, with each point checked against its source. Main changes: UNVERIFIED defined as an assurance state rather than a presumption of failure; five conditions for a valid record; enforcement at the point of action; declared safe state with fallback, marks and alerts; overrides and transient errors; a fourth case (handoff stall); precedents outside AI; corrected readings of several Internet-Drafts and of RFC 8767; a narrower contribution claim.

**Licence.** This note is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It was drafted with the help of AI tools; the author is responsible for its content and checked the sources cited.

**Cite as.** Marinoni Moretto, Francesco (2026). *The Dead Agent Switch: withdrawing an AI agent's authority when fresh proof of correct work is missing.* Technical note, version 1.1. Zenodo. DOI to be assigned on deposit.

**Comments.** Corrections and pointers to earlier work are welcome through the incident reports repository.
