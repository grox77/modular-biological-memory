# From Neural Plasticity to Durable Memory

*An Open Scientific Challenge*

[简体中文](README.zh-CN.md) | [References and evidence](REFERENCES.md)

**Status:** Open hypothesis — no original experimental or simulation results are presented.

## The open question

**Can modular organization, particularly directed hierarchical information flow inspired by cortical columns, enable persistent experience-dependent changes in cultured neural networks to support directly retrievable task memory across days or longer?**

Living neuronal cultures can adapt to structured inputs and feedback. Yet learning during a training session does not necessarily imply that the acquired ability remains accessible after a day without training. At the same time, repeated experience can reshape network dynamics over longer periods. Could network organization help bridge this gap?

## Scientific motivation

Three observations motivate this challenge:

- In DishBrain, cultured neurons improved their performance within gameplay sessions, but robust learning across sessions on different days was not established; cultures appeared to relearn associations [1].
- Repeated training can reduce the stimulation needed to achieve a target behavior [2]. Experience-dependent changes in evoked dynamics and functional network organization have also been reported [3–5]. Such changes are not, by themselves, evidence of durable task recall.
- Experimentally imposed modular connectivity can alter collective dynamics, suppress excessive synchronization and facilitate temporal-pattern learning in cultured networks [6]. Murota et al. (2025) used microfluidics, calcium imaging and digital micromirror device (DMD)-based optogenetic stimulation to manipulate neuronal ensembles [9]. Sono et al. (2026) compared homogeneous, lattice-modular and hierarchically modular cultures and trained temporal outputs with online adaptation of digital readout weights [6]. These studies motivate the challenge, but nested modularity (groups and connectivity at multiple scales) is distinct from a directed functional hierarchy (explicit directions of inter-module communication). Neither study directly tests multi-day task retention without renewed training.

These observations come from different preparations and protocols. They do not yet establish a dissociation between persistent plasticity and failed recall in the same culture, nor do they establish that unstructured cultures cannot form lasting memories. Demonstrating that dissociation under controlled conditions is itself an important first step. Studies of interval learning and short-term spatiotemporal memory already show that isolated neural circuits possess meaningful memory capabilities [7,8].

## The central conjecture

We propose that **modular organization, particularly a hierarchy with explicit directions of inter-module communication, may allow persistent local plasticity to support stable, accessible memory at the system level**. We call this the *modular memory consolidation hypothesis* as a working label, not an established theory.

The conjecture is that some training-induced changes may persist even when the previously acquired task behavior is poorly expressed. Organizing multiple biological networks into interacting modules could make those changes more useful for later recall, by stabilizing representations, reducing interference, or allowing distinct modules to specialize in adaptation and retention.

```mermaid
flowchart TD
    A[Training experience] --> B[Persistent changes in network dynamics]
    B --> C[Weak or unstable task recall?]
    B --> D[Modular and hierarchical organization]
    D --> E[Improved durable task recall?]
```

*Conceptual hypothesis only; neither branch represents measured results.*

This is not a claim that all persistent changes are memory traces, that hierarchy is necessary for memory, or that modularity is sufficient. It is a question about whether organization causally improves the retention or retrieval of learned information.

Possible mechanisms include reduced interference between tasks, suppression of global bursts, more stable distributed representations, and complementary fast and slow adaptation across modules. These are competing or complementary hypotheses, not assumptions of the experiment.

### Separate modularity from directionality

We propose two related but independently testable conjectures: modularity itself may improve retention; at comparable modularity, directed hierarchical organization may further alter retention and retrieval. Directionality means permitted information flow, not direction inferred solely from correlations. A unidirectional feedforward chain is a starting model, not a reconstruction of cortical columns, which also contain recurrent and feedback connections.

For example, upstream modules might adapt to new input while downstream modules form more stable representations. This specialization is not assumed. Upstream representational drift might instead disrupt downstream memory, and feedback might support reactivation. Direction, feedback and degree of modularity are experimental variables, not presupposed optimal settings.

## A possible experimental realization

Use independently cultured neuronal networks on multiple microelectrode arrays (MEAs). Record activity from an upstream culture and convert it through a programmable interface into stimulation of a downstream culture. Each culture retains its intrinsic recurrent connectivity and plasticity; inter-culture communication is externally configurable.

```mermaid
flowchart LR
    X[Task input] --> A[MEA A: living network]
    A --> I[Record / encode / stimulate]
    I --> B[MEA B: living network]
    B --> J[Record / encode / stimulate]
    J --> C[MEA C: living network]
    C --> Y[Fixed task readout]
```

The minimal realization can use two cultures. A third is optional. The architecture is inspired by cortical organization, not a reconstruction of anatomical cortical layers. The principal advantage of separate MEAs is that inter-module direction, topology, delay and feedback can be independently controlled and reconfigured without rebuilding physical axonal connections, partially separating communication rules from local biological plasticity. Microfluidics can also implement directed axonal connectivity while preserving biological synaptic transmission. Optogenetic approaches, patterned cultures and other suitable preparations are equally welcome. Multiple MEAs are not a requirement. Multi-organoid electronic interaction has already been demonstrated in related work [5]; the proposed novelty is the memory question, not the existence of inter-network communication.

### Comparisons

| Condition | Purpose |
| --- | --- |
| Single, relatively unstructured network | Reference for local learning and retention |
| Independent modules in parallel | Control for multiple cultures and aggregate resources |
| Directed serial modules | Test feedforward hierarchy |
| Connected modules without a feedforward hierarchy (e.g. symmetric or ring topology) | Test directional organization at comparable modularity |
| Modular network with reciprocal connections | Test the contribution of feedback |
| Shuffled or yoked replay / digital relay | Test whether meaningful live inter-module activity matters |

Match viable neuronal population, accessible channels, input information, stimulation exposure, task difficulty and readout capacity as far as feasible. Where exact matching is impossible, report the differences and analyze their effects. Compare modular and nonmodular architectures at matched effective connectivity where possible; vary directionality separately from modularity. Avoid attributing an advantage caused by additional hardware or digital processing to biology.

### Define memory before training

Use a task with arbitrary, counterbalanced input–output associations or temporal patterns, such that immediate stimulus identity alone cannot explain performance. Establish a baseline, train, then test after prespecified intervals (for example 24 hours, 72 hours and seven days). Keep the encoding, routing and readout fixed across baseline, training and retention tests; use brief probes without reinforcement and distinguish recall from learning caused by the probes themselves. If a digital decoder must be trained, include decoder-only and reset controls to isolate biological contributions. Compare rest with matched maintenance and, separately, any proposed consolidation-period interaction.

| Outcome | Operational meaning |
| --- | --- |
| Acquisition | Improvement from baseline to end of training |
| Retention | Performance after a delay, before renewed training |
| Savings | Reduced trials or time to relearn compared with initial acquisition |
| Persistent plasticity | Training-associated changes in evoked or spontaneous dynamics after a delay |
| Specificity | Preferential retention of trained associations over untrained or reversed associations |

Report absolute performance and acquisition-adjusted retention. One optional descriptive measure is R(t) = (P_recall(t) − P_baseline)/(P_end − P_baseline), defined only for meaningful positive acquisition gains and higher-is-better metrics. Do not clip values outside [0,1]. Report uncertainty and avoid unstable ratios for near-zero gains.

Measure activity patterns, evoked responses, functional connectivity and synchrony longitudinally. Functional correlations are not direct measures of synaptic strength. Compare trained cultures against time-matched untrained and stimulation-matched controls; monitor viability, maturation, electrode drift and nonspecific excitability. Treat independently cultured networks or coupled culture sets, not electrodes or repeated trials, as the biological replicate. Predefine primary outcomes and use independent batches with uncertainty estimates.

### Test whether persistent changes matter

Measure task-specific dynamics and recall in the same cultures at matched time points. Where feasible, transiently interrupt or reroute inter-module communication during retention or recall, with matched stimulation controls and restoration tests. Distinguish loss of access to an otherwise retained memory from generic disruption of task execution by testing novel and trained associations. These interventions can help distinguish storage, consolidation and retrieval, although no single perturbation conclusively localizes a memory trace.

## What would count as an answer?

- **Support:** Modular or hierarchical cultures retain more task-specific performance after a delay than matched controls, without renewed training or adaptive digital memory, and persistent training-related dynamics are linked to that advantage. Mechanistic interventions would strengthen causal interpretation.
- **Partial support:** Better retention without evidence linking it to persistent plasticity supports a topology effect but not the proposed mechanism.
- **Evidence against:** Reliable acquisition but no meaningful retention benefit under adequately powered, prespecified comparisons, or better retention in nonmodular controls. Faster relearning alone does not establish the predicted improvement in direct recall.
- **Inconclusive:** Failed acquisition, inadequate culture health, unstable recording, insufficient statistical precision, or confounded digital readout. These outcomes should not be mistaken for a falsification.

A negative result can be as valuable as a positive one. No particular architecture is required to win.

## An accessible first step

Researchers without wet-lab access can review the literature, examine available datasets (including the [2026 modular-network dataset](https://zenodo.org/records/18654317)), and compare plastic spiking-network models with matched connectivity budgets and frozen readouts. Existing datasets should first be checked for suitable retention probes; simulation time is not automatically equivalent to biological days. Simulations can refine mechanisms and identify experiments but cannot establish long-term memory in living cultures.

## Open invitation

Anyone interested in this question is welcome to investigate, revise, extend or challenge it independently. The proposer does not seek authorship, ownership of subsequent research, or a role in experimental implementation. Acknowledgment of the idea's source is welcome but optional. Publication in a journal is not a condition of success.

We encourage openly accessible methods, code, data where ethically and legally shareable, negative results and clear explanations for the public. All biological work should follow applicable institutional and ethical requirements. Task performance and network plasticity are not evidence of consciousness or subjective experience.

The goal is not to prove a preferred hypothesis, but to obtain an answer that others can inspect and test.

## References

See [REFERENCES.md](REFERENCES.md) for linked sources, their relevance and limitations. This is a selective starting bibliography, not a systematic review or a claim of priority.

**Reuse:** Original text and diagrams in this repository are intended for release under [CC0 1.0](LICENSE), subject to the proposer's confirmation by publication. Third-party materials retain their respective rights.
