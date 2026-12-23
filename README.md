# zkml-taxonomy
A taxonomy and comparative analysis of Zero-Knowledge Machine Learning systems.

Overview
This repository provides the taxonomy and supporting classification data developed as part of the master's thesis A Taxonomy and Comparative Analysis of Zero-Knowledge Machine Learning Systems at Leiden University/TU Delft.
Zero-Knowledge Machine Learning (ZKML) combines machine learning with zero-knowledge proof techniques to enable the verification of machine learning computations without revealing the underlying private information.
The growing number of ZKML systems introduces different proof system approaches, cryptographic techniques, and adaptation and optimization techniques. These differences make it challenging to compare existing systems and understand the design choices and trade-offs.
This research addresses this challenge by developing a structured taxonomy and conducting a comparative analysis of 16 ZKML systems, with a particular focus on neural network inference.

Research Objectives

The research aims to:
Develop a taxonomy for systematically classifying ZKML systems.
Identify and organize the main architectural, cryptographic, and computational characteristics of existing approaches.
Apply the taxonomy to 16 selected ZKML systems.
Compare the systems in terms of their design choices, optimization techniques, proof performance, and reported model predictive performance.
Identify trade-offs and limitations.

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

Comparative Analysis

The taxonomy is applied to 16 ZKML systems selected for the study.
The comparative analysis analyzes their characteristics across the taxonomy dimensions and considers the trade-offs associated with different design choices.
Particular attention is given to the interpretation of reported experimental results. Since the evaluated systems may use different neural network models, datasets, hardware configurations, and experimental settings, their reported performance results are not necessarily directly comparable.

