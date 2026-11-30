# Coffee Barista RAG Agent

An AI-powered coffee recommendation assistant built using Google Agent Development Kit (ADK), Gemini and Google Cloud Firestore Vector Search. The application understands customer preferences and recommends relevant drinks and pastries from a structured coffee shop menu.

## 1. Project Overview

The Coffee Barista RAG Agent provides a conversational experience for customers who need help choosing coffee and pastries based on preferences such as taste, temperature, dietary requirements and allergens.

Instead of relying only on the language model's general knowledge, the agent retrieves relevant menu items from Firestore using vector similarity search. Recommendations are grounded in the retrieved menu information.

## 2. Business Problem

Customers may find it difficult to choose from a menu when they have specific preferences or dietary requirements. This project addresses that problem through a conversational AI assistant that understands natural-language preferences and retrieves relevant menu options.

## 3. Project Objectives

- Build an AI-powered conversational barista.
- Understand customer preferences expressed in natural language.
- Retrieve relevant menu items using semantic vector search.
- Ground recommendations in actual menu descriptions, tags and allergens.
- Provide a simple chat interface with a visible menu.

## 4. Key Features

- **Conversational recommendations:** Customers can describe preferences such as strong coffee, cold drinks or dairy-free pastries.
- **Semantic menu retrieval:** Generates query embeddings and searches the Firestore menu collection.
- **Preference-aware recommendations:** Uses menu tags, descriptions and allergen information.
- **Grounded responses:** Recommends only items returned by the retrieval tool.
- **Clarification:** Asks one friendly clarifying question when preferences are vague.
- **Interactive menu:** Displays menu names, prices, descriptions, tags and allergens in the Streamlit sidebar.

## 5. Technology Stack

| Component | Technology |
|---|---|
| User interface | Streamlit |
| Agent framework | Google Agent Development Kit (ADK) |
| Language model | Gemini 3.5 Flash |
| Embedding model | text-embedding-005 |
| Database | Google Cloud Firestore |
| Retrieval | Firestore Vector Search |
| Similarity measure | Cosine distance |
| Programming language | Python |
| Deployment | Google Cloud Run |

## 6. System Architecture

1. A customer enters a preference through the Streamlit chat interface.
2. The Google ADK agent interprets the request.
3. The agent invokes the `get_menu()` retrieval tool.
4. The tool generates a query embedding using `text-embedding-005`.
5. Firestore performs vector similarity search against the menu collection.
6. Up to three matching menu documents are returned.
7. Gemini uses the retrieved information to formulate a recommendation.

## 7. RAG Workflow

### Menu preparation

The `menu.json` file contains structured menu information, including item names, descriptions, prices, tags and allergens.

The `seed.py` script generates embeddings from each item's name and description, then stores the resulting vectors alongside the menu data in Firestore.

### Query-time retrieval

The `get_menu()` function in `agent.py`:
- Accepts the customer's search query.
- Generates a query embedding.
- Searches the Firestore `menu` collection.
- Uses cosine distance for similarity matching.
- Retrieves up to three matching documents.
- Removes embedding vectors from the returned data.

### Recommendation generation

The Gemini-powered agent uses retrieved menu information to formulate a natural-language recommendation. Its instructions restrict recommendations to retrieved menu items and require consideration of menu tags, descriptions and allergens.

## 8. Repository Structure

```text
coffee-barista-rag-agent/
├── app.py
├── agent.py
├── seed.py
├── menu.json
├── requirements.txt
├── README.md
└── .gitignore
```
| File | Description |
|---|---|
| `app.py` | Streamlit application and chat interface |
| `agent.py` | ADK agent and Firestore retrieval tool |
| `seed.py` | Generates embeddings and seeds Firestore |
| `menu.json` | Structured coffee shop menu |
| `requirements.txt` | Python dependencies |

## 9. Prerequisites

- Python 3.11 or compatible version.
- A Google Cloud project.
- A Firestore database named `coffee-menu`.
- Firestore vector search configured for the menu collection.
- Access to Gemini and the text embedding model.
- Google Cloud Application Default Credentials.
- Appropriate Firestore and Vertex AI permissions.

## 10. Installation and Configuration

Clone the repository:

```bash
git clone https://github.com/N0sAkA/coffee-barista-rag-agent.git
cd coffee-barista-rag-agent
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
gcloud auth application-default login
export PROJECT_ID="your-google-cloud-project-id"
export REGION="your-google-cloud-region"
gcloud config set project "$PROJECT_ID"
```

## 11. Seeding Menu Data

After configuring the Google Cloud project, region and authentication, run:

```bash
python seed.py
```

The script generates embeddings for menu items and writes the resulting documents to the Firestore `menu` collection.

**Note:** Running this script writes data to Firestore. Review the target project and collection before executing it.

## 12. Running the Application

Start Streamlit:

```bash
streamlit run app.py
```

## 13. Original Cloud Run Deployment

- Service: `coffee-barista`
- Region: `asia-south1`
- Project: `ai-agent-barista-507007`
- Port: `8080`

Original runtime command:

```bash
python3 -m streamlit run app.py --server.port=$PORT --server.address=0.0.0.0 --server.enableCORS=false --server.enableXsrfProtection=false
```

## 14. Security Considerations

- Do not commit API keys, service account keys or local credential files.
- Use Google Cloud Application Default Credentials for local development.
- Apply least-privilege IAM permissions to Firestore and Vertex AI.
- Review the target Firestore database before running the seed script.

## 15. Scope and Limitations

- The local `menu.json` contains eight menu items.
- The retrieval tool returns up to three matching documents.
- Recommendations depend on menu descriptions, tags and allergen information.
- The application uses an in-memory ADK runner and Streamlit session state.
- Cloud resources and live database contents are not included in this repository.

## 16. Potential Future Enhancements

- Customer ratings and feedback.
- Order placement and tracking.
- Inventory and availability checks.
- Improved dietary and allergen filtering.
- Analytics on customer preferences.
- Persistent conversation history.

## 17. Acknowledgements

Developed as part of Google Cloud Gen AI Academy – Cohort 3.

---

**Project:** Coffee Barista RAG Agent
**Repository:** `coffee-barista-rag-agent`
**Owner:** `N0sAkA`
**Deployment platform:** Google Cloud Run
