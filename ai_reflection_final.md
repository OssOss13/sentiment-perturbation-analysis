# AI4Vis Reflection – Final Report

## 1. Phase II – Human-Only Approach

Before starting the Phase II investigation, the Phase I human-only experiment was revisited and extended by adding contracted negation (n't) alongside the existing explicit negation (not). This allowed both forms to be compared using the same original sentences.
The human-only investigation focused on understanding how DistilBERT processes different forms of negation internally. The analysis used 15 manually selected sentence groups, with an original version, an explicit negation version using "not", and a contracted version using "n't".

Two techniques were used:

- **Internal Representation Analysis:** Cosine similarity was used to compare sentence representations across the model's layers. PCA was also used to visualize the final-layer representations. The results showed that representations were very similar in the early layers but became more different in the later layers.
- **Token Attribution:** Integrated Gradients was used to examine the contribution of individual tokens to the model's positive sentiment score. The results showed changes in token contributions when negation was introduced.

## 2. Phase II – GenAI-Aided Approach

The GenAI-aided investigation used 51 accepted sentence pairs, consisting of 29 originally positive and 22 originally negative sentences. It compared explicit and contracted negation using the same original sentences.

The main additional technique was **attention analysis**. It examined how much attention the model gives to negation words across its six transformer layers and twelve attention heads. It also compared sentences where the prediction changed with those where it remained the same.

Several interactive visualizations were created using Plotly, including attention heatmaps, attention changes across layers, and comparisons between attention and prediction changes.

The results showed higher average attention to negation in sentences where predictions changed. However, the statistical tests did not show a significant difference. This means that the results suggest a possible pattern but do not provide strong evidence for it.

## 3. Differences and Contribution of Generative AI

The main difference between the two approaches was the choice of analytical techniques. The human-only investigation focused on internal representations and token contributions, while the GenAI-aided investigation explored attention patterns.

Generative AI added a new direction to the investigation by suggesting attention analysis. It also supported the implementation of this technique, including the extraction of attention values across layers and heads, the identification of negation tokens, and the creation of interactive visualizations.

The two approaches provided different views of the model. Representation analysis showed how sentence representations changed, token attribution examined the contribution of individual words, and attention analysis showed how attention was distributed towards negation words.

The numerical results should not be compared directly because the two pairs used different sentence sets and sample sizes.

## 4. Lessons Learned

The investigation showed that Generative AI can help expand an analysis by suggesting new techniques and supporting the development of visualizations. However, generated suggestions and code still require testing and verification.

It also showed that different visualization techniques provide different types of information. No single technique is enough to fully explain a model's predictions. Attention weights, token attribution, and internal representations each have their own limitations.

Overall, the role switch demonstrated how GenAI can influence the direction and depth of a visualization investigation, while careful verification and critical interpretation remain important in both workflows.