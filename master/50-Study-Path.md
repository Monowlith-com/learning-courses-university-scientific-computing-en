---
document_id: university_scientific_computing_en:study-path
series_id: university_scientific_computing_en:_index
series_part: 39
document_version: 1.0.1
created: '2026-12-02'
updated: '2026-12-03'
title: Study path
author: Stephan Kühn
document_type: Supporting material
project_name: Learning Courses
course: Scientific Computing
language: en
group: Supporting material
study_level: University · Bachelor level
study_role: Study path
categories:
- Education/Learning Courses
- University/Scientific Computing
keywords:
- Scientific Computing
- Study path
website: https://monowlith.com
github: https://github.com/Monowlith-com/learning-courses-university-scientific-computing-en
license: CC BY-NC-SA 4.0 International
---

# Study path {#studienweg}

## Preparation and study routine {#S1}

Allow roughly 60–90 hours as a nonbinding guide: 1–2 hours per lesson, with additional review and capstone time. Examples require Python 3, NumPy and SciPy. Use an isolated environment, record versions and run examples in separate scripts. Work small cases by hand first. For each lesson: explain concepts, reproduce the example, solve exercises independently, check against a reference.

## Stages and verifiable milestones {#S2}

| Stage | Study | Evidence |
|---|---|---|
| 1 | [M1](30-M01-L01.md)–[M2](30-M02-L01.md) | Explain cancellation, predict array shapes, measure error order |
| 2 | [M3](30-M03-L01.md)–[M4](30-M04-L01.md) | Compare LU, QR, SVD and CG; separate residual and conditioning |
| 3 | [M5](30-M05-L01.md)–[M6](30-M06-L01.md) | Test interpolation, quadrature and root finding; justify regularisation |
| 4 | [M7](30-M07-L01.md)–[M8](30-M08-L01.md) | Compute stability limits and discretise a boundary-value problem |
| 5 | [M9](30-M09-L01.md)–[M10](30-M10-L01.md) | Explain standard error, FFT bins and speedup; prepare a simulation report |

## Capstone and self-assessment {#S3}

Work through [M10-L3](30-M10-L03.md): derive the heat model, implement the update, test three grids and determine error order. A good report documents equations, units/scaling, boundary and initial values, configuration, source code, reference solution, error table, stability diagnostics and limitations. Score each category 0 (missing), 1 (partial) or 2 (traceable and checked). A score of 12 across the six categories model, implementation, reproducibility, error evidence, interpretation and limitations represents complete self-assessment; it is not a formal examination. Compare solutions and revisit unclear foundations.

## Further study {#S4}

Extensions: more demanding elliptic and hyperbolic problems, multigrid, advanced optimisation, high-performance computing on distributed systems and uncertainty quantification. [Course overview](20-Overview.md) · [Sources](60-Sources.md).

After the existing core and capstone, two optional advanced modules follow. Start with the first lesson of each module; document modelling assumptions and the limitations of synthetic examples.

- [M11 – Advanced numerical solvers and waves](30-M11-L01.md)
- [M12 – Distributed and accelerated computing](30-M12-L01.md)
