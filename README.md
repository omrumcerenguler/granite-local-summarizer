# Local Hierarchical Document Summarizer with IBM Granite & Ollama

This project is a local-first rewrite of the Granite workshop summarization flow. It turns the original cloud-dependent AI workshop into a private, offline-capable pipeline that runs on Apple Silicon, including M4-class machines, with local model serving through Ollama and notebook-based document summarization using IBM Granite.

The repository still retains the broader workshop structure, but the core experience for this local setup is the document summarization notebook in [notebooks/Summarize.ipynb](notebooks/Summarize.ipynb). That notebook demonstrates hierarchical summarization for long documents such as H.D. Thoreau's _Walden_ by chunking the source text, summarizing each chunk, and then collapsing those summaries into a final response.

## Overview

### English

- Local, private summarization pipeline for long documents.
- Designed to replace cloud-only dependencies with locally hosted inference.
- Uses LangChain integrations, Docling-based hierarchical chunking, and IBM Granite 4.1 3B-Instruct through Ollama when available.
- Falls back to a hosted Granite path when local serving is not available.
- Optimized for notebook-driven experimentation in Jupyter on macOS.

### Türkçe

- Uzun belgeler için yerel, özel ve çevrimdışı çalışabilen özetleme hattı.
- Bulut bağımlılıklarını yerel çalışan çıkarım katmanı ile değiştirmek için tasarlandı.
- LangChain entegrasyonları, Docling tabanlı hiyerarşik parçalama ve uygun olduğunda Ollama üzerinden IBM Granite 4.1 3B-Instruct kullanır.
- Yerel servis kullanılamıyorsa barındırılan Granite yoluna geri döner.
- macOS üzerinde Jupyter ile defter tabanlı deneyler için optimize edilmiştir.

## Technical Highlights / Teknik Öne Çıkanlar

### 1. Cloud to Local Migration / Buluttan Yerelleştirme

The summarization notebook uses `langchain_ollama` to talk to a locally served Granite model and can fall back to `langchain_replicate` when a local Ollama server is not available. The notebook is built around IBM Granite 4.1 3B-Instruct, with a large context window and deterministic generation settings for reproducible local runs.

Özetleme defteri, yerel olarak servis edilen Granite modeline bağlanmak için `langchain_ollama` kullanır; yerel Ollama sunucusu yoksa `langchain_replicate` ile geri dönüş yapar. Defter, tekrar üretilebilir yerel çalıştırmalar için geniş bağlam penceresi ve deterministik üretim ayarlarıyla IBM Granite 4.1 3B-Instruct etrafında tasarlanmıştır.

### 2. Dependency Hell Resolution / Bağımlılık Kaosunu Çözme

The workspace includes notebook-level imports for `ibm_granite_community`, `transformers`, `docling`, and `docling_core`. The notebook pattern relies on dynamic runtime checks and fallback imports so that Jupyter sessions can resolve `ibm_granite_community.notebook_utils`, `TokenizerChatPromptTemplate`, and other helpers even when Python environment discovery is inconsistent on macOS or Python 3.13 setups.

Çalışma alanı, `ibm_granite_community`, `transformers`, `docling` ve `docling_core` için defter düzeyinde içe aktarmalar içerir. Defter modeli, macOS veya Python 3.13 kurulumlarında ortam keşfi tutarsız olduğunda bile Jupyter oturumlarının `ibm_granite_community.notebook_utils`, `TokenizerChatPromptTemplate` ve diğer yardımcıları çözebilmesi için dinamik çalışma zamanı kontrollerine ve geri dönüşlü içe aktarmalara dayanır.

### 3. Hierarchical Summarization / Hiyerarşik Özetleme

[notebooks/Summarize.ipynb](notebooks/Summarize.ipynb) uses `DocumentConverter` and `HierarchicalChunker` from Docling to analyze document structure, merge chunks by chapter headings, summarize each chunk, and then summarize the summaries. This is the key technique that allows the notebook to process a book larger than the model context window.

[notebooks/Summarize.ipynb](notebooks/Summarize.ipynb), belgenin yapısını analiz etmek için Docling içinden `DocumentConverter` ve `HierarchicalChunker` kullanır; parçaları bölüm başlıklarına göre birleştirir, her parçayı özetler ve ardından bu özetleri tekrar özetler. Bu teknik, defterin model bağlam penceresinden daha büyük kitapları işleyebilmesini sağlar.

## Tech Stack / Teknoloji Yığını

### Core tools discovered in this workspace

- Python 3.13
- Jupyter Notebooks
- IBM Granite models
- Ollama
- Replicate
- LangChain
- Docling
- `docling_core`
- `transformers`
- `requests`
- `IPython`

### LangChain and notebook integrations observed in the notebooks

- `langchain_ollama`
- `langchain_replicate`
- `langchain_community`
- `langchain_core`
- `langchain_chroma`
- `langchain_huggingface`
- `langchain_text_splitters`
- `langchain_classic`

### Workshop and documentation stack

- MkDocs
- Material for MkDocs
- GitHub Pages
- Markdown-based lab documentation

## Repository Structure / Depo Yapısı

```text
granite-workshop/
├── docs/                  # Workshop pages and lab guides
├── notebooks/             # Jupyter notebooks for the workshop labs
├── src/                   # Local import anchor for notebook-friendly code
├── .github/               # CI, notebook, and automation workflows
├── mkdocs.yml             # MkDocs site configuration
├── README.md              # Project overview and local setup guidance
└── LICENSE                # License terms
```

## What This Repository Does / Bu Depo Ne Sağlar

### English

This repository packages a hands-on workshop for Granite-based AI workflows, with an emphasis on local notebook execution, document summarization, retrieval-augmented generation, multimodal RAG, entity extraction, and time-series forecasting. The local summarization path is the most relevant part for this workspace, but the surrounding lab structure remains available for broader experimentation.

### Türkçe

Bu depo, Granite tabanlı yapay zeka iş akışları için uygulamalı bir atölye sunar; yerel notebook çalıştırma, belge özetleme, retrieval-augmented generation, multimodal RAG, entity extraction ve zaman serisi tahmini üzerinde durur. Bu çalışma alanı için en ilgili bölüm yerel özetleme akışıdır; ancak çevresindeki laboratuvar yapısı daha geniş deneyler için de korunmuştur.

## Getting Started / Başlangıç

### 1. Create and activate a virtual environment

```bash
cd /Users/ceren_m4/Desktop/granite_workshop/granite_workshop/granite-workshop
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

### 2. Install the notebook dependencies

```bash
pip install "git+https://github.com/ibm-granite-community/utils.git" \
  transformers \
  docling \
  langchain-community \
  langchain-openai \
  langchain-ollama \
  langchain-replicate \
  langchain-huggingface \
  langchain-chroma \
  langchain-classic \
  langchain-text-splitters
```

### 3. Start Ollama locally

```bash
ollama serve
ollama pull granite4.1:3b
```

### 4. Open the summarization notebook

```bash
jupyter notebook notebooks/Summarize.ipynb
```

## Notebook Import Fix / Notebook İçe Aktarma Düzeltmesi

If Jupyter cannot locate `ibm_granite_community`, add the repository `src` directory to `sys.path` before importing local package helpers.

Jupyter `ibm_granite_community` paketini bulamazsa, yerel yardımcıları içe aktarmadan önce depo `src` dizinini `sys.path` içine ekleyin.

```python
import sys
sys.path.append("/Users/ceren_m4/Desktop/granite_workshop/granite_workshop/granite-workshop/src")
```

## Notes on the Summarization Flow / Özetleme Akışı Notları

- The notebook summarizes H.D. Thoreau's _Walden_ from Project Gutenberg.
- Docling is used to preserve document structure while chunking.
- Chunks are grouped by headings so the model sees coherent sections.
- The final summary is generated by collapsing intermediate summaries into one answer.
- Ollama is preferred for fully local execution on Apple Silicon.

- Defter, H.D. Thoreau'nun _Walden_ eserini Project Gutenberg üzerinden özetler.
- Docling, parçalama sırasında belge yapısını korumak için kullanılır.
- Parçalar başlıklara göre gruplanır; böylece model tutarlı bölümler görür.
- Nihai özet, ara özetlerin tek bir yanıtta birleştirilmesiyle üretilir.
- Apple Silicon üzerinde tamamen yerel çalışma için Ollama önceliklidir.

## License & Authors / Lisans ve Yazarlar

See the [LICENSE](./LICENSE) file for the license terms.

Lisans koşulları için [LICENSE](./LICENSE) dosyasına bakın.

- [BJ Hargrave](https://github.com/bjhargrave)
- [Martin Hickey](https://github.com/hickeyma)
- [Ming Zhao](https://github.com/mingxzhao)
- IBM Granite Community notebook sources adapted for this workshop

## References / Referanslar

- [IBM Granite](https://www.ibm.com/granite)
- [Ollama](https://ollama.com)
- [Docling](https://docling-project.github.io/docling/)
- [LangChain](https://www.langchain.com/)
- [Jupyter](https://jupyter.org/)
