# Forum question classification

I used TensorFlow to flag inappropriate questions in a dataset of about 261,000 forum posts.

[View the notebook](forum-questions.ipynb) · [Open the original on Kaggle](https://www.kaggle.com/code/kshitijdesai/public-text-hackathon-notebook-iisc-tensorflow)

## How it works

I weighted the classes during training and used a probability threshold of 0.92 to decide which questions to flag.

## Run on Kaggle

Import [the notebook](forum-questions.ipynb) into Kaggle. Attach the competition input `toxic-questions-classification` and enable internet access to download the pretrained GloVe word vectors.
