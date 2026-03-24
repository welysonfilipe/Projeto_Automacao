# 🛒 Automação e Análise de Vendas E-commerce

Pipeline completo de dados: download automatizado no Kaggle com Selenium, análise exploratória com Pandas e visualização no Power BI.

---

## 📌 Sobre o Projeto

Este projeto automatiza todo o fluxo de coleta e análise de dados de vendas de um e-commerce, desde o download do dataset até a geração de um dashboard interativo com 3 páginas de análise.

**Dataset utilizado:** [E-Commerce Sales Performance Analysis](https://www.kaggle.com/) — Kaggle

---

## 🔧 Tecnologias Utilizadas

| Tecnologia | Finalidade |
|------------|------------|
| Python | Linguagem principal |
| Selenium | Automação do navegador e download do dataset |
| Pandas | Análise exploratória e tratamento dos dados |
| Matplotlib | Visualizações exploratórias durante a análise |
| Power BI | Dashboard interativo |

---

## 🚀 Como o Pipeline Funciona

### 1. Download Automático (Selenium)
O script abre o Google Chrome com um perfil de usuário configurado, navega até o Kaggle, pesquisa o dataset e realiza o download do arquivo `.zip` automaticamente — sem intervenção manual.

```python
# Configuração do navegador com diretório de download
caminho_download = r"D:\Projeto Automacao e Analise"
opcoes = webdriver.ChromeOptions()
opcoes.add_argument(r"user-data-dir=C:\selenium_profile")

prefs = {
    "download.default_directory": caminho_download,
    "download.prompt_for_download": False,
    "download.directory_upgrade": True,
    "safebrowsing.enabled": True
}
opcoes.add_experimental_option("prefs", prefs)
navegador = webdriver.Chrome(options=opcoes)
```

### 2. Extração do arquivo ZIP
Após o download, o arquivo `archive.zip` é extraído automaticamente para a pasta `base_kaggle/`.

```python
with zipfile.ZipFile('archive.zip', 'r') as zip_ref:
    zip_ref.extractall('./base_kaggle')
```

### 3. Análise Exploratória (Pandas)
Com o dataset carregado, é realizada uma análise exploratória completa:

- Verificação de shape, tipos de colunas e valores nulos (`.info()`)
- Estatísticas descritivas (`.describe()`)
- Contagem por categoria, produto e região (`.value_counts()`)
- Visualizações com histogramas e gráficos de barras
- Conversão do tipo da coluna `Profit` para `float`
- Exportação do DataFrame tratado para `.csv`

```python
vendas_df = pd.read_csv("base_kaggle/ecommerce_sales_data.csv", sep=",")

# Análise
vendas_df.shape
vendas_df.info()
vendas_df.describe()
vendas_df['Category'].value_counts()

# Exportação para o Power BI
vendas_df.to_csv("tabela_ecommerce", index=False)
```

### 4. Dashboard no Power BI
O CSV gerado é importado no Power BI para criação de 3 páginas de análise visual.

---

## 📊 Dashboard Power BI

### KPIs Gerais

| Métrica | Valor |
|--------|-------|
| Quantidade Vendida | 17.261 |
| Vendas Totais | $10.667.881 |
| Lucro Total | $1.844.665,21 |
| Margem de Lucro | 17,29% |
| Lucro Médio por Item | $527,05 |

---

### Página 1 — Geral

Visão macro do negócio com evolução das vendas ao longo dos meses, distribuição por região e vendas totais por categoria de produto.

![Dashboard Geral](prints/dashboard_geral.png)

---

### Página 2 — Produto

Análise detalhada por produto: ranking de volume de vendas, relação entre vendas/lucro/volume (scatter) e tabelas de quantidade e margem de lucro por produto.

![Dashboard Produto](prints/dashboard_produtos.png)

---

### Página 3 — Região

Comparativo de vendas e margem de lucro por região (West, East, South, North), distribuição por região e categoria em treemap e desempenho de cada produto por região.

![Dashboard Região](prints/dashboard_regiao.png)

---

## 📁 Estrutura do Repositório

```
📦 Projeto Automacao e Analise
├── projeto_auto_analise.ipynb   # Notebook com todo o código Python
├── tabela_ecommerce.csv         # Dataset tratado, exportado pelo Pandas
├── prints/                      # Capturas de tela do dashboard Power BI
│   ├── dashboard_geral.png
│   ├── dashboard_produto.png
│   └── dashboard_regiao.png
└── README.md
```

> **Nota:** Os arquivos `.pbix` (Power BI) e o dataset original do Kaggle não estão incluídos neste repositório.

---

## ▶️ Como Executar

1. Clone o repositório
2. Instale as dependências:
   ```bash
   pip install selenium pandas matplotlib
   ```
3. Configure o ChromeDriver compatível com sua versão do Chrome
4. Ajuste o `caminho_download` no notebook para o caminho desejado na sua máquina
5. Execute o notebook célula por célula

---

## 👤 Autor

Feito por **Welyson Filipe** · [LinkedIn](https://www.linkedin.com/in/welyson-filipe/) · [GitHub](https://github.com/welysonfilipe)
