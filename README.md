# StudyTrack IA

Projeto acadêmico do curso de **Análise e Desenvolvimento de Sistemas (ADS)** do Centro Universitário de Balsas (**UNIBALSAS**). O StudyTrack IA propõe apoiar estudantes no cadastro de disciplinas e atividades, acompanhamento de prazos, calendário e visualização de prioridades.

Este repositório reúne a continuidade da disciplina **Big Data e Ciências de Dados**, preservando as etapas de seleção da base (TED 01), preparação e análise exploratória (TED 02), modelagem com Machine Learning (TED 03) e integração dos resultados, ética, LGPD e Data Storytelling (TED 04).

## Integrantes

- Caio Vinícius Lima Soares
- David Rodrigues Costa
- Francisco Wesley de Souza Dias
- Pedro Henrique Guedes

**Professor:** Alex Rogaleski Marques  
**Período:** 2026.2

## TED 04 — Versão final (v4.0)

Entrega: 01/12/2026 | Valor: 2,0 pontos.

A etapa final consolida as TEDs 01 a 03 e relaciona os achados ao MVP, incluindo ética, privacidade, LGPD, limitações e perspectivas de evolução.

**Narrativa:** problema → dados → preparação → análise → modelagem → resultados → interpretação → responsabilidade → comunicação → evolução.

A base UCI contém 145 registros. O Random Forest obteve 37,93% de acurácia e F1-macro de 0,29 no teste reservado (11/29 acertos). Os resultados são experimentais; não demonstram integração do classificador ao MVP nem melhoria das notas. O tutor generativo e os indicadores descritivos são distintos da modelagem preditiva.

A análise ética considera desequilíbrio de classes, representatividade, riscos de rotulação, minimização de dados, controle de acesso e processamento externo de mensagens. Não há comprovação de conformidade integral com a LGPD nem auditoria de equidade por subgrupos.

### Conferência da entrega final

| Material | Situação |
| --- | --- |
| Documento Técnico Final v4.0 | Publicado: [Documento Técnico Final v4.0](docs/documento-final.pdf) |
| Apresentação final | Publicado: [Apresentação final](presentation/apresentacao-final.pdf) |
| Documentos anteriores | Preservados; links abaixo |
| Dados e notebooks | Preservados; links abaixo |
| Submissão | Link público do repositório no Portal do Aluno |

## Etapas do projeto de dados

| Etapa | Conteúdo | Documentação |
| --- | --- | --- |
| TED 01 | Definição do problema, necessidades de dados e seleção de base pública. | [PDF da TED 01](docs/TED01.pdf) |
| TED 02 | Inspeção, tratamento, análise exploratória, estatísticas e visualizações. | [PDF da TED 02](docs/TED02.pdf) |
| TED 03 | Classificação multiclasse de desempenho, comparação de classificadores e avaliação final. | [PDF final da TED 03 — 21 páginas](docs/TED03.pdf) |
| TED 04 | Integração dos resultados, ética, LGPD e Data Storytelling. | [Documento Técnico Final v4.0](docs/documento-final.pdf) |

**Declaração de uso de IA da TED 03:** [versão em PDF](docs/Declaracao_Uso_IA_TED03.pdf) e [transcrição em Markdown](docs/Declaracao_Uso_IA_TED03.md). O PDF publicado foi reconstituído a partir do texto do documento.

**Base utilizada:** [Higher Education Students Performance Evaluation — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/856/higher+education+students+performance+evaluation). O conjunto contém 145 observações e, na versão de modelagem, 31 preditoras e a variável-alvo `grade` com oito classes. A fonte original possui licença CC BY 4.0.


## Organização dos arquivos

```text
StudyTrack_IA/
├── README.md
├── docs/
│   ├── TED01.pdf
│   ├── TED02.pdf
│   ├── TED03.pdf
│   ├── Declaracao_Uso_IA_TED03.pdf
│   ├── Declaracao_Uso_IA_TED03.md
│   └── documento-final.pdf
├── presentation/
│   └── apresentacao-final.pdf
├── data/
│   ├── raw/
│   │   └── DATA.csv
│   └── processed/
│       ├── dataset_tratado.csv
│       └── dataset_modelagem.csv
└── notebooks/
    ├── TED01/
    │   └── README.md
    ├── TED02/
    │   └── TED02_limpeza_EDA.ipynb
    └── TED03/
        ├── TED03_modelagem.ipynb
        └── TED03_REPRODUCAO_LOCAL_EXECUTADA.ipynb
```

A TED 01 é documental e não possui notebook próprio. A pasta [notebooks/TED01/](notebooks/TED01/) contém a justificativa e o link para o documento. As versões antigas dos arquivos permanecem no histórico de commits do Git.

### Dados

- `data/raw/DATA.csv`: conjunto original, preservado.
- `data/processed/dataset_tratado.csv`: colunas renomeadas para leitura e análise.
- `data/processed/dataset_modelagem.csv`: 145 registros e 32 colunas, sem o identificador de estudante.

### Notebooks

- [TED 02 — limpeza e análise exploratória](notebooks/TED02/TED02_limpeza_EDA.ipynb)
- [TED 03 — notebook de modelagem](notebooks/TED03/TED03_modelagem.ipynb)
- [TED 03 — reprodução local com saídas](notebooks/TED03/TED03_REPRODUCAO_LOCAL_EXECUTADA.ipynb)

A reprodução publicada é **local**; ela não deve ser apresentada como execução comprovada no Google Colab.

## Tecnologias

Python, Pandas, NumPy, Matplotlib, Scikit-learn, Jupyter Notebook, Git e GitHub.

## Como executar os códigos

1. Clone o repositório e abra a pasta `StudyTrack_IA`.
2. Crie um ambiente Python, de preferência com `venv`.
3. Instale as bibliotecas necessárias:

   ```bash
   pip install pandas numpy matplotlib scikit-learn jupyter
   ```

4. Inicie o Jupyter:

   ```bash
   jupyter notebook
   ```

5. Abra o notebook da TED desejada e execute as células na ordem. A base preparada da TED 03 está em `data/processed/dataset_modelagem.csv`.

**Verificações esperadas na TED 03:** base de 145 × 32; divisão estratificada em 116 registros de treinamento e 29 de teste; resultados de validação cruzada e teste reservado documentados no notebook. Versões diferentes das bibliotecas podem demandar ajustes de compatibilidade.

## Resultados da TED 03

Foram comparados Regressão Logística, Árvore de Decisão e Random Forest com validação cruzada estratificada de cinco partes e **F1-macro** como métrica principal. Na reprodução técnica registrada, o Random Forest apresentou F1-macro médio de **0,227408** na validação cruzada. No teste reservado, obteve **0,288095** de F1-macro, **37,93%** de acurácia e **11 acertos em 29 registros**.

Esses resultados são limitados pelo tamanho da amostra e pelo desequilíbrio entre classes. Eles não demonstram desempenho suficiente para uso prático nem a priorização automática de atividades do StudyTrack IA.

## Situação de publicação

O [Pull Request nº 1](https://github.com/Francisco-alt-coder/StudyTrack_IA/pull/1) foi incorporado à branch principal (`main`) em 02/11/2026. O Documento Técnico final de 21 páginas e a declaração textual da TED 03 estão publicados. O [Documento Técnico Final da TED 04](docs/documento-final.pdf) e a [apresentação final](presentation/apresentacao-final.pdf) estão publicados na branch `main`. A execução registrada do notebook é local, não uma execução atestada no Colab. A submissão do link do repositório no Portal do Aluno deve ser feita pelos responsáveis.

## Conferência dos requisitos para envio da TED 03

O enunciado da disciplina solicita o Documento Técnico v3.0 acumulativo, os códigos, os dados necessários à reprodução e a submissão pelo link do repositório. Os arquivos da entrega estão organizados na branch principal (`main`):

| Requisito | Localização no repositório |
| --- | --- |
| Documento Técnico v3.0 para entrega | [`docs/TED03.pdf`](docs/TED03.pdf) |
| Continuidade documental das TEDs 01 e 02 | [`docs/TED01.pdf`](docs/TED01.pdf) e [`docs/TED02.pdf`](docs/TED02.pdf) |
| Códigos da modelagem e avaliação | [`notebooks/TED03/TED03_modelagem.ipynb`](notebooks/TED03/TED03_modelagem.ipynb) |
| Notebook com saídas registradas | [`notebooks/TED03/TED03_REPRODUCAO_LOCAL_EXECUTADA.ipynb`](notebooks/TED03/TED03_REPRODUCAO_LOCAL_EXECUTADA.ipynb) |
| Base original e tratada | [`data/raw/`](data/raw/) e [`data/processed/`](data/processed/) |
| Métricas, matriz de confusão e interpretação técnica | [Documento Técnico TED 03](docs/TED03.pdf) e [notebook com saídas](notebooks/TED03/TED03_REPRODUCAO_LOCAL_EXECUTADA.ipynb) |
| Declaração de uso de IA | [`docs/Declaracao_Uso_IA_TED03.pdf`](docs/Declaracao_Uso_IA_TED03.pdf) e versão `.md` |

O PR nº 1 foi integrado à `main` em 02/11/2026. O repositório é público e o endereço para informar no Portal do Aluno é **https://github.com/Francisco-alt-coder/StudyTrack_IA**.


## Conferência dos requisitos da TED 04

| Requisito | Localização |
| --- | --- |
| Documento final | [PDF v4.0](docs/documento-final.pdf) |
| Apresentação final | [Pitch técnico em PDF](presentation/apresentacao-final.pdf) |
| Dados originais e processados | [data/](data/) |
| Etapas e códigos | [notebooks/](notebooks/) |
| Documentos anteriores | [docs/](docs/) |

A estrutura solicitada está publicada. A TED 01 possui um README explicativo por ser documental. A submissão no Portal do Aluno deve ser realizada pela equipe.

## Continuidade e histórico

Este mesmo repositório preserva as TEDs anteriores e registra a continuidade da TED 04. Os dados originais, as versões processadas, os notebooks e os documentos permanecem separados para facilitar reprodução e conferência. Antes de apresentar resultados, confira a versão do notebook, as saídas e o documento técnico correspondente.
