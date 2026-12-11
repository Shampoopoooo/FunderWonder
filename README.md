README
 · MD
# FunderWonder
 
FunderWonder is an AI research funding assistant that runs in Google Colab. Ask it in plain English to find grants, explain one, score how well it fits you, or save results to a Google Doc.
 
## Features
 
- **Grant search:** finds posted and forecasted opportunities on Grants.gov
- **Grant details:** retrieves the official synopsis or forecast, with a Tavily web search as a fallback
- **Match score:** rates a grant from 0 to 100 on relevance (40), eligibility (30) and funding type (30)
- **Full report:** searches posted grants and collects details for up to five
- **Google Docs export:** writes results to a new document
 
## Tech stack
 
| Purpose | Tool |
| --- | --- |
| Language model | Google Gemini |
| Agent framework | LangChain |
| Grant data | Grants.gov API |
| Web search | Tavily |
| Documents | Google Docs API |
| Environment | Google Colab |
 
## Setup
 
### 1. Get credentials
 
- A Gemini API key
- A Tavily API key
- A Google Cloud OAuth client (JSON file), with the Google Docs API enabled in the same project
 
### 2. Add Colab secrets
 
Open the key icon in Colab's sidebar, add these secrets and turn on notebook access for each.
 
| Secret | Value |
| --- | --- |
| `GOOGLE_API_KEY` | Gemini API key |
| `TAVILY_API_KEY` | Tavily API key |
| `GCP_CREDENTIALS` | Full contents of the OAuth client JSON file |
 
### 3. Run the notebook
 
Run the cells from top to bottom. When prompted, open the authorization link, allow access and paste the code back into the notebook.
 
## Usage
 
Change `test_query` in one of the last cells and run it:
 
```python
test_query = "Find me grants related to artificial intelligence in healthcare and save all the results with details to a Google Doc"
```
 
Other examples:
 
- `Which grant will give me $4000 for AI research?`
- `Is grant ID 359855 a good fit for me?` (add your background and needs for a useful score)
 
## How it works
 
1. The agent reads your request.
2. It chooses from five tools: `search_grants`, `get_grant_details`, `score_grant_match`, `search_grants_with_details` and `create_proposal_doc`.
3. It returns an answer, with a document link if it created one.
 
