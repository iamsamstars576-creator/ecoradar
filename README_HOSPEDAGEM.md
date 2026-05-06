# EcoRadar — publicação no Streamlit Community Cloud

Este pacote já está organizado para hospedagem do dashboard em Streamlit.

## Estrutura principal

```text
app.py
requirements.txt
ecoradar_logo.png
data/
  simqua.csv
```

## Como testar localmente

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Como publicar

1. Crie um repositório no GitHub.
2. Envie todos os arquivos desta pasta para o repositório.
3. Acesse o Streamlit Community Cloud.
4. Clique em **New app**.
5. Selecione o repositório do GitHub.
6. Configure o campo **Main file path** como:

```text
app.py
```

7. Clique em **Deploy**.

## Observação

O arquivo `data/simqua.csv` foi combinado a partir das bases SIMQUA do projeto para que o aplicativo encontre automaticamente a fonte local esperada.
