# RAG System with Hybrid Search and Contextual Retrieval

Edistynyt Retrieval-Augmented Generation (RAG) -järjestelmä, joka yhdistää semanttisen ja avainsanapohjaisen haun kontekstuaalisella chunk-rikastuksella ja LLM-pohjaisella uudelleenjärjestyksellä.

## 🎯 Ominaisuudet

- **Hybridihaku**: Yhdistää vektoripohjaisen semanttisen haun (VoyageAI) ja BM25-avainsanahaun
- **Reciprocal Rank Fusion (RRF)**: Älykäs tulosten yhdistäminen useista indekseistä
- **Kontekstuaalinen rikastus**: LLM lisää kontekstin jokaiseen chunk-osaan ennen indeksointia
- **LLM-pohjainen uudelleenjärjestely**: Claude Haiku optimoi lopulliset hakutulokset
- **Bulkkitoiminnot**: Välttää rate limiting -ongelmat

## 📋 Vaatimukset

### Asennettavat paketit

```bash
pip install anthropic voyageai python-dotenv
```

### API-avaimet

Tarvitset:
- **Anthropic API key** (Claude) - [Hanki täältä](https://console.anthropic.com/)
- **VoyageAI API key** (embeddings) - [Hanki täältä](https://www.voyageai.com/)

### .env tiedosto

Luo `.env` tiedosto projektin juureen:

```env
ANTHROPIC_API_KEY=sk-ant-api03-xxxxx
VOYAGE_API_KEY=pa-xxxxx
```

## 🚀 Pika-aloitus

### 1. Luo testidokumentti

Luo `report.md` tiedosto:

```markdown
# Q4 2023 Quarterly Report

## Executive Summary
Our company achieved record-breaking results in Q4 2023 with 35% revenue growth.

## Engineering Team Updates
The engineering team successfully resolved incident INC-2023-Q4-011 by implementing 
a new caching layer that reduced server response times by 40%. The fix was deployed 
on December 15th and has been stable since.

### Key Achievements
- Deployed microservices architecture
- Reduced technical debt by 25%
- Launched new API v2.0

## Sales Performance
Sales team exceeded quarterly targets by 120%. Key wins include:
- Enterprise contract with TechCorp ($2M ARR)
- Expansion into European markets
- 45% increase in customer retention

## Customer Success
Customer satisfaction scores improved from 4.2 to 4.8 out of 5. We reduced 
average support ticket resolution time from 48 hours to 6 hours.

## Financial Results
- Total revenue: $5.2M (+35% YoY)
- Operating expenses: $3.1M
- Net profit: $2.1M
- Cash runway: 24 months
```

### 2. Aja koodi

```bash
python rag_system.py
```

### 3. Tulokset

Koodi hakee automaattisesti vastauksen kysymykseen:
> "what did the eng team do with INC-2023-Q4-011?"

Odotettu tulos:
```
0.234 
Engineering Team Updates
The engineering team successfully resolved incident INC-2023-Q4-011 
by implementing a new caching layer...
---
```

## 🏗️ Arkkitehtuuri

### Komponentit

```
┌─────────────────────────────────────────┐
│         Käyttäjän kysely                │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│          Retriever                       │
│  (Reciprocal Rank Fusion)                │
└──────┬──────────────────┬────────────────┘
       │                  │
       ▼                  ▼
┌─────────────┐    ┌─────────────┐
│ VectorIndex │    │ BM25Index   │
│  (Semantic) │    │ (Keyword)   │
└─────────────┘    └─────────────┘
       │                  │
       └────────┬─────────┘
                ▼
       ┌─────────────────┐
       │   Reranker      │
       │  (Claude LLM)   │
       └─────────────────┘
                │
                ▼
       ┌─────────────────┐
       │ Top K tulokset  │
       └─────────────────┘
```

### Tiedonkulku

1. **Dokumentin käsittely**
   ```
   Dokumentti → Chunking (## otsikot) → Kontekstuaalinen rikastus → Indeksointi
   ```

2. **Hakuprosessi**
   ```
   Kysely → Parallelli haku (Vector + BM25) → RRF yhdistäminen → Reranking → Tulokset
   ```

## 📖 Käyttöesimerkit

### Esimerkki 1: Perushaku

```python
# Hae 3 relevantinta chunk-osaa
results = retriever.search("mikä oli Q4:n liikevaihto?", k=3)

for doc, score in results:
    print(f"Score: {score}")
    print(f"Content: {doc['content'][:200]}...")
    print("---")
```

### Esimerkki 2: Oma dokumentti

```python
# Lue oma dokumentti
with open("./oma_dokumentti.md", "r", encoding="utf-8") as f:
    document_text = f.read()

# Prosessoi ja indeksoi
chunks = chunk_by_section(document_text)
contextualized_chunks = []

for i, chunk in enumerate(chunks):
    context_parts = chunks[:2] + chunks[max(0, i-2):i]
    context = "\n".join(context_parts)
    contextualized_chunks.append(add_context(chunk, context))

retriever.add_documents([{"content": c} for c in contextualized_chunks])

# Hae
results = retriever.search("oma kysymyksesi", k=5)
```

### Esimerkki 3: Manuaalinen dokumentin lisäys

```python
# Luo uusi retriever
retriever = Retriever(bm25_index, vector_index, reranker_fn=reranker_fn)

# Lisää dokumentteja suoraan (ilman kontekstointia)
documents = [
    {"content": "Python on ohjelmointikieli"},
    {"content": "JavaScript toimii selaimessa"},
    {"content": "Rust on järjestelmäohjelmointikieli"}
]

retriever.add_documents(documents)

# Hae
results = retriever.search("mikä kieli toimii selaimessa?", k=1)
print(results[0][0]["content"])  # "JavaScript toimii selaimessa"
```

### Esimerkki 4: Ilman rerankeria

```python
# Luo retriever ilman LLM-rerankeria (nopeampi, halvempi)
retriever = Retriever(bm25_index, vector_index)  # ei reranker_fn parametria

results = retriever.search("kysymys", k=3)
```

### Esimerkki 5: Vain vektorihaku

```python
# Käytä vain semanttista hakua
vector_only_retriever = Retriever(vector_index)

results = vector_only_retriever.search("abstrakti konsepti", k=5)
```

### Esimerkki 6: Eri chunking-strategia

```python
# Chunk kiinteän koon mukaan (esim. 500 merkkiä)
def chunk_by_size(text, size=500, overlap=50):
    chunks = []
    start = 0
    while start < len(text):
        end = start + size
        chunk = text[start:end]
        chunks.append(chunk)
        start = end - overlap
    return chunks

chunks = chunk_by_size(document_text, size=1000, overlap=100)
```

## 🔧 Konfigurointi

### VectorIndex parametrit

```python
vector_index = VectorIndex(
    distance_metric="cosine",  # tai "euclidean"
    embedding_fn=generate_embedding
)
```

### BM25Index parametrit

```python
bm25_index = BM25Index(
    k1=1.5,      # Term frequency saturation (0.5-3.0)
    b=0.75       # Length normalization (0-1)
)
```

### Retriever parametrit

```python
results = retriever.search(
    query_text="kysymys",
    k=5,         # Kuinka monta tulosta palautetaan
    k_rrf=60     # RRF parametri (korkeampi = tasaisempi yhdistäminen)
)
```

### Kontekstuaalinen rikastus

```python
num_start_chunks = 2   # Kuinka monta alkuchunkia sisällytetään
num_prev_chunks = 2    # Kuinka monta edellistä chunkia sisällytetään
```

## 💡 Vinkkejä

### Optimoi kustannuksia

```python
# Välimuisti kontekstoiduille chunkeille
import pickle

cache_file = "contextualized_chunks.pkl"

try:
    with open(cache_file, "rb") as f:
        contextualized_chunks = pickle.load(f)
    print("Ladattiin välimuistista")
except:
    # Kontekstoi vain jos ei välimuistissa
    contextualized_chunks = [add_context(c, ctx) for c in chunks]
    with open(cache_file, "wb") as f:
        pickle.dump(contextualized_chunks, f)
```

### Progress tracking

```python
from tqdm import tqdm

for i, chunk in tqdm(enumerate(chunks), total=len(chunks)):
    contextualized_chunks.append(add_context(chunk, context))
```

### Virheenkäsittely

```python
import time

def add_context_safe(text_chunk, source_text, max_retries=3):
    for attempt in range(max_retries):
        try:
            return add_context(text_chunk, source_text)
        except Exception as e:
            print(f"Yritys {attempt + 1} epäonnistui: {e}")
            if attempt == max_retries - 1:
                print("Palautetaan alkuperäinen chunk")
                return text_chunk
            time.sleep(2 ** attempt)  # Exponential backoff
```

## 📊 Suorituskyky

### Kustannukset (arvio)

Oletetaan 50 chunkia dokumentissa:
- **Kontekstointi**: 50 x Claude Haiku -kutsu ≈ $0.05
- **Embeddings**: 50 x VoyageAI embed ≈ $0.01
- **Reranking**: 1 x Claude Haiku per haku ≈ $0.001
- **Yhteensä**: ~$0.06 per dokumentti + $0.001 per haku

### Nopeus

- Kontekstointi: ~2-5 sekuntia per chunk
- Indeksointi: <1 sekunti
- Haku: ~1-2 sekuntia (ilman rerankeria) tai ~3-5 sekuntia (rerankerin kanssa)

## 🐛 Yleisimmät ongelmat

### "FileNotFoundError: report.md"

**Ratkaisu**: Luo `report.md` tiedosto tai muuta polkua:
```python
with open("./sinun_tiedosto.md", "r") as f:
    report_text = f.read()
```

### "Rate limit exceeded"

**Ratkaisu**: Käytä `add_documents()` bulkkitoimintoa tai lisää viivettä:
```python
import time
for chunk in chunks:
    contextualized_chunks.append(add_context(chunk, context))
    time.sleep(1)  # Odota 1 sekunti
```

### "No results found"

**Syyt**:
- Dokumentissa ei ole `##` otsikoita → Lisää otsikot tai vaihda chunking-strategiaa
- Kysely ei vastaa dokumentin sisältöä → Kokeile eri kysymyksiä
- k-arvo liian pieni → Kasvata k-parametria

### "API authentication failed"

**Ratkaisu**: Tarkista `.env` tiedosto ja API-avaimet:
```bash
cat .env  # Näytä .env sisältö
```

## 📚 Lisäresurssit

- [Anthropic Claude Documentation](https://docs.anthropic.com/)
- [VoyageAI Documentation](https://docs.voyageai.com/)
- [BM25 Algorithm Explained](https://en.wikipedia.org/wiki/Okapi_BM25)
- [Contextual Retrieval Blog Post](https://www.anthropic.com/news/contextual-retrieval)

## 🤝 Kehitysideoita

Halutessasi parantaa järjestelmää:

1. **Metadata-suodatus**: Lisää päivämäärät, kirjoittajat, kategoriat
2. **Query expansion**: Laajenna kysymyksiä synonyymien avulla
3. **Semantic chunking**: Jaa dokumentti merkityksen mukaan, ei otsikoiden
4. **Hybrid scoring**: Säädä vector/BM25 painotuksia
5. **Caching**: Tallenna embeddings ja kontekstoidut chunkit
6. **Evaluation**: Lisää metriikat (MRR, NDCG, precision@k)

## 📝 Lisenssi

Vapaasti käytettävissä omiin projekteihin.

---

**Valmis käyttöön!** 🚀 Muokkaa `report.md` tiedostoa ja kyselyä tarpeidesi mukaan.