# Project Viability Analyzer Logistic Regression

Este projeto consiste em um Jupyter Notebook projetado para analisar a viabilidade de projetos utilizando um modelo de **Regressão Logística**. Ele examina dados históricos para prever se um novo projeto é factível, rentável e alinhado aos objetivos da organização, apoiando a tomada de decisão baseada em dados.

## Sumário
- [Sobre o projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Arquitetura](#arquitetura)
- [Pré-requisitos](#pré-requisitos)
- [Instalação rápida](#instalação-rápida)
- [Configuração](#configuração)
- [Uso / Exemplos](#uso--exemplos)
- [Dados e contratos](#dados-e-contratos)
- [Testes e Métricas](#testes-e-métricas)
- [Contribuição](#contribuição)
- [Licença](#licença)
- [Autores / Contato](#autores--contato)

## Sobre o projeto
Analisar a viabilidade de um projeto é crucial para reduzir riscos e otimizar recursos. Este analisador utiliza **Machine Learning** para transformar decisões intuitivas em fundamentadas.

O sistema treina um modelo com base em projetos passados (sucesso ou fracasso) e características financeiras/estratégicas, gerando uma probabilidade de sucesso para novas iniciativas.

**Objetivos principais:**
* Reduzir riscos e incertezas.
* Economizar recursos evitando projetos inviáveis.
* Fornecer critérios objetivos para decisões "Go / No-Go".

## Funcionalidades
* **Treinamento de Modelo:** Treina automaticamente um classificador de Regressão Logística caso não exista um modelo prévio salvo.
* **Persistência:** Salva o modelo treinado (`.joblib`), o escalonador (`scaler`) e as métricas de performance para reutilização.
* **Previsão de Viabilidade:** Recebe dados de novos projetos e retorna:
    * Classificação Binária (1 = Viável, 0 = Inviável).
    * Probabilidade de Sucesso (0 a 1).
* **Relatório de Métricas:** Exibe precisão, recall, f1-score e acurácia do modelo atual.

## Arquitetura
O projeto segue uma estrutura simples baseada em Notebooks e Scripts Python:

1.  **Entrada de Dados:** Arquivo CSV histórico (`data/projects_data.csv`) e dicionários para novos projetos.
2.  **Pré-processamento:** Padronização de dados (StandardScaler) para normalizar features como investimento e retorno.
3.  **Núcleo (Modelagem):**
    * Algoritmo: `LogisticRegression` (Scikit-Learn).
    * Divisão de dados: Treino e Teste (80/20).
4.  **Saída:** DataFrame com previsões e arquivos serializados em `jobs/`.

## Pré-requisitos
* **Python:** `>=3.13`
* **Gerenciador de pacotes:** `pip` ou `uv` (recomendado, visto o arquivo `uv.lock`).

**Dependências principais:**
* `pandas` (Manipulação de dados)
* `scikit-learn` (Modelagem e métricas)
* `joblib` (Serialização de objetos)
* `ipykernel` (Execução do notebook)

## Instalação rápida

1.  Clone este repositório:
    ```bash
    git clone [https://github.com/seu-usuario/project-viability-analyzer.git](https://github.com/seu-usuario/project-viability-analyzer.git)
    cd project-viability-analyzer
    ```

2.  Instale as dependências. Se estiver usando `pip`:
    ```bash
    pip install -r requirements.txt
    # Ou instale manualmente conforme o pyproject.toml:
    pip install pandas==2.3.3 scikit-learn==1.8.0 ipykernel>=7.1.0
    ```

    *Dica: Se estiver usando `uv`, basta rodar `uv sync`.*

## Configuração
A estrutura de pastas esperada pelo notebook é a seguinte:

```text
.
├── data/
│   └── projects_data.csv       # Dataset histórico (necessário para o 1º treino)
├── jobs/
│   ├── logistic_model.joblib   # Modelo salvo (gerado automaticamente)
│   └── ...                     # Métricas e scaler salvos
├── notebooks/
│   └── project-viability-analyzer...ipynb  # Notebook principal
└── pyproject.toml              # Definição do projeto e dependências
└── .gitignore
└── .python-version
└── README.md
└── uv.lock
```

## Uso / Exemplos
1.  Abra o notebook na pasta `notebooks/`.
2.  Execute as células de importação e definição da função `train_or_predict`.
3.  Para classificar novos projetos, defina uma lista de dicionários com as features necessárias:

```
new_projects = [
    {"investment": 50000, "expected_return": 80000, "impact_score": 7.5},
    {"investment": 200000, "expected_return": 250000, "impact_score": 6.0}
]

# Executa a previsão
predictions, metrics = train_or_predict(new_projects)

# Exibe os resultados
print(predictions)
```

Saída esperada:

```
investment  expected_return  impact_score  probability  viability
0       50000            80000           7.5     0.687836          1
1      200000           250000           6.0     0.114646          0
```

## Dados e contratos
O modelo espera os seguintes dados de entrada para treinamento e previsão:

```table
Coluna	        Tipo	    Descrição
investment	    Float	    Valor do investimento inicial.
expected_return	Float 	  Retorno financeiro esperado.
impact_score	  Float	    Nota de impacto estratégico (ex.: 0 a 10).
viability	      Int (0/1)	Target (apenas treino). 1 = Sucesso, 0 = Fracasso.
```

## Testes e Métricas
O modelo é avaliado automaticamente a cada retreino utilizando um conjunto de teste (20% dos dados). As métricas atuais incluem:
* Acurácia: Taxa geral de acertos.
* Precision & Recall: Para equilibrar falsos positivos e falsos negativos.
* F1-Score: Média harmônica entre precisão e recall.

```
                    0          1  accuracy   macro avg  weighted avg
precision    0.923077   0.814286     0.885    0.868681      0.886632
recall       0.902256   0.850746     0.885    0.876501      0.885000
f1-score     0.912548   0.832117     0.885    0.872332      0.885603
support    133.000000  67.000000     0.885  200.000000    200.000000
```

## CI / CD e Deploy (Opcional)
Atualmente, o projeto roda localmente via Jupyter Notebook.
* Evolução futura: O código pode ser refatorado para uma API (FastAPI/Flask) que consome o arquivo .joblib gerado aqui para servir previsões em tempo real.
* Observabilidade: Monitorar a "probability" dos novos projetos ao longo do tempo para detectar data drift (mudanças no perfil dos projetos).

## Contribuição
Contribuições são bem-vindas! Sinta-se à vontade para abrir *issues* ou enviar *pull requests*.

1.  Faça um Fork do projeto.
2.  Crie uma Branch para sua Feature (`git checkout -b feature/MinhaFeature`).
3.  Faça o Commit de suas mudanças (`git commit -m 'Adicionando nova feature'`).
4.  Faça o Push para a Branch (`git push origin feature/MinhaFeature`).
5.  Abra um Pull Request.

## Licença
Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## Autores / Contato
* **Nattam Pereira** - *Trabalho inicial* - Copyright (c) 2025
