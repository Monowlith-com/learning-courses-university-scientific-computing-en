---
document_id: university_scientific_computing_en:introduction
series_id: university_scientific_computing_en:_index
series_part: 1
document_version: 1.0.1
created: '2026-12-02'
updated: '2026-12-03'
title: Introduction – Scientific Computing
author: Stephan Kühn
document_type: Introduction
project_name: Learning Courses
course: Scientific Computing
language: en
group: Course support
study_level: University · Bachelor level
study_role: Subject introduction
categories:
- Education/Learning Courses
- University/Scientific Computing
keywords:
- Scientific Computing
- Introduction
website: https://monowlith.com
github: https://github.com/Monowlith-com/learning-courses-university-scientific-computing-en
license: CC BY-NC-SA 4.0 International
---

# Introduction – Scientific Computing {#introduction}

## What is scientific computing? {#S1}

Scientific computing combines mathematical modelling, numerical algorithms and programming to investigate scientific questions quantitatively. Not every mathematical model has a closed-form solution; numerical methods provide controllable approximations. The focus is not programming alone, but the justified reliability of results.

## Why approximations matter {#S2}

Experiments, theoretical models and simulations complement one another. A simulation may investigate heat flow in a material, dependence on parameters or the effects of uncertain inputs. It enables systematic studies without realising every variant physically. Results remain dependent on assumptions, data quality and computational accuracy.

## Central questions {#S3}

How can a real question be expressed as equations and boundary conditions? How sensitive is the solution to perturbations? Which discretisation is consistent and stable? How can an error bound or credible empirical estimate be obtained? How does computational cost scale with finer grids?

## Foundations and subfields {#S4}

Calculus describes change and limits; linear algebra represents relationships among many unknowns; probability and statistics model uncertainty. Numerical analysis develops and analyses approximation methods for systems, integrals and differential equations. Computer architecture, data structures and parallelism determine which methods remain practical for large problems.

## Methods and scientific reasoning {#S5}

First specify quantities, units, assumptions and initial or boundary conditions. Choose a discretisation and solver, documenting parameters and data. Verification checks the solution of the formulated model, for example against a known reference solution and through grid refinement. Validation compares the model with independent observations. Model, data, discretisation and floating-point errors must not be confused.

## Applications {#S6}

In heat conduction, spatial discretisation produces a coupled system of equations. In fluid mechanics, conservative cell fluxes enforce mass balance. Fourier transforms help determine frequency components of sensor sequences. In parameter reconstruction, regularisation limits noise amplification. Such applications require subject-specific assessment of model assumptions.

## Relations to neighbouring disciplines {#S7}

Mathematics justifies convergence and stability; computer science develops efficient data structures, software and performance models. Physics, chemistry, biology and engineering supply the underlying models and experiments. Data science complements model-based computation with statistical inference. None of these disciplines alone guarantees an accurate prediction.

## Outlook {#S8}

Reliable computation is iterative: refine the question, formulate a model, select an algorithm, implement it, investigate errors and explain results. The following lessons lead from floating-point arithmetic and linear systems to simulation, uncertainty and parallelism. The [course overview](20-Overview.md) shows the complete learning path.

## Sources {#S9}

- [Universität Heidelberg – List of Modules](https://mastersc.iwr.uni-heidelberg.de/program-overview/list-of-modules) · Module overview (summer 2024), MM12/15/16/25, IDPA, IHASC, ISV · Last accessed: 2026-12-02
- [TUM – Contents of the Degree Program](https://www.cit.tum.de/en/cit/studium/studiengaenge/master-computational-science-engineering/contents/) · Module Overview and Exemplary Study Plan (from winter 2021/22) · Last accessed: 2026-12-02
- [Driscoll & Braun – Fundamentals of Numerical Computation](https://fncbook.com/) · Contents, numerical methods and differential equations · Last accessed: 2026-12-02
- [TUM – High performance computing for engineers](https://www.epc.ed.tum.de/en/lnm/teaching/high-performance-computing-for-engineers/) · Content: performance modelling and parallel scaling · Last accessed: 2026-12-02

The two subsequent elective modules extend the core; they replace neither supervised university practice nor a full master’s curriculum.

[M11 – Advanced numerical solvers and waves](30-M11-L01.md) · [M12 – Distributed and accelerated computing](30-M12-L01.md)
