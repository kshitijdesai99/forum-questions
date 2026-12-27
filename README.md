# Forum question classification

I built a TensorFlow model to flag inappropriate forum questions. It identified 74% of inappropriate questions in validation, with 48% precision.

[View the project on my website](https://www.kshitijdesai.com/projects/kaggle-hackathons)

## Approach

The dataset contained 1,044,897 labelled questions. I held out 104,490 for validation, preserving the proportion of inappropriate questions in each split.

I used 300-dimensional GloVe word embeddings and two bidirectional gated recurrent unit layers. I weighted the classes during training because only 6,460 validation questions were labelled inappropriate.

## Results

The area under the receiver operating characteristic curve was 0.9447. At a decision threshold of 0.92, the model achieved an F1 score of 0.59 for inappropriate questions. Just under half of the questions it flagged were labelled inappropriate.

I applied the same threshold to the 261,221 unlabelled competition questions.

## Run on Kaggle

Import the notebook into Kaggle. Attach the competition input `toxic-questions-classification` and enable internet access to download the pretrained GloVe word vectors.
