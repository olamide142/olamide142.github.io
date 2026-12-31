# Why I Am Pursuing a PhD in Advanced Computing

*Victor O. Olowofeso \| PhD Research Journal \| Article 001*

*December 31, 2026*

There is a difference between knowing how to build a system and understanding the principles that determine how that system should behave.

For much of my career, I have been concerned with the former. As a software engineer, I have worked on distributed systems, financial infrastructure, network security and large-scale data processing. These experiences taught me how to build software that operates under demanding conditions. They also left me with questions that engineering experience alone could not fully answer.

How should a computing system allocate scarce resources? When should it change its execution strategy? How can we establish that a decision is correct, feasible or optimal? And can the principles behind those decisions be expressed independently of the particular machine or application executing them?

These questions are at the heart of why I am pursuing a PhD in Computer Science at Nile University of Nigeria, with a research focus on advanced computing and adaptive execution systems.

## From building systems to understanding them

At JPMorgan Chase, I worked on credit risk technology. At Akamai Technologies, I worked on enterprise network security, distributed infrastructure and analytics. Across these environments, I encountered a recurring engineering problem: systems must make decisions under constraints.

A service must decide which request to process next. A runtime must decide how much memory to allocate. A distributed system must decide where work should execute. A financial system must decide how to respond to changing information while respecting risk limits.

These decisions are often implemented as heuristics, configuration parameters or conditional statements. That is entirely reasonable in many production environments. But I am interested in what happens when we treat the decisions themselves as objects of mathematical and computational study.

Rather than only asking whether a scheduler works, I want to understand the conditions under which it works well, the assumptions on which its behaviour depends, and the circumstances under which another scheduler becomes preferable.

## The research problem: adaptive execution

My doctoral research centres on inference execution policies under non-stationary workloads.

Large language model inference is a particularly interesting setting because serving requests involves competing demands for computation, memory, latency and throughput. Requests differ in prompt length, generation length and urgency. Their arrival patterns change over time. A policy that performs well during one workload regime may perform poorly during another.

Consider a runtime serving two different workloads. In the first, requests arrive steadily and have relatively short prompts. In the second, requests arrive in bursts and contain long prompts. The same scheduling and batching configuration may not be appropriate for both.

An adaptive runtime could observe these changes and modify its execution policy. But adaptation introduces its own problems. Detecting a change takes time. Switching policies can impose overhead. A temporary fluctuation may not justify a response at all.

This leads to a question I find especially interesting:

**When should a computing system change the policy governing its own execution?**

The objective is not simply to make a system adaptive. It is to understand when adaptation is justified, how to implement it efficiently, and how to evaluate whether it actually improves outcomes.

I am exploring these questions through Ola-RT, a Rust-based inference runtime that serves as an experimental platform for investigating scheduling, admission control, batching, memory management and policy composition.

The runtime is not the thesis by itself. It is an instrument through which I can formulate hypotheses, implement competing approaches and measure their consequences.

## Why mathematics matters

One of the most important parts of this journey is strengthening my mathematical foundations.

Optimization provides a language for expressing objectives and constraints. Probability helps describe uncertainty. Stochastic processes provide models of systems evolving over time. Sequential decision-making connects present actions with future consequences. Numerical methods make mathematical formulations computationally useful.

These subjects are not separate from systems engineering. They provide tools for reasoning about the decisions that systems make.

For example, choosing a scheduling policy can be formulated as a decision problem involving a system state, feasible actions, an objective and a model of how the system evolves. That formulation does not automatically produce a good scheduler. It does, however, make the assumptions explicit and gives us a basis for comparing alternatives.

I am developing a personal series of manuscripts on mathematical systems and optimization, covering mathematical foundations, optimization, stochastic systems, sequential decision-making, adaptive decision systems and computational optimization.

The purpose is primarily educational. I want to work through the material repeatedly, derive results, implement algorithms and connect abstract concepts to practical systems. Producing a manuscript is not equivalent to mastering its contents; the real work is in studying, questioning and applying them.

## Going below the software layer

My interests also extend to processor architecture and hardware--software co-design.

Software policies ultimately execute on physical machines. Their performance depends on memory hierarchies, arithmetic units, communication paths, parallelism and the cost of moving data. Understanding these mechanisms matters when designing systems whose decisions must be executed efficiently.

I have therefore begun exploring processor design using OCaml and Hardcaml, starting with a small MIPS processor and progressing towards more advanced microarchitectural concepts and FPGA-based computing.

A longer-term research question is whether certain classes of decision-making operations can benefit from specialized hardware. Constraint evaluation, reductions, matrix operations and action selection are possible candidates. The challenge is determining which operations deserve hardware acceleration, which should remain in software, and how the two should communicate.

This is a complementary research direction rather than a claim that my doctoral thesis must solve every problem in processor design.

## Policies as mathematical objects

Another direction I am exploring is policy composition.

A complex decision-making system can often be described as a collection of smaller components: one determines feasibility, another ranks alternatives, another enforces constraints, and another selects an action.

Can these components be given precise semantics? Can we compose them while preserving useful guarantees? Can we identify conditions under which their composition is safe or predictable?

I have begun investigating these questions through an OCaml policy library and formal models in Lean 4. One early lesson has been that formalization can expose assumptions that ordinary implementation and testing fail to reveal.

There is an important distinction here: proving a property of a mathematical model does not automatically prove that a separate software implementation conforms to that model. Establishing that connection requires additional verification or testing.

I want to explore whether a common vocabulary for policies can be useful across inference systems, financial strategy engines and other constrained decision-making applications. Whether such abstractions generalize effectively is an open question, not an established result.

## What this journal will document

I am starting this journal to create a record of the research process, not merely its successful outcomes.

I intend to write about:

-   Research questions, hypotheses and experimental methodology.
-   Inference runtimes, scheduling and adaptive execution.
-   Mathematical concepts and their application to computing systems.
-   Processor architecture, digital design and hardware--software co-design.
-   Formal methods, policy composition and correctness.
-   Failed experiments, implementation mistakes and changes in my understanding.
-   Technical papers, reproducible experiments and open-source research software.

Where possible, I want articles to include mathematical formulations, code, experimental evidence and references. I will distinguish established results from preliminary observations and speculative research ideas.

Not everything I investigate will belong directly to my dissertation. This journal will also provide space for complementary learning and longer-term research questions, subject to the appropriate publication and intellectual property considerations.

## The longer-term ambition

Through FFS Advanced Computing, I hope to develop a body of work connecting mathematics, systems engineering and computing architecture.

My ambition is to become a researcher who can move between levels of abstraction: from a mathematical decision problem to an algorithm, from an algorithm to a runtime, and from a runtime to the architecture of the machine executing it.

That requires more than familiarity with programming languages or machine learning frameworks. It requires mathematical maturity, experimental discipline, an understanding of hardware and a willingness to question assumptions.

A PhD provides a structured opportunity to develop these capabilities while making a focused, defensible contribution to knowledge.

I do not expect every idea explored here to succeed. Some hypotheses will be wrong. Some implementations will be discarded. Some apparently promising abstractions may turn out to be unnecessary. Those outcomes are part of research, provided they are investigated carefully and reported accurately.

Ultimately, I am pursuing this PhD because I want to understand computing systems more deeply: not only how to construct them, but how to reason about their behaviour, improve their decisions and establish the limits of what they can achieve.

This journal is where I intend to document that journey.

