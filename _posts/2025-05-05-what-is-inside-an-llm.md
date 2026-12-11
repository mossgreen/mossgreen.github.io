---
description: "A downloaded LLM file holds weights (billions of learned numbers, about 99.9% of the bytes) and metadata (a small header that says how to read them). The program that computes with them is separate. Qwen3-30B-A3B 8-bit is the example."
title: "What Is Inside an LLM File?"
tags:
- ai
- llm
search: true
toc: true
toc_label: My Table of Contents
toc_icon: cog
classes: wide
---

I downloaded Qwen3-30B-A3B, 8-bit. It came out a week ago, at the end of April 2025. It is one file, about 32 GB. The file is in GGUF format, which packs everything into one file. Other formats split the same parts across several files. What exactly is in it?

An LLM is a function. It takes a sequence of tokens, which are words or pieces of words, and returns a score for every token that could come next. The file stores the function's parameters, called **weights**, and the **metadata** that a program needs to load them. The program that does the computing is separate. I call it the **runtime**.

**TL;DR**

- The file holds 30.5 billion learned numbers and a small header that says how to read them. The numbers take about 99.9% of the bytes.
- The program that computes with the numbers is outside the file. So are the training text and your conversation.
- Using the model never changes the file, so the model does not learn from your conversations.

```text
model file
├── weights (the numbers)                 ← learned · during training
│   ├── embedding table
│   ├── transformer layers × 48
│   │   ├── attention weights
│   │   └── expert weights (128 experts, 8 active)
│   └── output head
└── metadata (how to read the numbers)
    ├── architecture config               ← chosen by engineers · before training
    ├── tokenizer                         ← computed from text · before training
    ├── chat template                     ← written by engineers · before training
    └── quantization info                 ← computed from weights · after training

runtime (a separate program)              ← does the computing
```

## 1. Weights

A weight is one learned number. Training set its value; inference only reads it. The file groups the weights into three parts, in the order a token passes through them.

### 1.1 Embedding table

The embedding table is a lookup table with about 152,000 rows, one per vocabulary entry. It turns each token into a vector, the form that the rest of the model computes on.

### 1.2 Transformer layers

The model has 48 layers. Each layer has the same structure and holds two kinds of weights.

**Attention weights** are matrices that let each token use information from the tokens before it.

**Expert weights** belong to 128 small networks called experts. A small router picks 8 of them for each token. This explains the "A3B" in the name: the file stores 30B parameters, and about 3B are active for each token.

### 1.3 Output head

The output head reverses the embedding table. It turns the final vector into a score for every vocabulary entry. The runtime picks the next token from these scores.

## 2. Metadata

| Part | Question it answers |
|---|---|
| Architecture config | What shape? 48 layers, vector width, expert counts |
| Tokenizer | How does text become token IDs, and back? |
| Chat template | How does a conversation become one text? |
| Quantization info | How do the stored 8-bit integers decode to real values? |

The metadata tells the runtime how to load the numbers. The runtime's own code says how to compute with them: what attention does, what an expert does, and in what order.

**Quantization** is why the file says "8-bit". Each original 16-bit weight was rounded to fit in 8 bits, which halves the size and loses a little precision. The metadata names the method, and the scale factors that decode the integers sit beside the weights.

## 3. One prediction, step by step

Give the model the text "The sky is" and ask for the next token. The runtime performs every step below. The file supplies the tokenizer and the numbers. Real vectors here have 2048 numbers. The ones below are shortened to 4, and their values are made up.

Step 1. The runtime uses the tokenizer (metadata) to split the text into tokens and give each one an ID from the vocabulary: "The" → 785, " sky" → 12884, " is" → 374. This is a dictionary lookup that uses no weights.

Step 2. Each ID selects one row of the embedding table (weights). Row 12884 might be `[0.11, -0.62, 0.40, 0.05]`. The runtime now holds three vectors, one per token.

Step 3. The attention weights score how relevant each earlier token is to the last position:

```text
"The" → 0.05    " sky" → 0.80    " is" → 0.15
```

The runtime adds a weighted average of all three vectors to the last one, and " sky" dominates it. This is how the next-word prediction comes to depend on *sky* rather than on *is* alone.

Step 4. The runtime multiplies the vector by the router's small matrix (weights) and gets one score per expert. The 8 highest-scoring experts each transform the vector. The other 120 go unused for this token.

Steps 3 and 4 repeat through all 48 layers.

Step 5. The runtime multiplies the final vector against the output head (weights). The result is one score per vocabulary entry, about 152,000 scores:

| Token | Score |
|---|---|
| " blue" | 14.2 |
| " clear" | 11.9 |
| " falling" | 7.3 |
| " purple" | 5.1 |

Step 6. The runtime picks one token from the highest scores, often at random, which is why the same prompt can give different answers. Here it picks " blue". The tokenizer (metadata) converts the ID back to text. The runtime appends " blue" to the input and runs all six steps again for the next token.

A chat works the same way. The runtime uses the chat template (metadata) to write the whole conversation as one text, and the model continues that text token by token.

The model never looked up the fact "the sky is blue". The file stores no such sentence. The score 14.2 exists because, in the training text, tokens like " blue" followed contexts like this one more often than others, and training adjusted the weights to reproduce that.

## 4. Where each part came from

| Part | When fixed | Decided by |
|---|---|---|
| Architecture config | Before training | Engineers |
| Tokenizer | Before training | An algorithm run on sample text |
| Chat template | Before training | Engineers |
| Weights | During training | Gradient descent |
| Quantization info | After training | Arithmetic on the finished weights |

Before training, engineers chose the architecture: 48 layers, the vector width and 128 experts. They also wrote the chat template. An algorithm called byte-pair encoding built the tokenizer. It scans a large text sample, merges the most frequent pair of symbols into one token, and repeats about 151,000 times. Common words end up as single tokens; rare words stay as fragments.

Training starts with all 30.5 billion weights as random numbers. The model reads about 36 trillion tokens and, at each position, predicts the next one. After each prediction, training adjusts every weight by a tiny amount in the direction that reduces the error. No person sets any weight. The builders selected the training text from web pages, books and code. The file does not hold that text, only the numbers it produced.

After training, a compression pass measured the range of each block of 16-bit weights and computed the scale factor that maps the block to 8-bit integers. This step trades precision for file size.

## 5. What is not inside

| Not in the file | Where it is |
|---|---|
| The program | In the runtime, such as llama.cpp, Ollama or LM Studio |
| The training text | With the builders |
| Your conversation | In the chat app, which sends it again with every message |
| The choice of the next token | In the runtime and its settings |

The file cannot run itself. A runtime reads the metadata, loads the weights and does the arithmetic. The file also holds no facts stored as sentences and nothing you can search. What the model knows exists only as the values of its 30 billion numbers.

Using the model never changes the file. The model does not learn from your conversations, and it seems to remember one only because the chat app sends it again. The same file can also answer differently in another runtime or with other settings.
