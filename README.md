# Python for Automation

Scripts that automate tedious data tasks.

## `dictscraper/`: building a categorised IT glossary

A small pipeline that builds a dataset of computing terms and definitions:

1. **Scrape:** `scraper.py` (Ada Computer Science glossary) and `wikiscrape.py` / `wikiscrape2.py` (Wikipedia's *Glossary of computer science*) use Selenium and BeautifulSoup to collect each term and its definition.
2. **Clean:** `preprocess.py` normalises the text, and `convert_to_json.py` exports Excel to JSON.
3. **Categorise with an LLM:** `categories.py` sends each term to Mixtral-8x7B (Hugging Face Inference API) with a prompt that restricts the answer to a fixed list of categories (Algorithms, Data Structures, Networking, …).

The output datasets (`IT_Dictionary.json`, `IT_glossary.json`, and the `.xlsx` files) are included.

```bash
pip install selenium beautifulsoup4 pandas openpyxl langchain-huggingface
export HUGGINGFACEHUB_API_TOKEN=hf_your_token
cd dictscraper && python categories.py
```

---

**Author:** Ackah Divine Elikem · [GitHub](https://github.com/DivineElikem)
