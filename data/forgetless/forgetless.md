## Overview

Forgetless is a Rust library (crate `forgetless`) for context management in LLM applications. Given a token limit, it chunks text, code, PDFs and images, removes duplicate chunks, counts tokens with tiktoken-rs and returns the highest-priority content that fits.

## Features

- Chunking of text, code, PDFs and images
- Duplicate chunk removal
- Token counting with tiktoken-rs
- Relevance scoring with local embeddings (fastembed) and an optional local model through mistral.rs
- Caller-set priority levels and a relevance query
- Optional `server` feature with an axum HTTP API
- Optional `metal` and `cuda` features for GPU acceleration

## Links

- Repository: <https://github.com/pzzaworks/forgetless>
- Docs: <https://forgetless.pzza.works>
- Crate: <https://crates.io/crates/forgetless>

## Licensing

Open-source under the MIT license.
