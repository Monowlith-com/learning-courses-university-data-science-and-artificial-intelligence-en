---
document_id: "university_data-science-and-artificial-intelligence_en:introduction"
series_id: "university_data-science-and-artificial-intelligence_en:_index"
series_part: 1
document_version: "0.1.1"
created: "2026-11-26"
updated: "2026-11-29"
title: "Introduction – Data Science and Artificial Intelligence"
author: "Stephan Kühn"
document_type: "Introduction"
project_name: "Learning Courses"
course: "University · Data Science and Artificial Intelligence"
language: "en"
group: "University · Full course"
study_level: "Bachelor/Transition/Master"
study_role: "Subject introduction"
categories: ["Education/Learning Courses", "University/Data Science and AI"]
keywords: ["University · Data Science and Artificial Intelligence", "Introduction"]
website: "https://monowlith.com"
github: "https://github.com/monowlith-com/learning-courses-university-data-science-and-artificial-intelligence-en"
license: "CC BY-NC-SA 4.0 International"
---
# Introduction – Data Science and Artificial Intelligence {#introduction}

## Data science and AI as disciplines {#S1}

Data science combines statistical analysis, mathematical modelling, programming and interpretation to derive testable insights from data. Artificial intelligence includes learning models as well as symbolic methods, search and sequential decisions. Both fields overlap in machine learning; not every data analysis is AI, and not every AI method learns from data.

## Why data and models matter {#S6}

Measurements and digital records alone do not answer scientific or practical questions. Data provenance, quality and evidential value must be examined. Models can support decisions in research and business if uncertainty and limitations are considered.

## Historical development {#S7}

An important step for AI as a distinct research field was the 1955 Dartmouth proposal and the workshop in 1956. Its research questions included language, abstraction, learning and problem solving. Data science combines earlier traditions in statistics with computational data processing; the 2018 National Academies report describes this combination as an interdisciplinary field of education. Both fields have different roots.

## Description, prediction and planning {#S8}

A bicycle repair workshop records the duration of its repairs. It wants to know how long jobs take on average, how long a new repair is likely to take, and which jobs fit into a working shift. These three questions from the first lesson represent different tasks: description, prediction and planning. A method that answers one of these questions cannot necessarily answer the others. A further question is whether an observed association is causal or can be explained by other influences.

## Mathematical foundations and model classes {#S2}

Probability and statistics describe uncertainty and allow inference from samples under specified assumptions. Linear algebra represents data and model parameters; optimisation searches for suitable parameter values. Data management and programming enable processing and documentation. Supervised learning uses specified target values; unsupervised learning examines patterns without such targets. Reinforcement learning considers decisions with feedback on their utility. Symbolic AI uses approaches such as rules and search.

## Methods for evaluating models {#S9}

For each method, it is useful to identify inputs, intended output and assumptions before choosing software. An investigation starts with a testable question, considers data quality and documents processing steps. The final model evaluation should use data not used for training or model selection. Data-dependent preprocessing must also avoid incorporating information from test data. The evaluation criterion must correspond to the task. Reproducible documentation makes decisions traceable.

## From models to applications and systems {#S3}

The workshop can predict repair times and use these estimates for shift planning. In medicine, measurements can be analysed statistically; in robotics, sensor data can be combined with learning and search methods. Results must be evaluated in the context of the entire system: which data are used, how is performance evaluated, and when is human oversight needed?

## Connections to other disciplines {#S10}

Mathematics and statistics provide models and methods for assessing uncertainty. Computer science investigates algorithms, data structures and technical implementation. Domain knowledge helps select meaningful questions and interpret results. Law and social sciences help contextualise privacy, responsibility and societal consequences.

## Current challenges: trustworthy AI {#S11}

Generative AI makes model assessment particularly challenging: plausible text does not establish its correctness. Before deployment, the suitability of evaluation, possible failures and consequences for affected people must be examined. The voluntary NIST AI Risk Management Framework and its generative AI profile released in 2024 support systematic consideration of these risks. They do not replace application-specific assessment.

## Outlook on further study {#S4}

Data science and AI connect data, mathematical models, computational methods and evaluation of their results. The central task is to select appropriate methods and establish where their evidential value ends. The [course overview](20-Overview.md) shows how these foundations and more advanced topics fit into the learning sequence.

## Subject references {#S5}

Internal basis: [M1-L1](30-M01-L01.md), [course overview](20-Overview.md), [study path](50-Study-Path.md). Further references: [source register](60-Sources.md).

- [National Academies – Data Science for Undergraduates: Knowledge for Data Scientists (2018)](https://www.nationalacademies.org/read/25104/chapter/4) · Chapter 2: statistics, data management, model assessment, reproducibility and domain context · Last accessed: 2026-11-29 · Content verified: 2026-11-29
- [UMBC – A Proposal for the Dartmouth Summer Research Project on Artificial Intelligence](https://ebiquity.umbc.edu/paper/html/id/1199/A-Proposal-for-the-Dartmouth-Summer-Research-Project-on-Artificial-Intelligence) · Abstract and historical note: 1955 proposal, 1956 workshop · Last accessed: 2026-11-29 · Content verified: 2026-11-29
- [scikit-learn 1.7 – Common pitfalls and recommended practices](https://scikit-learn.org/1.7/common_pitfalls.html) · Section 11.2.1: separation of training and test data · Last accessed: 2026-11-29 · Content verified: 2026-11-29
- [NIST – AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) · Introduction: voluntary risk framework and generative AI profile (2024) · Last accessed: 2026-11-29 · Content verified: 2026-11-29
