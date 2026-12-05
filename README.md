# From Semantic Decodability to Causal Intervention
### Investigating Contextual Word-Sense Representations in BERT-Tiny

**Author:** Anish Mandava  
**Research Area:** Mechanistic Interpretability, Deep Learning, Natural Language Processing  
**Status:** Independent Research | Working Paper

[Read the Full Research Manuscript](manuscript.pdf)

## Overview

This research investigates how pretrained transformer models encode contextual word meaning and how interventions on individual attention heads affect the accessibility of semantic information.

Using BERT-Tiny, this study conducts nine experiments progressing from representational geometry and linear probing to attention-head ablation, activation patching, and statistically controlled causal interventions.

The primary objective is to distinguish between information that can be decoded from neural representations and information whose accessibility is causally influenced by specific computational components within a transformer.

## Research Objectives

- Investigate how contextual word-sense representations evolve across transformer layers.
- Evaluate the relationship between semantic clustering and linear decodability.
- Quantify the effects of individual attention-head ablations on semantic representations.
- Investigate how activation patching influences contextual word-sense classification.
- Develop magnitude-matched experimental controls to evaluate alternative explanations for intervention effects.
- Quantify experimental uncertainty through statistical inference and sensitivity analysis.

## Key Findings

| Metric | Result |
|---|---:|
| Experiments conducted | 9 |
| Contextual sentences constructed | 192 |
| Ambiguous words investigated | 8 |
| Semantic category observations | 320 |
| Embedding-layer word-sense accuracy | 50.00% |
| First-layer word-sense accuracy | 96.88% |
| Final-layer word-sense accuracy | 94.53% |
| Increase in linear decodability | 46.88 percentage points |
| Largest attention-head ablation effect | -37.50 percentage points |
| Held-out evaluation sentences | 64 |
| Opposite-sense activation patching prediction-flip rate (L1H2) | 23.4% |
| Head-recipient comparisons | 256 |
| Magnitude matching within 10% | 84.8% |
| Median displacement mismatch | 3.7% |
| Word-cluster bootstrap resamples | 5,000 |

## Model Architecture

All experiments utilize the pretrained `prajjwal1/bert-tiny` checkpoint.

| Architecture Component | Specification |
|---|---|
| Model | BERT-Tiny |
| Transformer encoder layers | 2 |
| Attention heads per layer | 2 |
| Total attention heads | 4 |
| Hidden representation dimension | 128 |
| Model parameters | Frozen during experimentation |
| External classifiers | Linear probes |

The research examines representations at three levels:

- L0: Initial token embeddings
- L1: First transformer encoder layer
- L2: Second transformer encoder layer

## Dataset

The research utilizes manually constructed datasets designed to evaluate semantic representations and contextual word-sense distinctions.

### Semantic Category Dataset

- 40 words
- 4 semantic categories: animals, food, cities, and emotions
- 320 observations used for semantic category probing

### Contextual Word-Sense Dataset

- 128 original contextual sentences
- 64 additional held-out sentences
- 192 total sentences
- 8 ambiguous words
- 2 distinct senses per word

The ambiguous words investigated include:

- Bank
- Bat
- Crane
- Spring
- Seal
- Mouse
- Bark
- Jam

The held-out dataset evaluates previously studied words in newly constructed sentence contexts.

## Experimental Framework

| Experiment | Research Focus |
|---|---|
| Experiment 1 | Semantic representation geometry |
| Experiment 2 | Dimensionality reduction and semantic clustering |
| Experiment 3 | Semantic category linear probing |
| Experiment 4 | Contextual word-sense decodability |
| Experiment 5 | Individual attention-head ablation |
| Experiment 6 | Probe retraining and activation patching |
| Experiment 7 | Held-out activation patching |
| Experiment 8 | Controlled patching and classification-loss analysis |
| Experiment 9 | Magnitude-matched contextual activation patching |

## Methodology

### Representation Learning and Geometric Analysis

High-dimensional transformer representations were analyzed using:

- Principal Component Analysis (PCA)
- Isomap
- Locally Linear Embedding (LLE)
- Silhouette scores
- Neighborhood preservation and trustworthiness metrics

These methods were used to investigate semantic organization and representational structure across transformer layers.

### Linear Probing

Logistic regression classifiers were trained on frozen transformer representations to evaluate the linear accessibility of semantic information.

Evaluation methods included:

- Four-fold stratified cross-validation
- Word-grouped cross-validation for semantic categories
- Feature standardization
- Classification accuracy
- Decision-margin analysis
- Held-out evaluation

Contextual word-sense classification accuracy increased from 50.00% at the embedding layer to 96.88% after the first transformer layer.

### Attention-Head Ablation

Individual attention heads were selectively disabled to quantify their influence on contextual word-sense representations.

| Attention Head | Probe Accuracy After Ablation | Change |
|---|---:|---:|
| Baseline | 94.53% | 0.00 pp |
| L1H1 | 92.97% | -1.56 pp |
| L1H2 | 57.03% | -37.50 pp |
| L2H1 | 86.72% | -7.81 pp |
| L2H2 | 85.16% | -9.37 pp |

The largest intervention effect occurred in the second attention head of the first transformer layer (L1H2).

### Activation Patching

Activation patching was implemented by replacing selected attention-head activations with corresponding activations from donor sentences containing the same ambiguous word.

Same-sense and opposite-sense donor contexts were compared to investigate how localized interventions influence downstream word-sense probe predictions.

| Attention Head | Opposite-Sense Prediction Flips | Same-Sense Prediction Flips |
|---|---:|---:|
| L1H1 | 0.0% | 3.1% |
| L1H2 | 23.4% | 10.9% |
| L2H1 | 15.6% | 9.4% |
| L2H2 | 15.6% | 9.4% |

### Magnitude-Matched Controls

To investigate whether opposite-sense interventions were more disruptive simply because they produced larger representational changes, same-sense interventions were approximately matched by final-layer Euclidean displacement.

Across 256 head-recipient comparisons:

- 217 comparisons achieved displacement mismatch within 10%.
- 249 comparisons achieved displacement mismatch within 20%.
- Median displacement mismatch was 3.7%.
- Three of four attention heads exhibited greater recipient-sense margin disruption under opposite-sense interventions.

### Statistical Inference

Statistical evaluation incorporated:

- 5,000 word-cluster bootstrap resamples
- Exploratory 95% confidence intervals
- Paired intervention comparisons
- Word-level aggregation
- Classification-loss analysis
- Decision-margin analysis
- Sensitivity analysis across matching thresholds

Word-cluster bootstrapping was used to account for dependence among sentences sharing the same ambiguous lexical target.

## Technologies and Technical Skills

### Programming and Frameworks

- Python
- PyTorch
- Hugging Face Transformers
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

### Machine Learning and Artificial Intelligence

- Deep Learning
- Transformer Architectures
- Mechanistic Interpretability
- Natural Language Processing
- Representation Learning
- Attention Mechanisms
- Linear Probing
- Activation Patching
- Attention-Head Ablation
- Dimensionality Reduction
- Neural Network Interpretability

### Statistics and Research

- Statistical Learning
- Logistic Regression
- Cross-Validation
- Bootstrap Resampling
- Statistical Inference
- Experimental Design
- Causal Interventions
- Sensitivity Analysis
- High-Dimensional Data Analysis

## Research Contributions

This research combines geometric representation analysis, supervised linear probing, localized neural network interventions, and statistical controls within a unified experimental framework.

The principal contributions include:

- Quantifying the emergence of linearly accessible contextual word-sense information across transformer layers.
- Characterizing attention-head sensitivity through ablation and activation-patching experiments.
- Developing magnitude-matched intervention controls to evaluate perturbation magnitude as an alternative explanation.
- Incorporating statistical uncertainty estimation into mechanistic interpretability experiments.
- Distinguishing semantic decodability from evidence of causal involvement in neural computation.

The findings demonstrate that localized attention-head interventions can alter the accessibility of contextual semantic information to external linear classifiers.

However, the results do not establish exclusive semantic specialization of individual attention heads or corresponding changes in the model's native language-modeling behavior.

## Research Manuscript

**From Semantic Decodability to Causal Intervention: Investigating Contextual Word-Sense Representations in BERT-Tiny**

A 13-page independent research manuscript documenting the theoretical background, experimental methodology, quantitative results, statistical analysis, limitations, and future research directions.



**Publication Status:** Working paper; not yet peer-reviewed.

## Limitations and Reproducibility

- Experiments were conducted using a single pretrained transformer checkpoint.
- The contextual dataset contains eight ambiguous words and manually constructed sentences.
- Experiments 7–9 reuse the same held-out dataset and are not independent replications.
- Bootstrap confidence intervals are based on eight lexical clusters.
- Magnitude matching controls displacement size but not direction or all contextual differences.
- External probe performance does not necessarily reflect native language-model behavior.
- Model checkpoint revisions and exact package versions have not yet been pinned.
- Reported numerical results were checked against saved notebook outputs, but an independent end-to-end replication remains necessary.

## Future Research Directions

- Extend experiments to larger transformer architectures and additional pretrained checkpoints.
- Investigate contextual semantic representations across larger and more diverse datasets.
- Evaluate native masked-language-model predictions under causal interventions.
- Develop stronger controls for representational displacement direction.
- Investigate interactions between attention heads and feed-forward network components.
- Explore distributed semantic circuits within transformer architectures.
- Conduct independent replication and preregistered statistical comparisons.

## Foundational Literature

- Vaswani et al. (2017). Attention Is All You Need.
- Devlin et al. (2019). BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.
- Ethayarajh (2019). How Contextual Are Contextualized Word Representations?
- Hewitt and Liang (2019). Designing and Interpreting Probes with Control Tasks.
- Elhage et al. (2021). A Mathematical Framework for Transformer Circuits.
- Elazar et al. (2021). Amnesic Probing: Behavioral Explanation with Amnesic Counterfactuals.
- Meng et al. (2022). Locating and Editing Factual Associations in GPT.
- Zhang and Nanda (2024). Towards Best Practices of Activation Patching in Language Models: Metrics and Methods.
- Heimersheim and Nanda (2024). How to Use and Interpret Activation Patching in Language Models.

## Installation and Reproducibility

Clone the repository:

git clone https://github.com/anish-mandava/bert-mechanistic-interpretability.git

Install the required Python dependencies:

pip install -r requirements.txt

Launch Jupyter Notebook:

jupyter notebook

Run the experimental notebooks in numerical order.

## Author

**Anish Mandava**

University of California, Davis  
Statistics | Machine Learning

Research Interests:
- Mechanistic Interpretability
- Artificial Intelligence
- Deep Learning
- Statistical Machine Learning
- Transformer Architectures
- Explainable AI

**Email:** amandava@ucdavis.edu  
**GitHub:** [anish-mandava](https://github.com/anish-mandava)
