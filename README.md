# Análise Exploratória de Dados — Atendimento ao Cliente

## 1. A base escolhida

Para a realização deste desafio, utilizamos uma base de dados fictícia de atendimento ao cliente, composta originalmente por 360 registros e seis variáveis: protocolo, canal de atendimento, categoria do problema, prioridade, tempo de resolução e nível de satisfação do cliente.

A escolha dessa base ocorreu pela diversidade de informações e pela possibilidade de investigar diferentes aspectos de uma operação de atendimento. Os dados permitem analisar o volume de solicitações por canal, identificar categorias que demandam mais tempo para resolução e verificar a relação entre a prioridade de um atendimento e seu tempo de conclusão.

Além disso, a base apresenta inconsistências intencionais, o que proporcionou uma oportunidade prática de trabalhar com tratamento, padronização e validação de dados antes de iniciar as análises.

## 2. As perguntas

A investigação foi estruturada em torno de três perguntas, considerando aspectos importantes para a gestão de uma operação de atendimento ao cliente.

**Primeira pergunta: Qual canal concentra o maior volume de atendimentos?**

Essa informação é relevante para compreender quais meios de comunicação são mais utilizados pelos clientes. Com esse conhecimento, uma empresa pode direcionar melhor seus recursos, dimensionar equipes e avaliar a necessidade de investimentos em determinados canais.

**Segunda pergunta: Qual categoria de problema apresenta o maior tempo médio de resolução?**

Identificar os tipos de problemas que demandam mais tempo permite localizar possíveis gargalos operacionais. Essa informação pode auxiliar na revisão de processos, no treinamento das equipes e na busca por soluções que reduzam o tempo necessário para solucionar as solicitações.

**Terceira pergunta: Atendimentos classificados como alta prioridade são resolvidos mais rapidamente do que aqueles classificados como baixa prioridade?**

Essa pergunta busca verificar se a classificação de prioridade está associada ao tempo de resolução. A resposta pode auxiliar a gestão a avaliar se o sistema de priorização está relacionado a diferenças no atendimento e se os recursos estão sendo direcionados de maneira adequada.

## 3. Preparação dos dados

Antes de iniciar as análises, realizamos uma inspeção da base utilizando a biblioteca Pandas, identificando problemas de preenchimento, inconsistências de escrita, valores inválidos e registros duplicados.

Inicialmente, foram identificadas seis linhas completamente duplicadas, que foram removidas, reduzindo a base de 360 para 354 registros.

Também foram encontradas variações na escrita dos canais de atendimento, como "CHAT", "email" e "whats", que foram padronizadas para "Chat", "E-mail" e "WhatsApp". Na coluna de categorias, corrigimos erros como "Pagameto" e padronizamos "Sistemas" para "Sistema". As classificações de prioridade também passaram por padronização, mantendo "Urgente" como uma categoria independente de "Alta", pois não havia informação suficiente para afirmar que ambas representavam a mesma classificação.

Outro problema identificado foi a presença de valores numéricos armazenados como texto. Para solucionar isso, utilizamos a conversão de tipos com Pandas. Expressões como "12h" e "vinte" foram convertidas para 12 e 20 horas, respectivamente. Na satisfação, a expressão "cinco" foi convertida para o valor numérico 5.

Valores booleanos encontrados nas colunas numéricas e notas fora da escala permitida de 1 a 5 foram considerados inválidos e transformados em valores ausentes.

Os campos vazios foram preservados, sem preenchimento artificial, evitando introduzir informações que não estavam presentes na base original.

Após essas operações, obtivemos uma base padronizada, com 354 registros, pronta para as análises.

## 4. Análise

Para responder às perguntas propostas, utilizamos operações de contagem, agrupamento, cálculo de médias e medianas, além de representações gráficas.

**Primeira análise — Atendimentos por canal**

Utilizamos o método `value_counts()` do Pandas para contabilizar os registros de cada canal.

Código utilizado:

```python
q1 = dados["canal_atendimento"].value_counts()

display(q1)
```

O resultado foi:

- E-mail: 98 atendimentos.
- Chat: 96 atendimentos.
- WhatsApp: 84 atendimentos.
- Telefone: 74 atendimentos.

Com isso, identificamos que o E-mail é o canal com maior volume de solicitações, embora o Chat apresente uma quantidade bastante próxima.

**Segunda análise — Tempo de resolução por categoria**

Para essa investigação, utilizamos o método `groupby()` para agrupar os atendimentos conforme a categoria do problema e calcular a quantidade de registros, a média e a mediana do tempo de resolução.

Código utilizado:

```python
q2 = (
    dados.dropna(subset=[
        "categoria_problema",
        "tempo_resolucao_horas"
    ])
    .groupby("categoria_problema")[
        "tempo_resolucao_horas"
    ]
    .agg(["count", "mean", "median"])
)

display(q2.round(2))
```

Os resultados demonstraram que a categoria Acesso apresenta o maior tempo médio de resolução, com aproximadamente 17,55 horas. Em contrapartida, a categoria Sistema apresentou a menor média, com aproximadamente 15,78 horas.

**Terceira análise — Tempo de resolução por prioridade**

Para investigar a relação entre prioridade e tempo de resolução, separamos os registros em dois grupos: Alta e Baixa prioridade.

Foram considerados apenas os registros que possuíam classificação e tempo de resolução válidos.

As medianas encontradas foram:

- Alta prioridade: 9,50 horas.
- Baixa prioridade: 17,85 horas.

Os resultados indicam que os atendimentos de alta prioridade apresentam tempos de resolução menores na base analisada.

## 5. Estatística e visualizações

As estatísticas descritivas e os gráficos foram utilizados para facilitar a identificação de padrões e tornar os resultados mais compreensíveis.

Na primeira análise, o gráfico de barras demonstrou que E-mail e Chat concentram os maiores volumes de atendimento, enquanto Telefone apresenta a menor quantidade de registros.

Na segunda análise, a comparação das médias e medianas revelou que a categoria Acesso demanda mais tempo para resolução. Entretanto, as diferenças entre as categorias são relativamente pequenas, indicando que não devemos considerar essa diferença, isoladamente, como prova de um problema operacional.

Na terceira análise, utilizamos um gráfico de caixas (*boxplot*) para visualizar a distribuição dos tempos de resolução entre os grupos de alta e baixa prioridade. A representação permite observar diferenças entre as distribuições, incluindo a posição central dos dados e sua dispersão.

De maneira geral, as visualizações facilitaram a interpretação dos resultados, permitindo identificar tendências que seriam menos evidentes em uma tabela extensa.

## 6. Teste de hipótese

Para responder à terceira pergunta, utilizamos o teste estatístico de Mann-Whitney U, adequado à comparação de dois grupos independentes sem exigir que os dados sigam uma distribuição normal.

Foram estabelecidas as seguintes hipóteses:

**Hipótese nula (H₀):** os tempos de resolução dos atendimentos de alta e baixa prioridade apresentam distribuições iguais.

**Hipótese alternativa (H₁):** existe diferença entre as distribuições dos tempos de resolução dos dois grupos.

Adotamos um nível de significância de 5% (α = 0,05).

O teste foi executado utilizando a biblioteca SciPy:

```python
from scipy.stats import mannwhitneyu

u, p = mannwhitneyu(
    alta,
    baixa,
    alternative="two-sided"
)

print("Estatística U:", u)
print("Valor-p:", p)
```

O resultado obtido foi:

- Estatística U: 1920.
- Valor-p: aproximadamente 0,000000000001046.

Como o valor-p é muito inferior ao nível de significância de 0,05, rejeitamos a hipótese nula.

Isso significa que encontramos evidências estatísticas de diferença entre as distribuições dos tempos de resolução dos dois grupos.

As medianas reforçam a interpretação: os atendimentos de alta prioridade apresentam 9,50 horas, enquanto os de baixa prioridade apresentam 17,85 horas.

Portanto, os resultados indicam que os atendimentos de alta prioridade tendem a ser resolvidos mais rapidamente. Entretanto, o teste não demonstra que a classificação de prioridade seja, por si só, a causa dessa diferença.

## 7. Conclusões

A análise permitiu identificar padrões importantes na operação fictícia de atendimento ao cliente.

Primeiramente, observamos que E-mail e Chat são os canais com maior volume de solicitações, demonstrando sua relevância dentro da estrutura de atendimento.

Também identificamos que a categoria Acesso apresenta o maior tempo médio de resolução, sendo um possível ponto de atenção para uma gestão interessada em melhorar a eficiência operacional.

Por fim, o teste de hipótese demonstrou uma diferença estatisticamente significativa entre os tempos de resolução dos atendimentos de alta e baixa prioridade. Os resultados indicam que os atendimentos classificados como alta prioridade tendem a ser resolvidos em menos tempo.

Dessa forma, conseguimos utilizar os dados para responder às perguntas propostas, identificar padrões e produzir informações que poderiam auxiliar na tomada de decisões de uma operação de atendimento.

É importante destacar que os resultados estão limitados à base fictícia utilizada e não devem ser generalizados para operações reais.

## 8. Reflexão

A utilização do Python tornou o processo de análise mais organizado, reproduzível e flexível. Diferentemente de uma planilha convencional, foi possível executar operações de limpeza e padronização em diversos registros por meio de comandos, reduzindo a necessidade de alterações manuais.

Bibliotecas como Pandas facilitaram a manipulação dos dados, a realização de agrupamentos e os cálculos estatísticos. Além disso, a utilização da biblioteca SciPy permitiu executar um teste de hipótese de maneira prática, algo que exigiria procedimentos adicionais em uma planilha convencional.

Outro ponto positivo foi a possibilidade de documentar as etapas do processo em um único notebook, permitindo executar novamente as operações e conferir os resultados sempre que necessário.

O projeto foi desenvolvido por uma dupla, com participação conjunta e integral de ambos os integrantes em todas as etapas. Desde a análise inicial da base de dados até o tratamento, a exploração, a aplicação dos métodos estatísticos e a elaboração das conclusões, as atividades foram conduzidas de forma colaborativa.

Durante o desenvolvimento, compartilhamos ideias, discutimos possibilidades e tomamos decisões em conjunto, buscando construir cada etapa de maneira organizada e coerente. Dessa forma, não houve uma divisão rígida de tarefas por integrante, mas sim uma atuação conjunta em todo o processo, permitindo que ambos participassem ativamente da construção e compreensão do resultado final.
