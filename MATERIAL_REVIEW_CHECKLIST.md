# Technical Learning Material Review Checklist

A proposed reusable review template for quantum computing and computational science training materials. The checklist is informed by educational research and the December 2026 static review of the Kütahya QML workshop notebooks. It is not a record of previous formal reviews or completed changes.

## Review context

Record the course/resource, version or commit, audience, expected prerequisites, reviewer role, review date and delivery format. Identify whether you are reviewing the initial resource, a revision after feedback or an observed delivery.

## Review criteria

| Dimension | Review question | Evidence and possible verification |
| --- | --- | --- |
| Learning objectives | Are objectives specific, observable and appropriate for the stated audience? | Map each objective to an explanation, exercise and assessment item. |
| Pedagogical sequence | Does complexity increase gradually, while prerequisite concepts are introduced when needed? | Trace the order of concepts; test whether each exercise depends only on concepts already introduced. |
| Technical accuracy | Are circuits, mathematical descriptions, output semantics and claims correct? | Inspect circuit definitions, expected dimensions, gate conventions and measurement output; compare them with reference implementations. |
| Practical exercises | Do tasks require learners to explain or investigate rather than merely run code? | Distinguish worked examples, guided exercises and independent tasks; identify the observable learner output. |
| Assessment | Does the assessment measure the intended outcome, rather than an incidental skill? | Check rubric alignment, expected answers, acceptable alternative solutions and feedback specificity. |
| Reproducibility | Can a learner reproduce the expected behaviour from a fresh environment? | Record dependency versions, runtime, seeds, data paths, simulator, shot count and execution sequence; run where authorised. |
| Scientific integrity | Do the experiments distinguish demonstration from a benchmark? | Review data splitting, preprocessing fit scope, validation protocol, baselines, stochastic repetitions and uncertainty. |
| Usability and accessibility | Are the explanations, notebook cells and plots clear and manageable? | Inspect cell length, terminology, captions, labels, navigation and multilingual accessibility. |
| Permissions and attribution | Is third-party content properly attributed and authorised for reuse? | Verify source credits and licence terms; remove personal or confidential data from examples and artefacts. |

## Feedback record

For each issue, document:

1. The exact location or version of the material.
2. What was observed (not an assumption).
3. Why it matters for the intended learning objective or experiment.
4. A specific proposed revision.
5. An observable verification criterion.
6. Whether the revision is proposed, applied, or independently verified.

A worked example of this approach is the documented review of the [Kütahya Quantum Machine Learning Workshop](https://github.com/GonulALTAY/qml_workshop_kutahya), where the existing estimator task/solution pair and the classification notebooks allow concrete review of exercise design, metric interpretation, preprocessing and reproducibility.

## Privacy and evidence

Keep reviewer notes, student submissions, participant feedback and certificates private unless disclosure is authorised. Public examples should distinguish actual observations from proposals and should avoid claiming implemented improvements or measured student learning without evidence.
