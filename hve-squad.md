# HVE Squad: a ready-to-use team of Copilot agents

## How to move from a single coding assistant to a team of specialized agents that is coordinated, governed, and cost-controlled.

## Introduction: the single-agent problem

For a few years now, we have all gotten used to chatting with a coding assistant. It is fast, sometimes brilliant, but it remains alone. One context, one role, one pair of eyes. It researches, plans, codes, and reviews... all with the same blind spot.

In my architecture work, I keep running into the same limit: as soon as a request goes beyond editing a single file, it lacks **organization**. Who frames the problem? Who plans? Who implements? Who reviews with fresh eyes? And above all, who decides when to stop and ask a human for approval?

That is exactly the question **HVE Squad** answers.

## HVE Core: the foundation

To understand HVE Squad, you first need to talk about its foundation. **HVE Core** ([Hypervelocity Engineering](https://github.com/microsoft/hve-core)) is an open-source Microsoft project: a refined collection of components (instructions, prompts, agents, and skills) to get a project off to a good start, or to get the most out of GitHub Copilot in an existing project.

It is a rich library of building blocks. But a library is not a team: you still have to choose which agents to use, in what order, and under which rules.

## HVE Squad: the composition layer

HVE Squad sits right there. [The repository](https://github.com/Peter-N91/hve-squad) describes it as an APM package that assembles HVE Core's agents, prompts, instructions, and skills into a single installable bundle for Copilot environments, and that ships a Squad Coordinator which routes your request to a set of agents working in parallel.

The project is transparent about its nature: it is a distribution and composition layer built on top of [microsoft/hve-core](https://github.com/microsoft/hve-core), under the MIT license. It does not reinvent HVE Core; it orchestrates it.

The central idea fits in one sentence: **you talk to a coordinator, not to twenty agents**. You give it a goal, and it composes and directs the right team.

## The Squad Coordinator in action

Once installed, usage is deliberately simple. You invoke `/squad` in Copilot Chat with a request, for example, adding input validation to a login form. The coordinator then chains the stages of a real delivery cycle: research, plan, implementation, and review.

The important point is what it does **not** do. [Autopilot mode](https://peter-n91.github.io/hve-squad/usage.html#autonomy-modes) chains research, plan, implementation, and review, but it neither approves high-impact actions nor the final result for you. This is a design principle I find essential: autonomy moves forward, but the **human gates** stay in place.

**A concrete example: a first request, end to end.** Imagine a Node application owned by a single team, and a simple need: validate the inputs of the login form. Here is the path the documentation describes:

1. You select the **Squad Coordinator** and initialize the squad in interactive mode, with ranked routing:init profile=default routing=ranked\

2) The squad proposes a team composition. You review it, confirm it, and only then is the state written to the `.copilot-tracking/squad/` folder.
3) You then send the request itself:

```plaintext
request="Add input validation to the login form, with tests for valid and invalid inputs"
```

4. In return, you get the code changes, the tests, and the review evidence. What remains is to read the summary, inspect the files, run your own tests, and then answer the requested human approvals.

To resume later without reinitializing, you simply relaunch the same coordinator with a resume request:

```plaintext
/squad request="Summarize this run, show any blocked approval, and continue from the last completed stage"
```

## The Squad Coach: getting started right

One of the most useful ideas is the [**Squad Coach**](https://peter-n91.github.io/hve-squad/getting-started.html#chat-with-the-squad-coach). It works before any initialization and only gives advice: it creates nothing, launches no work, and changes no configuration. You describe the target outcome, and it recommends the right team shape and prepares a ready-to-copy prompt for the coordinator.

It notably helps settle the structuring question: **a single squad or a federation?**

- A **single squad** is enough when there is a shared outcome, a common delivery cycle, and a single scope of responsibility. This is the default choice.
- A **federation** is justified when at least two lasting workstreams have genuinely independent owners, scopes, deliverables, access, or cadences.

The documentation is clear on a point I appreciate: complexity or the number of roles is not, on its own, enough to justify a federation. A typical example: a product team that owns the requirements and a platform team that owns the Azure landing zone, with separate approvals and release dates.

**Two scenarios to decide.** Here is how the Coach reasons about two typical situations.

| Situation | Recommendation | Why |
| --- | --- | --- |
| A Node application, a single team, a tested plan to add login validation | A single squad, `default` profile | Outcome, owner, plan, implementation and review are shared: a federation would add overhead without isolating anything |
| A product team that owns requirements and launch, a platform team that alone owns the Azure landing zone, with separate approvals and release dates | A federation with a `product` member and an `azure` member | Owners, deliverables, access, approvals and cadence are independent, and federation routing keeps their histories separate |

In the second case, you also note the dependency between the two workstreams: approved requirements come before platform sizing. And if a single squad one day grows a truly independent workstream, you evolve it rather than starting from scratch:

```plaintext
/squad-federation promote
```

Promotion adopts the existing squad and keeps its state and deliverables.

## Profiles, packs and autonomy modes

HVE Squad introduces a precise vocabulary, detailed in [its Concepts page](https://peter-n91.github.io/hve-squad/concepts.html): team, federation, profile, pack, routing, `init`, `promote`interactive and autopilot.

In practice, three levers are worth remembering:

- **The profile** defines the team's composition (for example `default`, `product` or `azure`).
- **Packs** add a technology specialty when the work requires it.
- **The autonomy mode** sets the level of delegation: with no option, every approval is interactive; `autonomous` runs a bounded validation loop; `autopilot` runs the whole pipeline while keeping human validations mandatory.

This last point resonates with my thinking on the agentic continuum: you don't choose between "fully manual" and "fully automatic"; you modulate delegation according to risk.

## Controlling cost: a safeguard, not a diet

Let's be clear: launching parallel agents that produce research, plans, documentation, and reviews consumes a lot of tokens. HVE Squad does not prevent that. What it does offer is a [cost admission control](https://peter-n91.github.io/hve-squad/usage.html#cost-admission-control): you set a ceiling via `cost-ceiling`, and the squad estimates the spend before launching the work.

The documentation is honest about its scope: this ceiling is an admission control on estimated model spend, not a guarantee on your bill. It requires **calibration**: as long as no real measurement exists, a capped request is blocked rather than launched blindly. I prefer a tool that says "I can't confirm" to one that promises what it can't deliver. But beware: this ceiling protects your budget; it does not reduce the volume of what the squad produces.

The real levers for consuming less lie elsewhere, and three independent settings stand out. The first, `routing`decides only **how each role's model is chosen**, and stays saved until you change it. `off` (the default) applies no policy and keeps the host's default models; `ranked` picks, among the models the host offers, the one that best fits each role; `manual` lets you choose, with pre-filled suggestions; `economy` takes `ranked` and adds cheaper picks for five implementation roles, and only after your consent. This mode only changes model choice: it never weakens a gate or a review.

The second, `tier=fast|default`is a model-tier hint for **a single turn**: it overrides the coordinator's default choices, which are cost-first. It is a one-off lever. The documentation does not list it among the cost controls, and I found nothing saying how it interacts with the ceiling, so I present it as a model-choice lever, with no promise of savings.

The third, `depth=quick`decides **how much work** the squad does, without touching the model: research is reduced to one cycle and two lanes, a single approach is planned, and the diff stays minimal, without ever changing a validation gate. The documentation presents it as a [Watch Mode](https://peter-n91.github.io/hve-squad/usage.html#watch-mode-trigger-the-squad-from-a-new-issue) setting (triggering from an issue), where it is recommended for small, well-scoped issues. I could not verify whether it applies as-is to a direct `/squad` request, nor in which version it is available. Check the documentation for yours.

**Example: three levers, three scopes.** The first two are set in the message, with examples taken from the documentation:

```plaintext
/squad request="summarize the data layer" tier=fast
/squad request="run security research and implement" routing=manual
```

The first applies to this turn only. The second is saved in `team.md` until you change it. As for`depth`, it is set on the Watch Mode workflow side, never from the text of an issue: you set the default in the workflow's `env:` block.

```plaintext
SQUAD_DEPTH: quick
```

I deliberately give no percentage of savings: I found no reliable measurement, and the most honest approach is to compare your own runs in the squad's consumption ledger.

Finally, the project now measures actual consumption, with tokens and credits per role, and a comparison with what the same work would cost without a squad. Enough to check your impression with numbers in hand rather than simply endure it.

## Installation: plugin first

The recommended path is now the [Copilot plugin](https://peter-n91.github.io/hve-squad/getting-started.html). For Copilot CLI, you just add the `Peter-N91/hve-squad#plugin` marketplace, then install `hve-squad@hve-squad`. The plugin ships HVE Squad along with the exact HVE Core commit validated with the release. The same principle applies in VS Code and in the Copilot app.

There is an APM fallback, reserved for cases where the customizations must be copied into the repository. Two useful precautions: the documentation requires **APM 0.29.0** for this path, and recommends **authenticating to GitHub** before installing; otherwise, the 60-requests-per-hour limit can make a first installation drag on forever.

One detail that matters: **do not install the official hve-core plugin alongside it**. You would end up with two copies of every agent and skill.

A prerequisite that is often overlooked: **PowerShell 7+** on all platforms. Without it, the squad works, but the cost ledger is reconstructed by hand, more slowly and less reliably.

## HVE Squad Studio: for those who prefer an interface

Not everyone wants to type commands. [HVE Squad Studio](https://peter-n91.github.io/hve-squad/getting-started.html#use-hve-squad-studio) is a visual workspace that opens inside the GitHub Copilot app: from the Canvas panel, or by sending `Open HVE Squad Studio` in the chat. The path runs through guided cards, in three steps: choose what you want to build (attaching documents if needed), follow progress and answer the decision cards, then open the deliverables and ask for adjustments.

The plugin installed in the app includes it automatically, and using it remains entirely optional: technical users are not affected. Worth noting: at the time of writing, the documentation flags it as available in pre-release only. I therefore keep it for a test repository, and I check the version before relying on it.

## An expanding ecosystem

The project goes beyond a simple package. Notably, there is `hve-squad-maf`a .NET library meant to embed HVE Squad in your own .NET AI application, for evidence-backed business work such as preparing a tender response or writing a reviewed knowledge article, built on the Microsoft Agent Framework. It is still in preview and unpublished, so it has to be used from source or a local feed.

There is also an [MCP server](https://github.com/Peter-N91/hve-squad-mcp) to expose the squad to Copilot Studio, with its governance requirements: administrator approval, generative orchestration enabled, and DLP classification.

## A few scenarios to picture yourself in

These scenarios are illustrations I made up to illustrate ideas. They are not measured cases, and the actual flow will depend on your repository and your version.

**A production bug, tight scoping.** A shop's cart sometimes doubles the VAT when a promo code is applied twice. Here, no need for an army: a short request, a precise scope, and the default interactive mode.

```plaintext
/squad request="Fix the double VAT on the cart when a promo code is applied twice, add a regression test"
```

The point is to reproduce the bug, fix it, and lock the fix with a test, with a request as tight as possible. If the squad is triggered from an issue (Watch Mode), the documentation recommends `depth=quick` precisely for small, well-scoped issues. The day the bug also touches invoicing, you change gear.

**Documenting a legacy module nobody dares to touch.** An old commission-calculation module, written ten years ago, with no tests and no documentation. Before changing it, the team first wants to understand it. This is typically a job where the squad shines, since it requires reading, cross-checking, and writing.

```plaintext
/squad request="Document the commission calculation module: business rules, edge cases, and a list of untested behaviors. Do not modify any code."
```

You get a map of the business rules and edge cases, which humans review before any change. A useful detail: you explicitly ask it not to modify anything. A clear instruction in the request is the best of barriers, on top of the human validations the squad enforces for high-impact actions.

**A security review before going to production.** A booking API is about to ship. The team wants an independent look at authentication, input validation, and secrets handling before the go. Here, the value of a team of agents is precisely to offer a second pair of eyes, different from the one that wrote the code.

```plaintext
/squad request="Review the booking API before release: authentication, input validation, secrets handling. Produce a prioritized findings report; do not fix anything yet."
```

The prioritized report arrives, and humans decide what to fix before release. It is a good case for interactive mode: you want to see every approval go by, not delegate the decision to ship.

**The agentic continuum applied to a squad.** This is my own personal parallel, not an equivalence built into the project. In my model, delegation spans four levels: assisted, co-piloted, supervised, autonomous. And above all, it is not fixed: it varies with the **risk of the action**, not with the user or the task.

HVE Squad's settings lend themselves well to this reading. Here is how I would map them, on a single delivery request:

| Delivery moment | Risk | Delegation level I would choose | Squad setting |
| --- | --- | --- | --- |
| Map the existing code, write a state-of-play | Low, nothing is modified | Autonomous, the squad moves ahead alone | `autopilot` |
| Implement a routine feature with tests | Medium | Supervised, the human validates at milestones | default mode, interactive approvals |
| Change a payment flow or a sensitive business rule | High | Co-piloted, the human decides at each step | interactive, with review of each deliverable |
| Decide to go to production | Critical | Human, the squad prepares and stops | final validation gate, always mandatory |

What I like is that the last row is not a setting: the squad itself requires that high-impact actions and the final result go through a human, even in autopilot. The autonomy level goes up and down with risk, but some doors stay closed by construction. That is exactly the idea of dynamic reversibility: you can delegate further on safe ground, and take back control as soon as the stakes rise.

## My architect's view

Three things strike me as particularly well thought out.

**Governance is native.** Human gates, approvals, capped costs: these are not options bolted on afterward, but the core of the design. That is what makes the approach credible in the enterprise, notably in banking or pharma.

**Composition rather than reinvention.** Building on HVE Core, precisely versioning dependencies and pinning commits gives reproducibility. For an architect, that is reassuring.

**Honesty about maturity.** Pre-release features are flagged with badges, limits are documented, tooling regressions are named. Worth noting, though: this is a young, community-driven project that evolves fast. I advise pinning a stable version for anything you depend on.

## Where to start

1. Install the plugin in a **test repository**, not in your critical project.
2. Launch the **Squad Coach** and describe a real but modest goal.
3. Initialize a single squad with `/squad init`, and confirm the proposed composition.
4. Send a small request in interactive mode, and read the deliverables and the review carefully.
5. Only then, explore autopilot, the cost ceiling, and federation.

## Conclusion

HVE Squad is not trying to replace the engineer. It offers something more interesting: an **organization of agents** with roles, a conductor, safeguards, and a budget. For anyone interested in agentic software engineering, it is an excellent experimentation ground.

And you, what would be your first request to a squad?

---

## Going further

**HVE Squad documentation**

- [Overview](https://peter-n91.github.io/hve-squad/index.html) of the project
- [Concepts](https://peter-n91.github.io/hve-squad/concepts.html): team, federation, profile, pack, routing
- [Getting started](https://peter-n91.github.io/hve-squad/getting-started.html): installation, first conversation, Squad Coach
- [Usage](https://peter-n91.github.io/hve-squad/usage.html): inputs, autonomy modes, cost control, Watch Mode, federation
- [Troubleshooting](https://peter-n91.github.io/hve-squad/troubleshooting.html): common problems
- [Ecosystem](https://peter-n91.github.io/hve-squad/ecosystem.html): what gravitates around the squad

**Demos and workshop**

- [Demos](https://peter-n91.github.io/hve-squad/demo.html): an [Azure squad](https://peter-n91.github.io/hve-squad/demo-1.html), a [migration autopilot](https://peter-n91.github.io/hve-squad/demo-2.html), a [product squad](https://peter-n91.github.io/hve-squad/demo-3.html) and a [.NET modernization](https://peter-n91.github.io/hve-squad/demo-4.html)
- [Hands-on workshop](https://peter-n91.github.io/hve-squad-hands-on-workshop/) ([GitHub repository](https://github.com/Peter-N91/hve-squad-hands-on-workshop)): a product squad, an Azure migration and a .NET modernization on a ready-to-start Northwind solution
- [A sample governance dashboard](https://peter-n91.github.io/hve-squad/squad-governance-report-2026-08-04.html), generated by the squad

**Repositories**

- [Peter-N91/hve-squad](https://github.com/Peter-N91/hve-squad) and its [releases](https://github.com/Peter-N91/hve-squad/releases)
- [Peter-N91/hve-squad-mcp](https://github.com/Peter-N91/hve-squad-mcp): the MCP server, with its [deployment guide](https://peter-n91.github.io/hve-squad-mcp/deploy.html)
- [microsoft/hve-core](https://github.com/microsoft/hve-core) and its [documentation](https://microsoft.github.io/hve-core/)

*The project documentation follows the main branch: check that a feature is in the version you use before relying on it.*
