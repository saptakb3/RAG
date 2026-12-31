# Local RAG: Nutrition Textbook Q&A

A Retrieval Augmented Generation (RAG) notebook that answers questions about human nutrition from a 1,200-page textbook. It finds the most relevant passages and gives them to a Gemma model, which writes the answer.

[Open in Google Colab](https://colab.research.google.com/github/saptakb3/RAG/blob/main/rag_project.ipynb)

## How it works

```
PDF -> chunks -> embeddings -> top matches for the question -> Gemma -> answer + source pages
```

1. **Prepare:** reads the PDF with PyMuPDF and splits it into 1,680 chunks of up to 10 sentences.
2. **Embed:** turns each chunk into a 768-number vector with `all-mpnet-base-v2`.
3. **Retrieve:** embeds the question and picks the closest chunks by dot product.
4. **Generate:** asks Gemma to answer from those chunks, or to say the passages do not cover the question.

The notebook also compares answers with and without retrieval, and includes a small check of how often the right passage is found (Hit@1, 3 and 5).

## Tech stack

PyTorch, Sentence Transformers, Hugging Face Transformers, spaCy, PyMuPDF, pandas

## How to run

1. Open the notebook in Google Colab and select a GPU runtime (T4 is enough).
2. Accept the Gemma licence on [Hugging Face](https://huggingface.co/google/gemma-2b-it) and create an access token.
3. In Colab, open **Secrets** (the key icon), add the token as `HF_TOKEN`, and allow notebook access.
4. Choose **Runtime > Run all**.

The PDF is downloaded and the embeddings are created on the first run. No other files are needed.

## Limitations

- The model can still make mistakes, so check answers against the source pages it lists.
- Only the text is used. Tables and images are not handled well.
- The retrieval check uses 8 questions, so it is a quick test, not a benchmark.
- This is a learning project, not medical or dietary advice.

## Credits

- Based on [simple-local-rag](https://github.com/mrdbourke/simple-local-rag) by Daniel Bourke.
- Source text: [Human Nutrition: 2020 Edition](https://pressbooks.oer.hawaii.edu/humannutrition2/), University of Hawaiʻi.
