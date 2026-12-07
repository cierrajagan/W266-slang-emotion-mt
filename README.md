Does Chinese internet slang cause more emotion loss in Chinese→English machine translation, and does giving the translator slang definitions reduce that loss?

# Evaluating Emotion Preservation in Chinese Internet Slang with Context-Aware Machine Translation
By Katherine Huynh and Cierra Jagan
DATASCI 266 
Fall 2026

## Research questions

**RQ1**: Do slang posts lose their emotion more often than similar non-slang posts? (Slang posts vs. matched non-slang partners (standard translation))
**RQ2**: Do correct slang definitions in the prompt reduce that loss? (Correct definitions vs. standard translation (same slang posts) )
**RQ3**: Do wrong definitions make it worse? (Wrong definitions vs. standard translation (same slang posts) )


## Pipeline

SMP2020-EWECT "usual" posts
CHEER slang lookup
83 matched pairs per split (validation and test)
English translations
Emotion classification
Results

## Notebooks

 Notebook, what it does & main outputs 
- `01_download_data`: Downloads SMP2020-EWECT, HADQAET and CHEER, & saves clean copies. Ouputs `data/raw/`, `data/processed/`
- `02_split_usual`: Splits the "usual" subset, detects slang (CHEER), makes matched pairs. Ouputs `usual_splits.csv`, `rq1_matched_*.csv` 
- `03_qwen_translation_baseline`: Baseline Qwen translations. Outputs `baseline_translation/` 
- `03a_qwen_prompt_comparison`: Blind tests to choose the prompt & glossary placement. Ouputs  `baseline_prompt_comparison/` 
- `03c_qwen_translation_definitions`: Correct & incorrect definition translations. Ouputs  `context_aware_translation/`, `incorrect_definition_translation/` 
- `04_mBERT_emotion_classifier`: Baseline mBERT classifier (SMP Chinese + GoEmotions English). Ouputs `models/mbert_emotion_6class/` 
- `04b_mBERT_emotion_classifier_rebalanced`: mBERT with rebalanced "neutral" training. Ouputs `models/mbert_emotion_6class_rebalanced/` 
- `04c_xlmr_emotion_classifier_rebalanced`: XLM-R on rebalanced data. Ouputs `models/xlmr_emotion_6class_rebalanced/` 
- `5_mBERT_classification_and_evaluation`: Scores translations with baseline mBERT. Ouputs `results/*_mbert_predictions.csv` 
- `05b_classifier_diagnostic_final`: Tests all three classifiers on HADQAET human translations. Ouputs `results/classifier_diagnostic_*.csv` 
- `05c_xlmr_classification_and_evaluation`: Scores all translations with the final XLM-R. Ouputs `results_xlmr_v1/` 
- `6_Final_Analysis`: Metrics, McNemar tests, emotion & conditional analysis, and examples. Ouputs `analysis/*.csv`
- `6b_Final_Analysis_Plots` | Report figures. Ouputs `analysis/figures/` 