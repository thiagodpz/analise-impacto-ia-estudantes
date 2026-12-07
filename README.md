# Análise do Impacto da Inteligência Artificial no Desempenho Acadêmico

## Sobre o Projeto

Este projeto tem como objetivo investigar a relação entre a utilização de ferramentas de Inteligência Artificial e o desempenho acadêmico dos estudantes, utilizando Python para análise e exploração de dados.

A análise foi desenvolvida como parte do desafio acadêmico **"Investigue uma pergunta com Python"**.

## Autor

- Thiago da Paz

## Base de Dados

A base utilizada contém informações de 50.000 estudantes, distribuídas em 16 colunas, incluindo horas semanais de utilização de IA, finalidades de uso e desempenho acadêmico antes e depois do semestre.

O arquivo original está disponível na pasta `dados/`.

## Perguntas Investigadas

1. O desempenho acadêmico dos estudantes melhorou após o semestre?
2. Existe relação entre as horas semanais de utilização de IA e a evolução do desempenho acadêmico?
3. Quais são as principais finalidades de utilização da Inteligência Artificial pelos estudantes?
4. Existe diferença no desempenho acadêmico entre estudantes que utilizam IA por mais tempo e aqueles que utilizam por menos tempo?

## Principais Resultados

- **Evolução do desempenho:** o GPA médio passou de aproximadamente 3,15 para 3,35.
- **Correlação:** foi identificada uma correlação negativa muito fraca (-0,0465) entre horas de utilização de IA e evolução do GPA.
- **Finalidades de uso:** resolução de problemas, produção de textos e geração de ideias foram as categorias mais frequentes.
- **Teste de hipótese:** foi identificada uma diferença estatisticamente significativa entre os grupos de utilização de IA, embora a diferença entre as médias tenha sido muito pequena.

## Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Google Colab

## Organização do Repositório

```text
analise-impacto-ia-estudantes/
├── dados/
│   ├── README.md
│   └── ai_student_impact_dataset.csv
├── analise_exploratoria_ia.ipynb
└── README.md
```

## Como Executar

1. Clone ou baixe este repositório.
2. Abra o notebook `analise_exploratoria_ia.ipynb` no Google Colab ou Jupyter Notebook.
3. Certifique-se de que a base de dados está na pasta `dados/`.
4. Execute as células do notebook em ordem.

## Considerações Finais

Os resultados indicam que a Inteligência Artificial é utilizada pelos estudantes para diversas atividades acadêmicas. Entretanto, as análises não demonstram que um maior tempo de utilização esteja diretamente associado a uma melhora expressiva no desempenho acadêmico.

As conclusões devem ser interpretadas considerando as limitações dos dados e o fato de que correlação e diferenças estatísticas não estabelecem relações de causalidade.
