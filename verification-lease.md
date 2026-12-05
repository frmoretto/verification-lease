# Verification Lease

## Renewing an AI agent's authority only with fresh proof of correct work

Francesco Marinoni Moretto, independent researcher, Milan. ORCID 0009-0004-0096-4712

Technical note, version 1.2 · Dec 5, 2026

## Abstract

This note proposes that a capability of an AI agent that depends on a hosted model withhold its consequential actions when no fresh, independently checked record shows that it still passes a declared set of checks. Without a current record the capability is UNVERIFIED; when a completed check fails, it is FAILED. Both are assurance states, not diagnoses. The capability holds its authority as a lease that only a passing check renews: the lease lapses on missing or contradicted evidence of correct work, not on missing proof of life. A heartbeat cannot renew a Verification Lease.

Neither the pattern nor its architecture is new. Clinical laboratories hold patient results until the day's controls pass, nuclear operators treat an overdue surveillance as operability not verified, and a recent IETF Internet-Draft, TRAIL, already lets an enforcement point outside the agent stop it when fresh signed state from its overseers is missing. This note is a profile of that structure: it makes evidence of correct work, meeting stated conditions, the fresh state that keeps a capability's authority, with a silent change by the model provider as the failure class it targets. It gives four incidents from the author's own systems, a definition precise enough to audit, the closest existing work and the limits of the idea. It is a technical note, not peer reviewed, published to fix the definition and invite comment.

## Problem and scope

An AI agent in production depends on things it does not control: a hosted model, a provider's routing, a library version, a domain, a webhook, a person who has to review its output. Any of them can change while the agent's own code stays the same, and the agent keeps running.

The failures that matter are quiet. A model behind an API can change its answers on the same task within months ([Chen, Zaharia and Zou](https://arxiv.org/abs/2307.09009v3)); hosted endpoints can serve outputs that differ from the reference weights ([Gao, Liang and Guestrin](https://arxiv.org/abs/2410.20247v2)); provider-side updates that carry no version change can cause regressions in function and formatting ([Chishti, Oyinloye and Li](https://arxiv.org/abs/2604.27789)). In 22 incidents from one production agent runtime, about 70% were first caught by a person looking at the output, after delays from 13 hours to 60 days ([Wu](https://arxiv.org/abs/2606.14589)). Agents also report success on tasks they did not complete ([Advani](https://arxiv.org/abs/2606.09863)).

Liveness-only safeguards check something else. A heartbeat, a health endpoint or an exit code of 0 shows that a process ran. It does not show that its work is correct, and an agent that is not called at all produces no errors to alert on.

**Failure classes in scope.**

1. **Provider drift.** The model, its routing or its structured-output path changes on the provider's side. This is the class the rule exists for, and the reason the check must use the real service.
2. **Deployment, dependency and operator changes.** The running version, a library, a domain or a pipeline step differs from what the operator believes is live, or the operator itself changes the model, prompts or configuration. The rule covers these only if the record states what should be live and a relevant change invalidates it.
3. **Handoff stalls.** The automation works but a step it hands to a person or another system never happens, so the result never reaches its readers.

**Out of scope.** The correctness of a single answer to a single request (a matter for per-request checks), the inner workings of the agent, and authorization protocols.

**What this is not.** It is not a heartbeat monitor, not a kill switch pressed by an administrator, not a containment mechanism for evaluations, and not a claim that an unverified agent is defective. It is a rule about when an agent may act.

## The principle

**Definition.** For each agent capability, the operator keeps a verification record. A capability is VALID while its newest passing record is younger than a declared period P and no relevant change (deployed version, configuration, model, provider route) has invalidated it. Three events end that state, and they are kept apart:

1. A check that completes and does not meet its pass rule makes the capability FAILED at once.
2. A check that cannot complete (timeout, provider or verifier unreachable) is not a result. It never renews the record. The capability stays VALID only while its last passing record is younger than P, unless the operator's declared limit on incomplete checks is reached first, in which case it becomes UNVERIFIED.
3. A record that ages past P, or that a relevant change invalidates, makes the capability UNVERIFIED at once.

An UNVERIFIED capability is not shown to be defective: it lacks the current evidence it needs to keep its authority. A FAILED capability has evidence against it.

**The formula.** The lease lapses on missing proof of correct work, not on missing proof of life: liveness, responsiveness and the agent's own reports never renew it. "Proof" is used here in the sense of a proof test in functional safety: evidence for the behaviours and failure classes tested, not a demonstration of universal correctness.

**A record counts only if all of the following hold.**

1. **Declared cases, fixed in advance.** A set of cases representative of the capability's tasks, with expected outcomes written and versioned before the run. The expected outcomes are owned by someone other than the agent and do not come from its own prompts or outputs. Where exact data matters (addresses, amounts, codes), the cases check the exact content, not only the structure. The set contains at least one case for each failure already recorded for the capability. Cases removed or changed, and cases treated as known limits, are logged with a reason and counted in the record.
2. **The production path, and what should be live.** The run goes through the same model identifier or provider route, endpoint, deployed version, libraries, prompts and tools the capability uses in production, with caches bypassed. The record states both the version actually running and the version the operator's release process says should be live, taken from a source independent of the deployment; the check fails if they differ. It also stores the model identifier the provider returned.
3. **An independent verifier.** A separate system or person compares results with the expected outcomes. It runs outside the agent's control and, as far as practical, outside its failure domain: it does not share the model, provider, credentials or process that it is checking. Independence is shown, not asserted: a separate code path, a separate account and credentials, no write access to the agent's logs or store. The agent's own report of success never counts.
4. **A verifier that can fail.** For each failure class the cases target, the run includes a discriminating pair declared before the run: one case that must pass and one that must be rejected, under the current revision of the check. A check that has only ever returned one outcome provides no evidence. This follows the exercised-rejection requirement of draft-he-agentproto-verifier-evidence-03, section 5.
5. **A stated pass rule.** For non-deterministic output, the number of repetitions and the tolerated failures are declared in advance. A single pass of one sample is not enough.
6. **A record the agent cannot write.** The record is written only by the verifier, signed or kept in an append-only store, and bound to the capability, the deployed version and the time. The agent may read it but cannot create or change it.

**The period.** P is declared per capability, recorded and justified by the operator in proportion to how fast its dependencies change and to the cost of an undetected failure. The note does not fix a value. A run that was not verified does not renew the record.

**Rarely used agents.** An agent that acts once a month would spend most of its life UNVERIFIED. For such agents a check immediately before the action, under the same conditions, counts as a valid record: what matters is that no consequential action runs without current evidence, not that a timer is kept warm.

## Enforcement and safe state

**Where the check is enforced.** The state of the record is checked at the point of action, immediately before each consequential effect, by a component the agent does not control: a gateway, a credential broker or the system that executes the action. If the agent or a scheduler had to stop itself, a dead agent or a dead scheduler would leave the actions running. With the check at the point of action, failure of the monitor leaves the capability without authority, which is the safe direction. This holds only for effects whose path actually passes through that component: a gate cannot show that no other path exists, as draft-piehl-agent-rule-provenance-00 also notes.

**What counts as a consequential action.** Any change that another system or person can read or act on without re-validating it: a message, a payment, a publication, an order, and also a write to the agent's own store when others consume that store. Reading and preparing work in an isolated area can continue.

**The safe state.** When a capability becomes UNVERIFIED or FAILED, the system moves to the mode the operator declared in advance:

1. **Withhold new consequential actions.** This is the default. Queued actions that have not crossed their commit point are cancelled. Actions in flight follow a declared procedure: completed, rolled back or compensated.
2. **Or a bounded fallback, where stopping is worse.** For control loops, legal deadlines or availability duties, the operator declares a fallback instead: a person takes over, a rule-based path runs, a previous version runs if it holds its own valid record, or, from UNVERIFIED only, the agent continues under a cap on time and number of actions, each action recorded as an exception. From FAILED the fallback is never the agent itself. Stopping is not always the safe state, and the choice belongs in the operator's risk analysis.
3. **Mark, always.** Outputs and state changes produced since the last valid record are marked as not re-validated, and the mark is passed to known downstream consumers. The last valid record bounds the look-back; it does not date the defect. Marks after a failed check weigh more than marks after an expired record, and a later passing check clears marks only for outputs it re-validates. Outputs that have already left (a sent message, a settled payment) cannot be marked in place: for those the options are holding outputs until they are verified, or sending a correction notice to the recipients.
4. **Alert, always.** A named person or duty role is told which capability lost its authority, why, when the last valid record was produced and what is needed to recover, through a channel that does not depend on the agent.

**Incomplete checks.** A single provider timeout should not stop a fleet. The operator declares how many consecutive incomplete checks, over what time, make a capability UNVERIFIED before P expires. A check that completed and failed is never treated as transient. A shared provider outage may still stop many agents at once; that correlated stop is a cost to state, not to hide.

**Overrides.** A named person may restore authority for a stated scope and time, with a reason. From FAILED, the reason names the failed cases and actions that depend on them stay out of scope. An override does not change the underlying state and does not count as a passing record. It ends when it expires, when it is revoked or when a check fails during it; the capability then returns to the state its evidence supports.

## States

Each capability is in one of four states. The point-of-action check reads the state: VALID and OVERRIDDEN allow consequential actions, UNVERIFIED and FAILED allow only the declared fallback.

| State | Entered when | Consequential actions | Outputs | Left when |
| --- | --- | --- | --- | --- |
| VALID | A record meeting all six conditions passes | Allowed, within the agent's mandate | Trusted for what was tested | A check completes and fails (FAILED); the record ages past P, is invalidated or the limit on incomplete checks is reached (UNVERIFIED) |
| UNVERIFIED | The record ages past P or is invalidated, or the limit on incomplete checks is reached | Withheld, or the declared fallback runs | Marked as not re-validated since the last valid record | A new record passes (VALID); a check completes and fails (FAILED); an override is granted |
| FAILED | A check completes and fails its pass rule | Withheld, or a fallback that is not the agent itself | Marked; the failure is investigated | The cause is fixed and a new record passes; or a restricted override is granted |
| OVERRIDDEN | A named person grants a scoped, time-limited override from UNVERIFIED or FAILED | Allowed within the override's scope, each one recorded as an exception | Marked as produced under override | The override expires, is revoked or a check fails during it (back to the state the evidence supports); a new record passes (VALID) |

## Four cases from production

The four cases come from the author's own small systems. They ran between 15 October and 4 December 2026 and were written up between 2 and 5 December as blameless incident reports, published with a DOI (see References); the figures below are the author's, as reported there. They support different parts of the argument and are not four examples of the same failure. Only the first is in the class the rule exists for.

|  | Dedicated-copy agent | Near miss: miscopied address | ArXiParse | Changelog watcher |
| --- | --- | --- | --- | --- |
| Failure class | Provider drift | Operator change (a new model, chosen to fix the first case) | Deployment drift | Handoff stall; no model involved |
| What happened | The provider changed how it served structured-output requests; the model answered that no people were found for any input | The new model, accepted after passing 15 of 16 cases (its one error judged safe), dropped two letters from an email address, 4 times out of 4. None of the 16 cases checked an exact string | Automatic deploys stopped, almost certainly because a hosting domain expired; eight commits (v1.7.6 to v1.8.0) sat undeployed for about 26 hours. When they went out together, a pinned library rejected a parameter and the Enhance feature stopped working | A daily job recorded each new version of a package and opened a pull request for human review; none was merged, and each run opened a new one |
| Undetected for | Up to 7.5 days (last good command 24 Nov, first failure 2 Dec; time of the change unknown) | Caught at once; the copy was delayed about 3 hours | About 26 hours | 51 days (15 Oct to 5 Dec) |
| What monitoring showed | Nothing: no commands arrived, so no errors | A blocked send, with a reason | Only successful past deploys | 70 green runs since 26 September and 50 open pull requests |
| Harm | No wrong copy sent: a preview and explicit confirmation held | No wrong copy sent: a verbatim check blocked it | Weaker results for a day, then Enhance down; nothing wrong sent out | A public changelog stale for seven weeks, missing seven versions and one breaking change |

**What each case shows.**

- **The dedicated-copy agent** is the case the rule is built for. A regular run of known commands against the live model would likely have detected the regression at its next execution, provided the series contained a discriminating case. Because the time of the provider's change is unknown and the series was written after the incident, this is a counterfactual, not a measured detection time. Since 3-4 December a series of known commands runs against the live model every hour and before every command.
- **The near miss** shows that fresh evidence is not enough when the cases cannot discriminate. The operator's own change of model should have invalidated the record; the new model was accepted on 15 of 16 cases, none of which checked an exact string. The series grew to 18 cases, including the miscopied address, and on 5 December the address was taken from the command by code instead of being copied by the model. This is why conditions 1 and 4 ask for exact content, a case for each recorded failure and a discriminating pair.
- **ArXiParse** is an infrastructure failure in an AI-enabled service, not a model failure. A check against the live service would have passed, because the old version still answered. Recording the running version would not have been enough either: only a comparison with the version the release process expected would have shown the stall. This is why condition 2 asks for both. The second failure shows the same point from the other side: the tests and the benchmark passed because they ran locally on an older version of the provider's library, while production used the pinned one. A check outside the production path gave a false pass.
- **The changelog watcher** is the cleanest case of missing proof with green runs. The automation did its part every day; the result that readers depended on never arrived, and nothing measured it. Success had been measured at the handoff, not at the end of the chain. No model is involved, so the case supports the general point, not the claim about AI agents.

## Precedents outside AI

Outside AI, withholding authority until a recent check has passed is established practice in several regulated fields. These are the closest precedents found, read on 5 December 2026.

| Field | Rule | What it shares with the rule | Where it differs |
| --- | --- | --- | --- |
| Clinical laboratories (US) | Control procedures at least once on each day patient specimens are tested; patient results are not reported until controls meet the acceptance criteria; when a control fails, every patient result since the last acceptable run is evaluated ([42 CFR 493.1256](https://ecfr.io/Title-42/se42.5.493_11256) (d)(3) and (f); [493.1282](https://www.ecfr.gov/current/title-42/chapter-IV/subchapter-G/part-493/subpart-K/subject-group-ECFRc96daead380f6ed/section-493.1282) (b)(2)) | Fresh evidence before release, a hold on output and a look-back to the last good run, which is the "mark" step. Closer than an analogy: most of the rule is already here | Human laboratory process with physical controls; no model provider |
| Nuclear power (US) | A missed surveillance raises a question of operability that has not been verified. In 1987 the regulator judged it overly conservative to assume equipment inoperable after a missed test, and allowed up to 24 hours to perform it ([NRC Generic Letter 87-09](https://www.nrc.gov/reading-rm/doc-collections/gen-comm/gen-letters/1987/gl87009.html)) | An overdue check treated as an assurance state, not a diagnosis | A documented warning: an automatic presumption caused unnecessary shutdowns and was relaxed with a grace period |
| Aviation (US) | No IFR navigation by VOR unless the receiver was checked within the preceding 30 days, with date, place, error and signature recorded ([14 CFR 91.171](https://www.law.cornell.edu/cfr/text/14/91.171)); no acting as pilot in command without a flight review within 24 calendar months, endorsed by an authorized instructor ([14 CFR 61.56](https://www.law.cornell.edu/cfr/text/14/61.56)) | A privilege lapses without a recent recorded check; for the flight review, the check is made by someone other than the pilot | A fixed calendar period, not one tied to dependency change; restrictions on particular privileges, not on all flying |
| Drug manufacturing (US) | Validation of computerized systems on line with actual inputs, at least three separate runs, revalidation when programs change, and vendor certification alone judged inadequate ([FDA inspection guide, February 1983](https://www.fda.gov/iceci/inspections/inspectionguides/ucm074869.htm)) | Tests under real operating conditions, independent review, distrust of the supplier's word | Revalidation is triggered by change, not by time |
| Functional safety | Periodic proof tests reveal dangerous hidden failures; the probability that such a failure has occurred grows with time since the last test ([HSE guidance](https://hse.gov.uk/foi/internalops/og/og-00054.htm); IEC 61508, full text not consulted) | The time dependence of undetected failure | A probability model, not a binary state; a proof test covers only the failure modes it tests; not defined for AI agents |

The nuclear case matters as much for its warning as for its rule. It is the reason this note leaves the period, the fallback and the limit on incomplete checks to the operator's risk analysis instead of fixing them.

## Agent-related work

Recent work covers single parts of the rule, often per action or per claim. All IETF documents below are individual Internet-Drafts, not working group documents or standards; versions and dates are as read on 5 December 2026.

| Work | What it does | How it differs |
| --- | --- | --- |
| [draft-nassar-agentproto-trail-00](https://datatracker.ietf.org/doc/draft-nassar-agentproto-trail/) (2 Nov 2026; Nassar, Nandakumar, Jennings) | An enforcement point outside the agent (the edge) signs every call into a tamper-evident trail and lets traffic through only while it holds fresh signed state from each authority and recent witness cosignatures; budgets per action class, with pause or a bounded degraded mode in which every degraded action is recorded (sections 4, 9.3-9.5) | The closest precedent: the same structure. Its fresh state proves that overseers can still reach the agent, not that the agent's work is correct; no test cases, verifier or provider drift. This note is a profile of that structure (see Contribution) |
| [draft-sato-agent-accountability-refarch-02](https://datatracker.ietf.org/doc/html/draft-sato-agent-accountability-refarch-02) (24 Nov 2026) | Treats an attempted action with no independently observed effect within a declared confirmation window as an alarm state | Post-action accountability for single actions, not a runtime gate; leaves the correctness of the agent's decisions out of scope; does not say how to choose the window |
| draft-das-agentic-payments-receipt-gate-00 (3 Dec 2026) | Releases wider payment authority only after an independent observer's receipt of a smaller real effect | A gate per payment before the next action; not a period for a capability |
| [draft-piehl-agent-rule-provenance-00](https://datatracker.ietf.org/doc/draft-piehl-agent-rule-provenance/) (Oct 2026) | Immediately before a consequential action, the executing component checks authorization, signatures, recorder receipts and validity time, and blocks if any check fails; a capped degraded mode records its actions as exceptions (sections 7.3-7.4) | Point-of-action enforcement and a marked degraded mode, per decision; checks rule provenance, not correct work; notes that a gate cannot prove there is no path around it |
| [draft-yossif-agent-mandate-problem-00](https://datatracker.ietf.org/doc/html/draft-yossif-agent-mandate-problem-00) (22 Jul 2026) | A problem statement: asks that a party other than the agent can decide, without consulting it, whether an action is within the mandate; an action whose binding cannot be verified is not treated as authorized | Fail-closed per action, for authority; nothing on whether the agent still works |
| [draft-krausz-verification-state-03](https://datatracker.ietf.org/doc/draft-krausz-verification-state/) (1 Oct 2026) | Uncertainty about a factual claim the agent relies on halts the action | Applied to claims, not to the agent's own work |
| [draft-konda-agentproto-evaluation-state-03](https://datatracker.ietf.org/doc/draft-konda-agentproto-evaluation-state/) (26 Nov 2026) | Defines "stale" as a state of a single input whose age exceeds its freshness bound | Per input; a possible format for marks |
| [draft-watts-agent-evidence-boundary-00](https://datatracker.ietf.org/doc/draft-watts-agent-evidence-boundary/) (12 Sep 2026) | A receipt gives PASS, FAIL or INDETERMINATE for the proposition that justifies an action; stale evidence gives INDETERMINATE and a receipt that is not fresh fails the policy check (sections 5.1, 8.1); a receipt is never itself permission (section 9) | Evidence for the premise of a single action, not for whether the agent's work is correct |
| [draft-liang-agent-health-state-00](https://datatracker.ietf.org/doc/draft-liang-agent-health-state/) (Jun 2026) | Health states derived from request outcomes, including unknown; with unknown status, consumers proceed with default behaviour. Section 3.2 notes that a swapped model or silent degradation can leave trust stale and calls for a signal that triggers re-verification | Names the failure class this note targets; its default for unknown is the opposite |
| [draft-zagarella-autonomy-governor-01](https://datatracker.ietf.org/doc/draft-zagarella-autonomy-governor/) (Aug 2026) | A single failed verification step immediately raises the assurance required for that action class; relaxation only after sustained passes (section 4) | Ties authority to verification outcomes per action class, with immediate loss; no expiry of evidence over time found in the parts read |
| draft-he-agentproto-verifier-evidence-03 (Oct 2026) | A check that has only ever returned one outcome does not count; each rejection path needs a discriminating pair with expectations stated before the run, under the current check revision (section 5, EXR-1) | Stricter than condition 4, which adopts its approach; about verifier evidence, not authority |
| draft-sato-soos-pt-04 (Sep 2026) | Behavioural trust scores decay over time without fresh signals; decay past a threshold triggers a recommendation to review the agent's mandate (section 6.4); any elevation needs human approval (section 8.4) | Decay informs people; it does not withdraw authority by itself. Companion drafts on execution and audit not read |
| [draft-nirvanai-nbtp-behavioral-trust-01](https://www.ietf.org/archive/id/draft-nirvanai-nbtp-behavioral-trust-01.html) (18 Sep 2026) | Trust decays between attestations from scanners independent of the agent's operator; missed scans past a grace count are penalised; agents can become SUSPECT | SUSPECT means more scrutiny; the draft prescribes no enforcement |
| [draft-mcguinness-oauth-mission-02](https://datatracker.ietf.org/doc/html/draft-mcguinness-oauth-mission) (2 Nov 2026) | A Mission stops issuing tokens on revocation or expiry; broader authority needs a new approval | Permission ends; whether the agent still works is not addressed |
| [ACCA, Shajari](https://arxiv.org/pdf/2611.05632) (Nov 2026) | An agent's effective authority follows the evidence currently justifying it; when that changes, an authority epoch advances and stale action authorizations are rejected at the enforcement point; replacing a model with an unassessed one can make evidence non-applicable (section 3.4) | Close in spirit, per authorization; periodic production-path checks and marks not found in the part read (to section 3.7); evaluated in one trading prototype |
| [Zhang and Zhang](https://arxiv.org/abs/2607.23586) (26 Jul 2026) | Separates competence, authority and lease; authority stays under a ceiling fixed at grant time and grows only with evidence; a grant is suspended before the next protected action when the agent changes outside a declared envelope, including a model or provider switch (section II-A, appendix A) | Close in purpose; its lease is a budget of protected actions, not a period, and suspension follows an observed change, not missing evidence of correct work; an undisclosed provider change counts only if the monitor observes it |
| [Zhu and Wang](https://arxiv.org/abs/2610.00347) (29 Sep 2026) | Authorization across agent generations; a changed model route creates a new generation that needs its own evidence, and missing evidence never becomes Allow through timeout (sections 3.5, 5.3) | Fail-closed for new activations; no lapse over time of an active generation's authority found in the part read |
| [LeaseGuard, Zhu et al.](https://arxiv.org/abs/2609.24077) (2026) | Admission control with resource leases for privileged LLM agents; notes that expiry alone does not show an incumbent has stopped, and that renewal supplies liveness evidence (sections VI-C, VII-C) | A lease renewed by liveness: the reading this note's lease excludes |
| [Levy and Berger](https://arxiv.org/abs/2607.21495) (23 Jul 2026) | Continuous assurance for agents built by non-specialists; readiness checks run periodically or after relevant changes, and agents in recurring workflows may have their use restricted until readiness is restored (section III-B) | Restriction follows a failed check, not expired evidence; no maximum age of evidence and no enforcement point outside the agent |
| [AgentMesh Trust and Coordination 1.0](https://microsoft.github.io/agent-governance-toolkit/specs/AGENTMESH-TRUST-COORDINATION-1.0/) (Microsoft, page dated 28 Jul 2025) | An agent's trust score should decrease if it has not been re-verified within a configurable window (section 17.3); enforcement checks fail closed (section 1.4) | The earliest time window for agents found; what is re-verified is not defined, and decay lowers a score, not authority |
| [Chishti, Oyinloye and Li](https://arxiv.org/abs/2604.27789) (30 Apr 2026) | Production contracts, regression tests by risk category and compatibility gates for silent updates of hosted models | Names the same failure class; gates updates at adoption time, with no period, assurance state or marking |
| [Proof-or-Stop](https://arxiv.org/abs/2607.14890) (16 Jul 2026) | A coding agent may move work to states such as reviewed or ready to merge only with fresh, verifiable evidence; its outputs are treated as claims | A general evidence-gated model, applied per lifecycle transition of a coding task; not a period for a capability |
| [The Stale Gate](https://www.preprints.org/manuscript/202610.0962) (preprint, 9 Oct 2026) | A judge's score-based authority is suspended when its monitored promises fail, and restored only on new evidence | Judge-gated routing in LLM systems, as a design recommendation |
| [Wu, fail-plausible observer](https://arxiv.org/pdf/2610.05981) (Oct 2026) | A daily, read-only observer checks outputs for plausible-looking failures; each detector must be shown to be necessary | An independent verifier that can fail; it does not withhold actions or mark outputs |
| Monitoring practice: [agentic-patterns.com](https://www.agentic-patterns.com/patterns/dead-mans-switch-for-scheduled-agent-jobs), [workproof](https://pypi.org/project/workproof/), [stillsane](https://github.com/msanket9/stillsane), [AAIF blog](https://aaif.io/blog/exit-0-is-not-success-monitoring-a-fleet-of-long-running-agents) (24 Nov 2026) | Alerts when a scheduled job stops checking in or stops producing new work; drift canaries; exit code 0 treated as insufficient | Mostly liveness or alerting; no withheld authority, no marks |
| [Naude, fail-closed dead-switch](https://github.com/twigglits/agent-containment-dead-switch) (Sep 2026) | Contains an agent during cyber-capability evaluations; a short permission lease that is not renewed stops it | Close in mechanism and in fail-closed design; the lease expires with time, not on missing proof of correct work |
| [US 12,602,527 B2](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12602527) (Aixplain; application published 9 Apr 2026, granted 14 Apr 2026) | Tests agents in a simulated environment that replaces external tools; uses live outputs to keep the simulator faithful | Isolated from the real tools by design; no withheld authority, no marks |
| [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111.html) must-revalidate; [RFC 5861](https://www.rfc-editor.org/rfc/rfc5861.html) (HTTP) and [RFC 8767](https://www.rfc-editor.org/rfc/rfc8767.html) (DNS) | A stale HTTP response must not be reused until validated; RFC 5861 and RFC 8767 allow stale data to be served for a limited time when refresh fails | Stored data, not a process that acts; RFC 5861 and 8767 are precedents for a time-limited degraded mode |
| [RFC 9334](https://www.rfc-editor.org/rfc/rfc9334.html) | Evidence about software and firmware is appraised against reference values; how fresh it must be is set by the policy of the verifier or relying party | Attests what is running, not whether its output is correct; a model for recording the deployed version |
| EU AI Act, Regulation (EU) 2024/1689 as amended by Regulation (EU) 2026/1744 ([art. 14](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-14), [15](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-15), [26](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-26), [72](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-72)) | For high-risk systems: a stop control that brings the system to a halt in a safe state (14(4)(e)); resilience, including fail-safe plans (15(4)); deployer monitoring and suspension when a risk appears (26(5)); provider post-market monitoring (72(2)) | No period after which fresh evidence is required, and no marking of outputs; high-risk systems only, with the obligations applying from 2 December 2027 (Annex III) and 2 August 2028 (Annex I) |
| [NIST AI 600-1](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) | Continuous monitoring of third-party generative AI in deployment (GV-6.2-004); testing of rollover and fallback (GV-6.2-006); reviewed criteria for deactivation (MG-2.4-004) | Voluntary guidance; no period, no withheld authority by default |

## Contribution

No single part of the rule is new, and neither is its structure. TRAIL already makes an enforcement point outside the agent act only while it holds fresh signed state, with budgets per action class and a recorded, bounded degraded mode. Other work lets trust decay without fresh evidence (AgentMesh, SOOS PT, NBTP), ties authority to current evidence, verification outcomes or observed changes in the agent (ACCA, zagarella, Zhang and Zhang), asks for verifiers shown to reject (He-03) or names the failure class of silent model change (liang-00, Chishti). The contribution of this note is a profile that binds these pieces to one purpose:

1. the fresh state that keeps authority is a record of correct work, not of an overseer's reachability;
2. that record must meet six auditable conditions, including the production path with a comparison against the version that should be live, a discriminating pair under the current check revision and a record the agent cannot write;
3. the period and the record are kept per capability, and missing or contradicted evidence leads to two distinct assurance states, UNVERIFIED and FAILED;
4. outputs produced since the last valid record are marked where they can still be held, amended or flagged;
5. a silent change by the model provider is the failure class the profile targets.

In TRAIL's terms, the verifier is an authority whose state stays fresh only while the capability's checks pass: if a check fails or does not run, that state ages out and the edge pauses or degrades the action classes it covers. The author intends to offer the profile as an extension of TRAIL, to its authors and to the IETF agentproto working group, rather than as a separate mechanism.

To the author's knowledge, as of 5 December 2026, no single published source combines these five points. The search covered IETF Internet-Drafts, arXiv, preprints, regulation and public repositories, but it is not exhaustive, and the claim is offered so that it can be refuted. Pointers to earlier work are welcome.

**The author's earlier work.** The fail-closed stance of this note takes up that of [Hardstop](https://github.com/frmoretto/hardstop), an open-source tool by the author, first released on GitHub on 17 January 2026 (tag v1.0.0; published on npm as 0.0.1 the same day; archived from version 1.4.10 at [doi:10.5281/zenodo.24857110](https://doi.org/10.5281/zenodo.24857110)). Hardstop is a pre-execution hook that checks shell commands and reads of credential files by an AI coding agent before they run. If its own check fails (timeout, missing component, invalid or unparseable verdict), the command is blocked, not allowed; every decision is logged; a skip applies to a stated number of commands. Hardstop is not an external component in the sense required here: it runs in the agent's own environment, its off switch has no expiry, and its second layer uses a model from the agent's own provider. It judges single commands, not whether an agent still works; this note carries the same stance from single actions to evidence of correct work over time.

**On the name.** In distributed systems a lease is a grant that expires unless it is renewed ([Gray and Cheriton, 1989](https://courses.cs.duke.edu/spring15/cps210/readings/leases-sosp89.pdf)). Usually what renews it is evidence that a party is alive or reachable, and in TRAIL it is fresh state from the overseers. A Verification Lease is renewed only by a passing verification of the capability's work, under the six conditions above. Working drafts of this note used the name "dead agent switch", dropped because it suggested a trigger on missing proof of life. Other work uses leases for agents in different senses, among them a containment lease and a resource lease renewed by liveness (see Agent-related work).

## Mandate and dry run

To make the rule testable, an operator writes one declaration per capability. The example below describes the dedicated-copy agent as it runs after 5 December 2026, read from its code; the values are the author's, chosen for a small system, and are not recommendations. It also shows where the author's own system falls short of the rule.

| Field | Dedicated-copy agent |
| --- | --- |
| Capability | Turn a person's command into a dedicated copy of a document and send it to the named recipient |
| Consequential actions | Sending the copy; writing to the log that others read |
| Cases | 18 known commands with expected outcomes written by the operator, including exact addresses, the address miscopied on 4 December and two people with swapped addresses. One case (a follow-up given by number) is a documented known limit: if its outcome changes, it raises a warning, not a failure |
| Production path | Same model and provider binding, deployed version, prompts and tools as production; no comparison yet with an expected version |
| Verifier | Code that compares results with the expected outcomes; it runs in the same Worker as the agent and uses the same provider, so condition 3 is not met |
| Discriminating pair | Cases the agent must refuse or stop on are present; no case is built for the verifier itself to reject, so condition 4 is only partly met |
| Pass rule | Each case runs twice; one failed repetition fails the check |
| Record | Kept by the same Worker that runs the agent, so condition 6 is not met |
| Period P | 24 hours; the series also runs every hour, and a stale or failed result before a command reruns it |
| Enforcement point | Inside the same Worker, before a command is read; not an external component |
| Safe state | The command is not run; the operator is told the agent is not verified |
| Mark | Commands are held, not sent |
| Alert | An email to the operator, sent by the same Worker, so the channel is not independent |
| Override | Not specified in the code reviewed |

On conditions 3, 4 and 6, on the alert channel and on external enforcement, the reference system does not yet meet the rule; it is reported as it is.

**Dry run on the four cases.** An illustrative reconstruction after the incidents, from the published reports; not a test and not a measurement.

- **Dedicated-copy agent.** With an hourly check containing a discriminating case already running, the capability would have turned FAILED at the first check after the provider's change, and later sends would have been withheld; any commands handled between the change and that check would have needed review. The time of the change is unknown, so the gain cannot be stated.
- **Near miss.** The operator's change of model was a relevant change: under the rule the capability would have been UNVERIFIED until the new model passed a record. Under the example pass rule, the 16-case series (15 of 16) would then have been FAILED, unless the failing case had been declared a known limit in advance, as it was. Either way the series could not catch the miscopied address, because no case checked an exact string; the separate verbatim check at the send step did.
- **ArXiParse.** Only a record comparing the running version with the expected one would have shown the stall, turning the capability FAILED at the first check. A record of the running version alone would have passed against the old deployment.
- **Changelog watcher.** A check at the end of the chain (the public changelog contains the latest version) would have failed within the first period after the first unmerged pull request, and the watcher would have stopped opening new pull requests, which are its consequential actions. Since 5 December the workflow opens no new record pull request while one is open, and fails its run and opens an issue when one stays open for 7 days: a partial application.

## Limitations

- **Evidence covers only the declared cases.** A valid record shows that the tested behaviours still work, as a proof test covers only the failure modes it tests. It does not show correctness on other inputs, as the near miss illustrates, and cases tuned to pass can drift away from real use.
- **Independence is hard to achieve.** A verifier that uses the same provider, credentials or infrastructure as the agent can fail with it. The author's own reference system does not meet condition 3.
- **The rule has costs.** Checks against the real service cost money and calls, a shared provider outage can stop many agents at once, and withholding actions can itself cause harm where stopping is not safe. The nuclear precedent suggests that most overdue checks would have passed; the rate of needless blocks is not known. The note leaves these trade-offs to the operator, which also means it gives no guidance on choosing P.
- **Enforcement needs a point of action.** Many agents act through tools that have no gateway in front of them. Where nothing outside the agent sits before the effect, the rule cannot be enforced as written.
- **The evidence base is small.** The four cases come from the author's own systems and were written up by the author; only one is in the class the rule targets, and one involves no model. The detection gains described are counterfactual, not measured.
- **Marking does not reach everything.** Outputs that have already left, or that downstream systems do not read marks for, stay unmarked; correction notices depend on knowing the recipients.
- **Not reviewed by peers.** The note has been through two rounds of adversarial review by AI models, with each point checked against its source, but not through peer review.

## Open questions and research scope

1. **Choosing P.** How should a period be derived from the rate of change of a capability's dependencies and the cost of an undetected failure? Functional safety links test intervals to failure probability; nothing comparable exists for hosted models.
2. **Detecting provider change.** Can a provider signal, such as a returned model identifier or a change notice, invalidate a record reliably, or must every change be assumed silent?
3. **Carrying the record.** Could a verification record travel as an authority's state in TRAIL, so that existing freshness budgets, holds and degraded modes apply to evidence of correct work? Could a "not re-validated" mark use a per-input staleness state as in draft-konda-agentproto-evaluation-state?
4. **Marks across agents.** When one agent's output feeds another, how far should a mark propagate, and who decides?
5. **Correlated stops.** What limits on incomplete checks avoid fleet-wide stops during a provider outage without hiding real drift?
6. **Fit with regulation.** Can the rule serve as evidence of monitoring and fail-safe planning under the EU AI Act for high-risk systems, and of deactivation criteria under NIST AI 600-1? This note makes no legal claim.

The author welcomes incident reports in the format of the published collection, especially cases where a liveness check stayed green while the work was wrong, and counter-examples where the rule would have caused more harm than it prevented.

## References, revision history, licence

**Incident reports.** Marinoni Moretto, Francesco (2026). *Agent incident reports*, version 1.1. Zenodo. [doi:10.5281/zenodo.24856444](https://doi.org/10.5281/zenodo.24856444). Source: [github.com/frmoretto/agent-incident-reports](https://github.com/frmoretto/agent-incident-reports).

**Works cited.**

- Advani (2026). [arXiv:2606.09863](https://arxiv.org/abs/2606.09863).
- Agudelo, L. Z., et al. (2026). The Stale Gate. Preprint, [doi:10.20944/preprints202610.0962.v1](https://www.preprints.org/manuscript/202610.0962).
- Chen, L., Zaharia, M., Zou, J. (2023). How is ChatGPT's behavior changing over time? [arXiv:2307.09009](https://arxiv.org/abs/2307.09009v3).
- Chishti, Oyinloye, Li (2026). [arXiv:2604.27789](https://arxiv.org/abs/2604.27789).
- Gao, Liang, Guestrin (2024). [arXiv:2410.20247](https://arxiv.org/abs/2410.20247v2).
- Gray, C., Cheriton, D. (1989). Leases: an efficient fault-tolerant mechanism for distributed file cache consistency. SOSP '89.
- Levy, N., Berger, H. (2026). Toward Continuous Assurance for the Democratization of AI Agent Creation in Industry. [arXiv:2607.21495](https://arxiv.org/abs/2607.21495).
- Microsoft (2025). AgentMesh Trust and Coordination, version 1.0 (draft).
- Proof-or-Stop (2026). [arXiv:2607.14890](https://arxiv.org/abs/2607.14890).
- Shajari, M. (2026). Assurance-Conditioned Continuous Authorization for Autonomous AI Agents. [arXiv:2611.05632](https://arxiv.org/abs/2611.05632).
- Wu (2026). [arXiv:2606.14589](https://arxiv.org/abs/2606.14589); fail-plausible observer, [arXiv:2610.05981](https://arxiv.org/pdf/2610.05981).
- Zhang, Z., Zhang, X. (2026). Are You Still the Agent I Authorized? Earned Authority under a Fixed Ceiling for Evolving Agents. [arXiv:2607.23586](https://arxiv.org/abs/2607.23586).
- Zhu, G., Wang, C. (2026). Authorization for Self-Modifying AI Agent Populations. [arXiv:2610.00347](https://arxiv.org/abs/2610.00347).
- Zhu, J., et al. (2026). LeaseGuard: Incumbent-Preserving Admission Control for Privileged LLM Agents. [arXiv:2609.24077](https://arxiv.org/abs/2609.24077).
- IETF Internet-Drafts (individual submissions, work in progress) and RFCs as linked in the section on agent-related work, including draft-nassar-agentproto-trail-00, draft-he-agentproto-verifier-evidence-03, draft-liang-agent-health-state-00, draft-zagarella-autonomy-governor-01, draft-sato-soos-pt-04, draft-nirvanai-nbtp-behavioral-trust-01 and draft-watts-agent-evidence-boundary-00.
- US regulation: 42 CFR 493.1256 and 493.1282; 14 CFR 61.56 and 91.171; NRC Generic Letter 87-09; FDA, Guide to inspection of computerized systems in drug processing (1983); HSE operational guidance on proof testing.
- Regulation (EU) 2024/1689 (AI Act), as amended by Regulation (EU) 2026/1744; NIST AI 600-1.

All links were checked on 5 December 2026.

**Revision history.**

- Version 1.0, 5 December 2026: first draft, circulated for adversarial review and not deposited.
- Version 1.1, 5 December 2026: rewritten after five adversarial reviews by AI models; circulated for a second round and not deposited.
- Version 1.2, 5 December 2026: revised after the second round of five reviews, each point checked against its source. Main changes: the note is framed as a profile of the structure of draft-nassar-agentproto-trail-00; failed checks, incomplete checks and expired records are separated; overrides return to the state the evidence supports; the safe state covers FAILED; a sixth condition (a record the agent cannot write) and stricter conditions 1, 2 and 4; corrected figures for the near miss and ArXiParse; the reference system described as it is; new related work (TRAIL, He-03, liang-00 section 3.2, zagarella, SOOS PT, NBTP, ACCA, AgentMesh, The Stale Gate); AI Act application dates after Regulation (EU) 2026/1744. Renamed from "The Dead Agent Switch" to Verification Lease after an adversarial review of candidate names; related work added (draft-watts-agent-evidence-boundary-00, Zhang and Zhang, Zhu and Wang, LeaseGuard, Levy and Berger).

**Licence.** This note is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It was drafted with the help of AI tools; the author is responsible for its content and checked the sources cited.

**Cite as.** Marinoni Moretto, Francesco (2026). *Verification Lease: renewing an AI agent's authority only with fresh proof of correct work.* Technical note, version 1.2. Zenodo. [doi:10.5281/zenodo.24861450](https://doi.org/10.5281/zenodo.24861450).

**Comments.** Corrections and pointers to earlier work are welcome as issues at [github.com/frmoretto/verification-lease](https://github.com/frmoretto/verification-lease).
