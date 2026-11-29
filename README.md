# TravelRAG: a brochure-grounded travel assistant

A cross-platform Flutter chat app that answers travel questions **only from a set of real travel brochures**, using retrieval-augmented generation on Azure.

## Problem
A general chatbot will happily invent hotel names, prices and itineraries. A travel company wants an assistant that answers from *its own* brochures, and says so when the brochures don't cover the question.

## How it works

```
Flutter app (Riverpod)  ──POST /chat (full chat history)──▶  Flask API
                                                              │
                                                              ▼
                                         Azure OpenAI gpt-4o  +  "On Your Data"
                                                              │  vector query
                                                              ▼
                                         Azure AI Search index (7 PDF brochures,
                                         text-embedding-ada-002 embeddings)
```

1. **Indexing:** the 7 sample brochures from Microsoft's AI Studio set are chunked, embedded with `text-embedding-ada-002` and stored in an Azure AI Search vector index.
2. **Retrieval and generation:** the Flask `/chat` endpoint forwards the conversation to `gpt-4o` with an `azure_search` data source (`query_type: vector`), so each answer is grounded in the retrieved chunks.
3. **Conversation memory:** the app sends the whole chat history on each turn, so follow-up questions ("what about cheaper options there?") keep their context. The single-message request format still works.

## Tech stack
| Layer | Technology |
|---|---|
| Mobile/web client | Flutter, Dart, `flutter_riverpod` |
| API | Python, Flask (CORS enabled) |
| Retrieval | Azure AI Search (vector query) |
| Models | Azure OpenAI `gpt-4o`, `text-embedding-ada-002` |

## Setup

**Back end**
```bash
cd travel-rag-backend
pip install -r requirements.txt
cp .env.example .env   # endpoint, open_ai_key, search_url, search_key, index_name
python travel_rag_backend.py
```

**App**
```bash
flutter pub get
flutter run            # set the API base URL in lib/backend_services/api_service.dart
```

You'll need an Azure OpenAI resource with `gpt-4o` and `text-embedding-ada-002` deployments, plus an Azure AI Search index built from the [brochure set](https://github.com/MicrosoftLearning/mslearn-ai-studio/raw/main/data/brochures.zip).

## Project layout
```
lib/
  backend_services/api_service.dart   # HTTP client
  provider/chat_provider.dart         # Riverpod state, sends full history
  pages/chat_page.dart, components/   # UI
travel-rag-backend/
  travel_rag_backend.py               # Flask /chat → Azure OpenAI + AI Search
```

## Limitations and next steps
- No automated evaluation yet. Next: a small question set with expected brochure sources to measure grounding and refusal rate.
- Secrets are read from `.env`, which is not committed.
