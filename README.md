# Article generator

A Flask application that accepts a blog title and uses a LangChain prompt template to request an article from OpenAI.

[Read the generation endpoint](Artical-Generator-Using-OpenAI-main/app.py) · [Project files](Artical-Generator-Using-OpenAI-main/)

## How to explore

Follow the title from the JSON request at `/generate` into the prompt template, then back to the browser in the `output` field. Running generation requires a configured OpenAI credential.
