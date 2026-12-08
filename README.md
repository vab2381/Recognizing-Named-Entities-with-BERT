# Named Entity Recognition with BERT

[Русская версия](README_RU.md) · [Russian notebook 1](bert_named_entity_recognition_01_RU.ipynb) · [English notebook 1](bert_named_entity_recognition_01_EN.ipynb) · [Russian notebook 2](bert_named_entity_recognition_02_RU.ipynb) · [English notebook 2](bert_named_entity_recognition_02_EN.ipynb)

## Business objective

The project extracts references to people, organizations, and places from Russian-language text, identifying each entity's boundaries and type. It evaluates how the amount of labeled data affects BERT fine-tuning and examines errors that persist after the training sample is expanded.

## Entity recognition task

IOB2 token classification identifies entity types and boundaries. The primary metric is entity-level F1 with matching span boundaries and type.

## Data and evaluation design

**WikiANN** provides word sequences and annotations for persons, organizations, and locations. The evaluation unit is a complete entity. BERT can split words into several subwords, so word IDs align the labels with the encoded sequence. Positions labeled −100 are ignored by the loss and evaluation. The models share the same test set.

## Experiments

1. **Annotation and tokenization checks.** The project examines entity frequencies and sentence lengths and prepares label alignment and dynamic padding.
2. **Small training sample.** Two learning rates are compared on 100 examples. **5×10⁻⁵** is selected with validation F1 of 0.4833 versus 0.3714 for **2×10⁻⁵**.
3. **Increase training size.** With the selected rate, the model is trained on 1,000 examples. F1 improves across all entity types, with locations showing the largest absolute gain in the saved comparison.
4. **Error diagnosis.** The analysis distinguishes missed spans, spurious spans, boundary errors, and wrong entity types. The saved exploration includes additional sentences beyond the dataset.

## Results

Entity-level **F1 increases from 0.0341 with an untrained head to 0.8027 after fine-tuning on 1,000 examples** on the common test set. Organizations remain harder to recognize than people and locations.

| Configuration | Test F1 |
| --- | ---: |
| Pretrained BERT with untrained NER head | 0.0341 |
| Fine-tuned on 100 examples | 0.4690 |
| Fine-tuned on 1,000 examples | **0.8027** |

The last model reaches **precision of 0.7808** and **recall of 0.8260**. The recorded error count decreases from **9,287 to 3,198** relative to the 100-example model.

The linked notebooks show saved results from the original run, including selected aggregate outputs.

![Sentence length in the training data](results.png)

## Interpretation

WikiANN annotations and Wikipedia text define the scope of the reported evaluation. NER for another document domain needs suitable labels and a separate assessment. Model weights and the input dataset are excluded. The two notebooks cover data preparation and training experiments separately.

**Tools.** PyTorch, Hugging Face Transformers, Datasets, and seqeval.

## Project materials

- [Exploration and tokenization](bert_named_entity_recognition_01_EN.ipynb)
- [Training and evaluation](bert_named_entity_recognition_02_EN.ipynb)
- [Dependencies](requirements.txt) from the original project.
