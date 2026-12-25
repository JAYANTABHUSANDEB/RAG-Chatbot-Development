# Air India RAG Chatbot

A Streamlit chatbot that retrieves passages from Air India reference PDFs with Chroma and uses Amazon Bedrock to generate answers. It embeds document chunks with Amazon Titan Text Embeddings V2 and generates answers with Amazon Nova Pro.

## Run locally

1. Install dependencies with `python -m pip install -r requirements.txt`.
2. Configure AWS credentials locally with Bedrock access for the models and region configured in `main.py`.
3. From the repository root, run `python main.py` once to index the reference PDFs into the local Chroma store. For a fresh rebuild, move the old store aside before indexing.
4. Start the interface with `python -m streamlit run app.py`.

The chatbot answers from the indexed reference documents. The route guides are dated February 2025.

- `AirIndia/` contains reference PDFs.
- `test.py` contains a standalone Bedrock streaming example.
