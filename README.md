# zkml-taxonomy
A taxonomy and comparative analysis of Zero-Knowledge Machine Learning systems.

Overview
This repository provides the taxonomy and supporting classification data developed as part of the master's thesis A Taxonomy and Comparative Analysis of Zero-Knowledge Machine Learning Systems at Leiden University.
Zero-Knowledge Machine Learning (ZKML) combines machine learning with zero-knowledge proof techniques to enable the verification of machine learning computations without necessarily revealing the underlying private information.
The growing number of ZKML systems introduces different approaches to proof generation, cryptographic design, and computational optimization. These differences make it challenging to systematically compare existing systems and understand their respective design choices and trade-offs.
This research addresses this challenge by developing a structured taxonomy and conducting a comparative analysis of 16 ZKML systems, with a particular focus on neural network inference.

Research Objectives

The research aims to:
Develop a taxonomy for systematically classifying ZKML systems.
Identify and organize the main architectural, cryptographic, and computational characteristics of existing approaches.
Apply the taxonomy to 16 selected ZKML systems.
Compare the systems in terms of their design choices, optimization techniques, proof performance, and reported model predictive performance.
Identify relevant trade-offs and limitations in the existing literature.

ZKML Taxonomy

The taxonomy provides a structured framework for describing and comparing ZKML systems.
It considers several dimensions, including:

ML Model
Proof System Approaches
Representative System / Framework
Arithmetization / Constraint Representation
Cryptographic Primitive / Protocol Layer
Cryptographic Techniques
Optimization and adaptation Category
Optimization and adaptation Techniques
Quantization
Setup Assumptions
Evaluation Context
Proof performance: Reported proving time, verification time, and proof size.
Model predictive performance: Reported predictive performance and the potential effects of adaptations such as quantization.
Evidence Quality

The taxonomy is intended to support a consistent description of ZKML systems while making differences between approaches more explicit.

Comparative Analysis

The taxonomy is applied to 16 ZKML systems selected for the study.
The comparative analysis examines their characteristics across the taxonomy dimensions and considers the trade-offs associated with different design choices.
Particular attention is given to the interpretation of reported experimental results. Since the evaluated systems may use different neural network models, datasets, hardware configurations, and experimental settings, their reported performance results are not necessarily directly comparable.
The analysis therefore distinguishes between reported measurements and broader observations about system design and optimization strategies.

