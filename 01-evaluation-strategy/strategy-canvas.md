# AI Evaluation Strategy Canvas

> Repo file `ai-evals/01-evaluation-strategy/strategy-canvas.md` (the repo is your submission).
> Feeds the **Evaluation strategy** card of the final presentation you build in Module 6.
>

## 1. Product Strategy, The Context

- **Target user:** _Customers of the company’s software for software-defined vehicles._
- **Key use case:** Customers ask questions about the software and receive answers based on retrieved company documents._
- **Value proposition:** Customers can get answers to software questions without manually searching company documents and can verify the answers against the source material_

## 2. Measurements, The Execution

- **User promise.** _For customers using our software for software-defined vehicles, Ascend IQ promises to provide fast, accurate answers they can verify against company documents so that they can resolve software questions with less time spent searching._
- **Top 3 trust metrics:**
  - **_Hallucination Rate_**, _Target 5% or less of evaluated answers containing at least one factually false or fabricated claim, as checked against the relevant company documents._
  - **_Latency_**, _Target 1 second or less at P95, measured from question submission to receipt of the complete answer._
  - **_UX Trust_**, _Target at least 95% of evaluated answers with factual claims providing source references that let customers verify each material claim._
- **Why these three:** _Hallucination Rate protects accuracy by tracking false or fabricated claims. Latency protects the time customers save when they ask a question. UX Trust measures whether customers can check the answer against the underlying documentation._


## 3. Strategic Trade-Offs, The Cost

### Trade-off 1 · _Hallucination Rate ↔ Latency_

_We prioritize a lower Hallucination Rate over lower Latency because a fast answer containing incorrect software information can cost customers time when they act on it. We accept a slower response when checking the relevant documents takes longer._

### Trade-off 2 · _UX Trust ↔ Latency_

_We prioritize UX Trust over lower Latency because customers should be able to trace material claims to company documents before relying on an answer. We accept the extra response time needed to include references that support those claims._

---
_Generated from the AI Evaluation Strategy Canvas, M1 lab tool, AI Evals Certification._
