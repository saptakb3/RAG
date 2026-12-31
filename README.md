# Local RAG: Nutrition Textbook Q&A

A Retrieval Augmented Generation (RAG) notebook that answers questions about human nutrition. It finds relevant passages in a textbook and passes them to a Gemma model running on the notebook's GPU.

## How it works

1. **Load embeddings:** reads text chunks and their embeddings from a CSV file.
2. **Retrieve:** embeds the question with `all-mpnet-base-v2` and picks the top 5 chunks by dot product.
3. **Augment:** adds those chunks to the prompt as context.
4. **Generate:** answers with `google/gemma-2b-it` or `google/gemma-7b-it`, chosen by available GPU memory.

The `ask()` function near the end of the notebook runs steps 2 to 4 together.

## How to run

1. Open `rag_project.ipynb` in Google Colab and select a GPU runtime.
2. Create `text_chunks_and_embeddings_df.csv` and upload it to the Colab session. This notebook does not create it. The [original notebook](https://github.com/mrdbourke/simple-local-rag) does.
3. Accept the Gemma licence on [Hugging Face](https://huggingface.co/google/gemma-2b-it) and create an access token.
4. In Colab, open **Secrets** (the key icon), add the token as `HF_TOKEN`, and allow notebook access.
5. Run the cells in order. The textbook PDF downloads automatically.

## Credits

- Based on [simple-local-rag](https://github.com/mrdbourke/simple-local-rag) by Daniel Bourke.
- Source text: [Human Nutrition: 2020 Edition](https://pressbooks.oer.hawaii.edu/humannutrition2/), University of Hawaiʻi.
