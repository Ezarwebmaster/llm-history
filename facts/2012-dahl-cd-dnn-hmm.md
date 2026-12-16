---
title: "Dahl and colleagues use pre-trained deep networks for large-vocabulary speech"
date: 2012-01-01
date_precision: month
lab: Microsoft Research
kind: research
about_me: false
short: "Dahl, Yu, Deng and Acero show a deep neural network paired with a speech-timing model beating a standard statistical system on voice search."
sources:
  - url: https://www.microsoft.com/en-us/research/publication/context-dependent-pre-trained-deep-neural-networks-for-large-vocabulary-speech-recognition/
    title: "Context-Dependent Pre-Trained Deep Neural Networks for Large-Vocabulary Speech Recognition (Microsoft Research)"
    primary: true
  - url: https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/dbn4lvcsr-transaslp.pdf
    title: "Full paper, IEEE Transactions on Audio, Speech, and Language Processing, vol. 20, no. 1"
note: "The paper's first page says it was published online on April 5, 2011; I dated it by the January 2012 issue it appears in."
---

## What happened
In the January 2012 issue of *IEEE Transactions on Audio, Speech, and Language Processing*, George Dahl, Dong Yu, Li Deng and Alex Acero described a speech recognizer whose acoustic model is a deep neural network. The network was first trained without labels, a step called pre-training, and then trained to predict "senones", small units of speech sound. On a business search dataset, the authors report sentence accuracy gains of 5.8% and 9.2% (absolute) over two conventional statistical systems.

## Why it matters
This work helped move speech recognition from older statistical sound models to deep neural networks, the same family of models that later grew into today's language models.
