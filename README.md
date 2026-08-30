============== LINK YOUTUBE =============
https://www.youtube.com/watch?v=RFkFZDHcRmA
=========================================


# Tech Challenge - Fase 1 (Pós IA para Devs)

Sistema de apoio ao diagnostico de cancer de mama usando Machine Learning, desenvolvido para o desafio da rede de hospitais focada em seguranca e saude da mulher.

## Dataset

**Breast Cancer Wisconsin (Diagnostic)**, carregado via `sklearn.datasets.load_breast_cancer` (nao precisa de download manual - vem embutido no scikit-learn). 569 pacientes, 30 features numericas extraidas de exames citologicos, target binario (maligno/benigno).

A escolha entre os datasets sugeridos no enunciado (Breast Cancer Wisconsin e PCOS) esta documentada e justificada em `01_exploracao_datasets.ipynb`. Optamos pelo Breast Cancer por ter mais literatura de referencia disponivel para aprofundar a discussao critica dos resultados. A analise exploratoria do PCOS foi mantida em `02_eda_pcos.ipynb` como registro do processo de decisao, mas nao faz parte da solucao final entregue - os outputs ja executados ficam visiveis no notebook, mas o arquivo de dados original (`PCOS_data_without_infertility.xlsx`) nao esta versionado no repositorio (ver `.gitignore`), entao esse notebook especifico nao roda do zero sem baixar o dataset separadamente em https://www.kaggle.com/datasets/prasoonkottarathil/polycystic-ovary-syndrome-pcos.

## Estrutura do repositorio

```
01_exploracao_datasets.ipynb   -> comparacao dos datasets candidatos e decisao final
02_eda_breast_cancer.ipynb     -> analise exploratoria do dataset escolhido
02_eda_pcos.ipynb              -> EDA do dataset descartado (contexto da decisao, nao usado na solucao final)
03_pipeline_modelagem.ipynb    -> pre-processamento, modelos, explicabilidade e discussao critica
requirements.txt               -> dependencias Python
*.png                          -> graficos gerados pelos notebooks (tambem embutidos nos outputs)
```

## Como executar

1. Criar e ativar um ambiente virtual (recomendado):
   ```
   python -m venv venv
   venv\Scripts\activate        # Windows
   ```
2. Instalar as dependencias:
   ```
   pip install -r requirements.txt
   ```
3. Abrir os notebooks em ordem (`01` -> `02_eda_breast_cancer` -> `03_pipeline_modelagem`):
   ```
   jupyter notebook
   ```
   Cada notebook ja contem os outputs (graficos, metricas) de uma execucao completa - nao e obrigatorio reexecutar para visualizar os resultados, mas todos rodam de ponta a ponta com `Restart & Run All` sem erros.

## Resumo do relatorio tecnico

O relatorio tecnico completo (discussoes de EDA, estrategias de pre-processamento, escolha e comparacao dos modelos, interpretacao dos resultados) esta escrito diretamente nas celulas markdown dos notebooks, logo apos cada etapa de codigo correspondente - isso mantem a analise sempre ao lado do resultado que a gerou. Resumo:

- **EDA** (`02_eda_breast_cancer.ipynb`): dataset sem valores nulos ou duplicados; leve desbalanceamento de classes (37.3% maligno / 62.7% benigno); features de tamanho (`radius`, `perimeter`, `area`) fortemente correlacionadas entre si (r > 0.97).
- **Pre-processamento** (`03_pipeline_modelagem.ipynb`): split treino/teste estratificado (80/20) e `Pipeline` do sklearn com `StandardScaler`, garantindo que o scaler seja ajustado apenas no treino.
- **Modelos**: Regressao Logistica e Random Forest, escolhidos por serem de natureza diferente (linear vs. baseado em arvores), o que torna a comparacao mais informativa.
- **Resultados**: Regressao Logistica obteve recall de 0.98 na classe maligna (1 falso negativo em 42 casos), superando a Random Forest (recall 0.93, 3 falsos negativos).
- **Explicabilidade**: `feature_importances_`, coeficientes da Regressao Logistica e SHAP (beeswarm global da Random Forest + waterfall do falso negativo de cada um dos dois modelos, via `TreeExplainer` e `LinearExplainer`) identificam quais features mais pesam nas decisoes e onde cada modelo erra. O unico falso negativo da Regressao Logistica esta contido no conjunto de falsos negativos da Random Forest, mas o SHAP aponta um mecanismo parcialmente diferente para o mesmo paciente (tamanho do tumor na RF, textura na Regressao Logistica).
- **Discussao critica**: cobre a comparacao entre modelos, a limitacao de um unico split de teste, o efeito da multicolinearidade na interpretabilidade e o risco clinico de depender de features de tamanho em casos de deteccao precoce. O modelo e proposto como ferramenta de apoio a decisao, nunca como substituto do diagnostico medico.

## Video de demonstracao

[link a adicionar apos gravacao]
