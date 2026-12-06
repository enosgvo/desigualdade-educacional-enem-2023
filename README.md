# Desigualdade educacional no Brasil: uma análise exploratória dos microdados do ENEM 2023

## Sobre o projeto

Este projeto apresenta uma análise exploratória dos microdados do Exame Nacional do Ensino Médio (ENEM) de 2023, disponibilizados pelo Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira (INEP).

A pesquisa busca investigar diferenças de desempenho entre participantes oriundos de escolas públicas e privadas, além de observar como as notas obtidas nas quatro áreas do conhecimento variam de acordo com as categorias de renda familiar.

A proposta parte da compreensão de que o desempenho educacional não pode ser analisado isoladamente das condições sociais e econômicas dos estudantes. Nesse sentido, os resultados do ENEM oferecem possibilidades para refletir sobre as desigualdades de oportunidades educacionais no Brasil.

## Objetivos

### Objetivo geral

Investigar diferenças de desempenho entre participantes do ENEM 2023, considerando a rede de ensino e as categorias de renda familiar.

### Objetivos específicos

- Comparar as médias de desempenho dos participantes de escolas públicas e privadas nas quatro áreas do conhecimento.
- Identificar quais áreas apresentam maiores médias e dispersões de notas.
- Investigar como as médias de desempenho variam conforme as categorias de renda familiar.
- Aplicar testes estatísticos para avaliar as diferenças entre os grupos analisados.
- Verificar a robustez dos resultados por meio de uma análise de sensibilidade.

## Perguntas de investigação

1. Existem diferenças estatisticamente significativas entre o desempenho dos participantes de escolas públicas e privadas?
2. Quais áreas do conhecimento apresentam maiores médias e variações de desempenho?
3. Como o desempenho dos participantes varia de acordo com a renda familiar?

## Base de dados

A fonte utilizada foi a base de microdados do ENEM 2023, disponibilizada pelo INEP.

Foram selecionadas 1.000 observações de participantes que atendiam aos seguintes critérios:

- Classificação de escola pública ou privada;
- Comparecimento às quatro provas objetivas;
- Presença de notas válidas nas quatro áreas do conhecimento.

A amostra foi construída por seleção aleatória entre os registros elegíveis.

### Variáveis utilizadas

| Variável | Descrição |
|---|---|
| `TP_ESCOLA` | Tipo de escola: pública (2) ou privada (3) |
| `NU_NOTA_CN` | Nota em Ciências da Natureza |
| `NU_NOTA_CH` | Nota em Ciências Humanas |
| `NU_NOTA_LC` | Nota em Linguagens |
| `NU_NOTA_MT` | Nota em Matemática |
| `Q006` | Categoria de renda familiar |

## Metodologia

A análise foi desenvolvida em Python, utilizando as bibliotecas Pandas, Matplotlib e SciPy.

Foram empregados os seguintes procedimentos:

- Estatísticas descritivas, incluindo média, mediana, desvio-padrão, valores mínimos e máximos;
- Visualizações gráficas para comparar o desempenho nas áreas do conhecimento;
- Comparação das médias entre participantes de escolas públicas e privadas;
- Teste t de Welch, considerando nível de significância de 5%;
- Análise das médias de desempenho conforme as categorias de renda familiar;
- Análise de sensibilidade para verificar a influência de dois registros com nota zero em Ciências da Natureza e Matemática.

## Principais resultados

### Desempenho por área do conhecimento

As médias gerais observadas na amostra foram:

| Área do conhecimento | Média |
|---|---:|
| Ciências da Natureza | 495,16 |
| Ciências Humanas | 522,25 |
| Linguagens | 516,36 |
| Matemática | 541,87 |

Matemática apresentou a maior média geral, enquanto Ciências da Natureza apresentou a menor.

Também foi observada maior dispersão das notas em Matemática, com desvio-padrão de aproximadamente 127,05 pontos.

### Comparação entre escolas públicas e privadas

Os participantes de escolas privadas apresentaram médias superiores em todas as áreas analisadas.

| Área | Média pública | Média privada | Diferença |
|---|---:|---:|---:|
| Ciências da Natureza | 480,46 | 547,90 | 67,44 |
| Ciências Humanas | 507,53 | 575,05 | 67,52 |
| Linguagens | 504,03 | 560,62 | 56,59 |
| Matemática | 516,22 | 633,91 | 117,69 |

Os testes t de Welch indicaram diferenças estatisticamente significativas em todas as áreas, com valores-p inferiores a 0,001.

A maior diferença foi identificada em Matemática, com aproximadamente 117,69 pontos, enquanto a menor ocorreu em Linguagens, com 56,59 pontos.

### Renda familiar e desempenho

A análise da variável Q006 indicou uma tendência geral de aumento das médias conforme avançam as categorias de renda familiar.

Apesar de oscilações entre algumas categorias, os participantes pertencentes às faixas de maior renda apresentaram, em geral, médias superiores às observadas nas faixas de menor renda.

Esse resultado permite discutir a relação entre condições socioeconômicas e desempenho educacional, embora não seja possível estabelecer uma relação de causalidade a partir dos procedimentos empregados.

### Análise de sensibilidade

Foram identificados dois registros com nota zero em Ciências da Natureza e Matemática. Para verificar sua influência sobre os resultados, os testes estatísticos foram repetidos após a retirada dessas observações.

As diferenças entre as médias das escolas públicas e privadas permaneceram próximas às encontradas na análise original:

| Área | Diferença original | Diferença sem os zeros |
|---|---:|---:|
| Ciências da Natureza | 67,44 | 66,21 |
| Ciências Humanas | 67,52 | 67,33 |
| Linguagens | 56,59 | 56,48 |
| Matemática | 117,69 | 116,37 |

Os valores-p permaneceram inferiores a 0,001 em todas as áreas. Portanto, a retirada dos dois registros não alterou substancialmente as conclusões da pesquisa.

## Considerações finais

Os resultados evidenciam diferenças de desempenho entre participantes de escolas públicas e privadas nas quatro áreas do conhecimento, assim como uma tendência geral de associação entre maiores categorias de renda familiar e médias mais elevadas.

Essas observações reforçam a importância de considerar as desigualdades sociais e econômicas na discussão sobre educação no Brasil. O desempenho em avaliações educacionais não deve ser interpretado exclusivamente como resultado individual, mas também em relação às diferentes condições de formação e oportunidades disponíveis aos estudantes.

É necessário destacar, entretanto, que a pesquisa apresenta limitações. A análise foi realizada com uma amostra de 1.000 participantes, selecionada entre aqueles que compareceram às quatro provas e possuíam notas válidas. Assim, os resultados não devem ser generalizados automaticamente para todos os inscritos no ENEM 2023. Além disso, as associações observadas não permitem estabelecer relações causais.

## Tecnologias utilizadas

- Python
- Pandas
- Matplotlib
- SciPy
- Google Colab
- Jupyter Notebook

## Como reproduzir a análise

1. Faça o download do notebook `analise_enem_2023.ipynb`.
2. Faça o download da amostra `amostra_enem_2023.csv`.
3. Abra o notebook no Google Colab.
4. Disponibilize o arquivo CSV no ambiente do Colab.
5. Execute as células na ordem apresentada.

O notebook contém os procedimentos de preparação dos dados, análise exploratória, visualizações gráficas e testes estatísticos.

## Fonte dos dados

BRASIL. Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira (INEP). **Microdados do Exame Nacional do Ensino Médio (ENEM) 2023**. Brasília, DF: INEP, 2024.

Disponível em: https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enem.

## Autor

Enos Gustavo da Cruz

Projeto acadêmico de análise exploratória de dados.