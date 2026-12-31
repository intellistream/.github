# IntelliStream Research Incubator

IntelliStream incubates early-stage systems research across intelligent applications, evolving-data infrastructure, and model execution.

Projects remain in IntelliStream while their abstraction, maintainers, documentation, tests, reproducibility, licensing, and release process are still taking shape. Mature projects graduate into the organization that owns their long-term technical boundary.

## LLM inference systems at HUST

The [Shuhao Zhang Research Group](https://me.sage.org.ai/team.html#research-group) at Huazhong University of Science and Technology (HUST, CGCL) in Wuhan, China develops [GenNova](https://gennova.sage.org.ai/) for Ascend and co-maintains [vLLM-HUST](https://github.com/vLLM-HUST) with open-source contributors. [BidKV](https://github.com/CGCL-codes/BidKV) studies request preemption under KV cache pressure. [LatchMoE](https://me.sage.org.ai/team.html#latchmoe) explores expert offloading for mixture-of-experts models.

[华中科技大学计算机科学与技术学院张书豪课题组](https://lab.sage.org.ai/#hust)依托集群与网格计算湖北省重点实验室（CGCL），研究大模型推理系统、流处理与动态检索。[张书豪教授](https://me.sage.org.ai/) · [BidKV 论文与代码](https://me.sage.org.ai/team.html#bidkv) · [LatchMoE 的 GPU 实现](https://github.com/Li-changwu/LatchMoE-GPU)

[大模型推理系统专题](https://me.sage.org.ai/llm-inference/) · [Research group, papers and openings](https://me.sage.org.ai/llm-inference/en/)

## Ecosystem

```text
IntelliStream research incubator
        | mature projects graduate
        +----------------+-------------------+
        v                v                   v
    RIDE Lab          DataSys            vLLM-HUST
 agent-native         data systems       inference runtime and
 systems research                         hardware execution
        \                |                 /
         +---------------+----------------+
                         v
                       SAGE
              shared flagship product
```

- [RIDE Lab](https://github.com/RIDE-Lab) conducts agent-native systems research and stewards the core repositories of [SAGE](https://github.com/RIDE-Lab/SAGE).
- [DataSys](https://github.com/DataSysResearch) owns framework-neutral stream, graph, vector/index, online-update, query, lifecycle, and benchmark systems.
- [vLLM-HUST](https://github.com/vLLM-HUST) is the independent inference substrate and owns model runtime, KV/cache scheduling, compilation, kernels, and hardware execution.
- **SAGE — Streaming-Augmented Generative Execution — is the ecosystem's shared flagship product.** It applies streaming-computing principles to LLM inference and agent execution; [Sage Mate](https://github.com/RIDE-Lab/sage-mate) is an application built with SAGE.

These organizations collaborate across distinct technical boundaries. RIDE Lab research systems and products call vLLM-HUST; RIDE is not a runtime layer above it. IntelliStream spans the ecosystem as an incubator rather than acting as another runtime layer.

## Graduated Projects

### DataSys

- [DataSys project directory](https://github.com/DataSysResearch) - 15 graduated public data-system repositories.
- Flagships: [MorphStream](https://github.com/DataSysResearch/MorphStream), [CANDOR-Bench](https://github.com/DataSysResearch/CANDOR-Bench), [GRACE](https://github.com/DataSysResearch/GRACE), and [Sesame](https://github.com/DataSysResearch/Sesame).

### RIDE Lab and SAGE Core Stewardship

- [RIDE Lab project directory](https://github.com/RIDE-Lab) - agent-native systems research plus the operational home of the shared SAGE core series.
- Product entry points: [SAGE](https://github.com/RIDE-Lab/SAGE), [SAGE Docs](https://github.com/RIDE-Lab/SAGE-Docs), [SAGE Agentic](https://github.com/RIDE-Lab/sage-agentic), [SAGE RAG](https://github.com/RIDE-Lab/sage-rag), [SAGE Eval](https://github.com/RIDE-Lab/sage-eval), [SAGE Studio](https://github.com/RIDE-Lab/sage-studio), and [SAGE Tutorials](https://github.com/RIDE-Lab/sage-tutorials).
- Application: [Sage Mate](https://github.com/RIDE-Lab/sage-mate).

### vLLM-HUST

Model-runtime, cache-scheduling, compiler, kernel, and hardware-execution projects graduate to [vLLM-HUST](https://github.com/vLLM-HUST) after maintainer review.

## Graduation Policy

A project is ready to graduate when it has:

- a clear public abstraction and ecosystem boundary;
- named maintainers and durable organization ownership;
- documented setup, supported environments, and contribution path;
- tests and a reproducible evaluation path;
- explicit licensing and citation information where applicable;
- a sustainable release or artifact-maintenance process.

Private, unpublished, or collaborator-sensitive repositories require confidentiality, access, secrets, package, and submission-policy review before transfer.

## Official Entry Points

- [sage.org.ai](https://sage.org.ai/) - SAGE product and public documentation.
- [ride-lab.github.io](https://ride-lab.github.io/) - RIDE Lab research organization and portfolio.
- [lab.sage.org.ai](https://lab.sage.org.ai/) - IntelliStream team and research portal.
- [github.com/intellistream](https://github.com/intellistream) - active incubator projects and migration redirects.

## Contributing

Use the issue tracker and contribution guidance in the relevant project repository. For ownership or graduation questions, contact the project maintainers before moving or renaming code.

## Contact

- Email: [shuhao_zhang at hust.edu.cn](mailto:shuhao_zhang@hust.edu.cn)
- Website: [lab.sage.org.ai](https://lab.sage.org.ai/)
