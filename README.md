# 📝 Python Text Analysis & Web Scraping

Este repositório contém um conjunto de ferramentas e estudos práticos em **Python** voltados para **Análise Textual (NLP)** e **Extração de Conteúdo Web (Web Scraping)**.

O projeto aborda desde a coleta automatizada de artigos e textos digitais até o processamento estatístico de palavras, filtragem de ruídos (*stopwords*) e geração de visualizações de dados textuais.

---

## 📂 Estrutura do Repositório

| Diretório / Arquivo          | Descrição                                                                                            |
| ---------------------------- | ---------------------------------------------------------------------------------------------------- |
| 📂 `data/`                   | Armazenamento de arquivos de texto brutos, datasets e arquivos processados.                          |
| 📓 `analise_texto.ipynb`     | Notebook focado em técnicas de PLN, incluindo tokenização, limpeza de texto e análise de frequência. |
| 📓 `analise_texto_web.ipynb` | Notebook para extração de conteúdo de sites e integração com o fluxo de análise textual.             |
| `.gitignore`                 | Configuração para ignorar ambientes virtuais, caches e arquivos temporários do Jupyter.              |

---

## 🛠️ Tecnologias e Bibliotecas Utilizadas

### Goose3

Utilizado para extrair automaticamente o conteúdo principal de artigos e páginas web, removendo elementos irrelevantes como anúncios e menus de navegação.

### NLTK (Natural Language Toolkit)

* `sent_tokenize` — Segmentação de textos em sentenças.
* `word_tokenize` — Tokenização de palavras.
* `FreqDist` — Distribuição de frequência dos termos.
* `stopwords` — Remoção de palavras de baixa relevância semântica.

### WordCloud

Geração de nuvens de palavras com suporte a personalização visual e exclusão de termos específicos.

### Matplotlib, NumPy e Pillow

Utilizados para:

* Visualização gráfica dos resultados;
* Manipulação de máscaras para WordCloud;
* Processamento de imagens e arrays.

---

## 🚀 Como Configurar e Executar

### 1. Clone o repositório

```bash
git clone https://github.com/4LLK4ZZ/analise_textual-python.git
cd analise_textual-python
```

### 2. Crie e ative o ambiente virtual

**Windows**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**Linux/macOS**

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Instale as dependências

```bash
pip install nltk wordcloud matplotlib numpy pillow goose3 notebook
```

### 4. Baixe os recursos do NLTK

```python
import nltk

nltk.download("punkt")
nltk.download("stopwords")
```

### 5. Inicie o Jupyter Notebook

```bash
jupyter notebook
```

---

## 📊 Funcionalidades

### 🌐 Extração de Conteúdo Web

* Coleta automatizada de artigos e páginas da internet.
* Limpeza de conteúdo HTML utilizando Goose3.

### 🧹 Limpeza e Pré-processamento

* Conversão para minúsculas;
* Remoção de pontuação;
* Filtragem de *stopwords*;
* Tokenização de texto.

### 📈 Análise Estatística

* Contagem de frequência de palavras;
* Identificação de termos mais relevantes;
* Exploração de padrões linguísticos.

### ☁️ Visualização de Dados

* Geração de nuvens de palavras;
* Uso de máscaras personalizadas;
* Visualização gráfica dos resultados.

---

## 🎯 Objetivos do Projeto

* Estudar técnicas de Processamento de Linguagem Natural (PLN);
* Automatizar a extração de conteúdo textual da web;
* Aplicar métodos estatísticos para análise de textos;
* Produzir visualizações intuitivas para interpretação dos dados.

---

## 📄 Licença

Este projeto está disponível para fins educacionais e de estudo. Sinta-se à vontade para utilizar e adaptar o código conforme sua necessidade.

---

## 👨‍💻 Autor

Desenvolvido por **4LLK4ZZ**.
