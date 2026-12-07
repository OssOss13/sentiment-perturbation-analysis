# Phase II – GenAI Interaction Record

**Project:** Investigating Negation Sensitivity in DistilBERT Sentiment Classification

**Model:** `distilbert/distilbert-base-uncased-finetuned-sst-2-english` (6 layers, 12 attention heads, no additional training)

**Dataset:** Stanford Sentiment Treebank (SST-2); the 51 pairs accepted in Phase I (`phase1_negation_reviewed_ai_v1.csv`)

**GenAI Tool:** Claude (Anthropic)  <!-- CONFIRM: Phase I used ChatGPT. Write the tool(s) you actually used in Phase II. -->

**Notebook:** `notebooks/phase2_genai.ipynb`

---

## Interaction 01 – Scoping Phase II

**Prompt (paraphrased):**

Given our Phase I results (very different behavior for originally positive and originally negative sentences), what should the GenAI pair investigate in Phase II, using a technique that differs from the human pair's token attribution and internal-representation analysis?

**AI Suggestions:**

- Repeat the experiment with the contracted negation form (*isn't, aren't, wasn't, weren't*) on the same 51 pairs, so "not" and "n't" can be compared directly.
- Use attention analysis: how much DistilBERT attends to the negation word, layer by layer and head by head, and whether this differs between pairs whose prediction flips and pairs whose prediction does not.
- <!-- CONFIRM / ADD: any other directions the AI proposed that you rejected. -->

**Decision:** Accepted both directions.

**Impact on Investigation:**

Phase II was organized around two research questions: (RQ1) does the contracted form change predictions and confidence in the same way as "not", and (RQ2) does DistilBERT attend differently to the negation word when the prediction flips than when it does not. Three hypotheses (H1–H3) were written down before running the experiments and were treated as things to test, not assume.

---

## Interaction 02 – Building the Contracted-Negation Variants

**Prompt (paraphrased):**

How can we create contracted negation versions of the 51 accepted sentences so they are directly comparable to the Phase I "not" versions?

**AI Suggestions:**

- Build the contracted sentence from the original sentence by replacing the first *is / are / was / were* with *isn't / aren't / wasn't / weren't*, i.e., at the same position where Phase I inserted "not".
- Rebuild the "not" sentences with the same procedure and assert that they match the Phase I file exactly.
- Keep the pair IDs (`N001` …) in the Phase I order.

**Decision:** Accepted and implemented.

**Impact on Investigation:**

The rebuilt "not" sentences matched the Phase I reviewed file (the assertion passed), so the only difference between the two conditions is the form of negation.

---

## Interaction 03 – Designing the Attention Analysis

**Prompt (paraphrased):**

How can we measure whether DistilBERT attends to the negation word, in a way that is comparable across sentence lengths and across the two negation forms?

**AI Suggestions:**

- Load the model with `attn_implementation="eager"`, because the default fused attention does not return attention weights.
- Get the prediction and the attention weights from the same forward pass.
- Locate the negation token(s) with the tokenizer's character offsets. This matters for the contracted form, where the uncased tokenizer splits *isn't* into several tokens (`isn`, `'`, `t`) and all of them count as the negation word.
- Measure attention from `[CLS]` to the negation token(s) (the classifier reads the final `[CLS]` representation) and the average attention from the other tokens to the negation token(s).
- Compare against a uniform baseline (`relative_to_uniform` = last-layer `[CLS]` attention divided by the share an even spread would give), because raw attention to "n't" is larger almost by construction (several tokens are summed).
- Group pairs by whether the prediction flipped, and compare the groups within the same negation form.

**Decision:** Accepted and implemented.

**Impact on Investigation:**

This defined the measurements for RQ2 and avoided comparing raw attention values across forms or sentence lengths.

---

## Interaction 04 – Verifying the Implementation Before Trusting Results

**Prompt (paraphrased):**

What checks should we run before interpreting any attention results?

**AI Suggestions:**

- On one pair, check that the right tokens are identified as the negation word for both forms.
- Check that every attention row sums to 1.
- Check that the "not" results reproduce the Phase I probabilities.

**Decision:** Accepted and implemented.

**Outcome:**

- "not" was identified as one token; "n't" as three tokens (`aren`, `'`, `t`). Attention rows summed to 1.
- The maximum difference in P(positive) against the Phase I "not" results was 4.17e-06, which is consistent with Phase I having processed sentences in padded batches.

**Impact on Investigation:**

The Phase II pipeline is consistent with the Phase I results before any new comparison is made.

---

## Interaction 05 – Interpreting "not" vs. "n't" Results (RQ1)

**Prompt (paraphrased):**

Summarize and interpret the comparison between "not" and "n't" for the 51 pairs.

**AI Suggestions:**

- Compare mean probability change, flip rate, mean confidence change, and agreement between the two forms, separately for originally positive and originally negative sentences.
- List the pairs where the two forms give different predictions and inspect them individually.

**Decision:** Accepted.

**Experimental Outcome (from the actual outputs):**

| Measurement | Originally positive (29) | Originally negative (22) |
|---|---:|---:|
| Mean probability change, "not" | -0.8208 | +0.4172 |
| Mean probability change, "n't" | -0.7970 | +0.3483 |
| Flip rate, "not" | 89.66% | 54.55% |
| Flip rate, "n't" | 89.66% | 36.36% |
| Mean confidence change, "not" | -0.0182 | -0.0551 |
| Mean confidence change, "n't" | -0.0156 | -0.0890 |
| Same prediction under both forms | 100% | 81.82% |

Four pairs received different predictions under the two forms: N033, N038, N041 and N044. All four are originally negative, and in all four "not" gave POSITIVE while "n't" gave NEGATIVE.

**Impact on Investigation:**

For originally positive sentences the two forms behaved almost identically. For originally negative sentences the contracted form flipped fewer predictions than "not" (36.36% vs. 54.55%). The asymmetry between originally positive and originally negative sentences from Phase I is therefore present for both forms, and the form matters mainly for the originally negative group. These are observations on 51 pairs; the reasons for the four disagreements were not tested.

---

## Interaction 06 – Interpreting the Attention Results (RQ2)

**Prompt (paraphrased):**

Interpret the attention results: do flipped pairs show more `[CLS]` attention to the negation word than unchanged pairs, and which heads stand out?

**AI Suggestions:**

- Compare last-layer `[CLS]`-to-negation attention (relative to uniform) between flipped and unchanged pairs with a rank-based test, treating the p-values as a rough guide because some groups are small.
- List the five (layer, head) combinations with the highest mean `[CLS]`-to-negation attention for each form and outcome group.
- Check the relationship between attention and the change in P(positive) with a rank correlation, separately for originally positive and originally negative sentences.
- Phrase conclusions as "consistent or inconsistent with a hypothesis", not as proof, because attention weights show where information can flow, not why the model made a decision.

**Decision:** Accepted.

**Experimental Outcome (from the actual outputs):**

- Group sizes: "not": 38 flipped / 13 unchanged; "n't": 34 flipped / 17 unchanged.
- Mean last-layer `[CLS]` attention to the negation word relative to uniform: "not" 4.06 (flipped) vs. 3.19 (unchanged); "n't" 2.79 (flipped) vs. 2.16 (unchanged).
- For "not", the Mann-Whitney test gave U = 316.0, p = 0.139, so the difference is not statistically significant. <!-- ADD the "n't" test result from your notebook output; it was cut off in the output I read. -->
- Layer 5, head 11 had the highest mean `[CLS]`-to-negation attention in all four groups (0.61–0.72), with layer 5 head 6 and layer 6 head 11 also appearing among the top heads.
- Spearman correlations between attention and probability change were small (0.05–0.21).

**Impact on Investigation:**

Flipped pairs had somewhat higher attention to the negation word in both forms, which is in the direction of H2, but the difference is small and not significant for "not". The same few late-layer heads attend most to the negation word whether or not the prediction flips, so this analysis does not by itself explain the positive/negative asymmetry from Phase I (H3 is not clearly supported).

---

## Interaction 07 – Visualizations

**Prompt (paraphrased):**

Suggest interactive visualizations for the negation-form comparison and the attention analysis.

**AI Suggestions:**

1. A scatter plot of the change in P(positive) with "not" against the change with "n't", with a diagonal for "identical behavior".
2. Layer × head heatmaps of mean `[CLS]`-to-negation attention, one panel per form and outcome group, on a shared color scale.
3. A line plot of mean `[CLS]` attention to the negation word by layer.
4. A scatter plot of last-layer `[CLS]` attention (relative to uniform) against the change in P(positive), with hover text showing the sentence and the tokens treated as the negation word.

**Decision:** Accepted and implemented; exported as HTML files in `notebooks/figures/genai_pair/` (`phase2_01_…` to `phase2_04_…`).

**Impact on Investigation:**

The plots allow individual pairs to be inspected (for example, the pairs far from the diagonal in plot 1) and make the within-form comparison between flipped and unchanged pairs easier to see.

---

## Verification and Limitations

- The notebook was drafted with AI assistance and was not run when it was written. The numbers above come from running it, not from the AI's text.
- Only 51 pairs, and some groups are very small (for example, 13 unchanged pairs under "not"), so averages and p-values are fragile.
- The pairs come from AI-assisted candidate review (Phase I) and have not been fully verified by humans.
- Attention weights are not an explanation of the prediction. A head with high attention to the negation word does not prove that the model used it.
- "Flipped" means the prediction changed, not that it became correct; the modified sentences do not inherit the original SST-2 labels.
- AI-generated interpretations are treated as hypotheses. The findings section of the notebook still has to be written from the actual outputs.
