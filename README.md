# Forum question classification

I used TensorFlow to flag inappropriate questions in a dataset of about 261,000 forum posts.

[View the project on my website](https://www.kshitijdesai.com/projects/kaggle-hackathons)

## How it works

I weighted the classes during training and used a probability threshold of 0.92 to decide which questions to flag.

## Run on Kaggle

Import the notebook into Kaggle. Attach the competition input `toxic-questions-classification` and enable internet access to download the pretrained GloVe word vectors.
