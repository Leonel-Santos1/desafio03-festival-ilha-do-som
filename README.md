# Desafio 03 · O Mistério do Festival Ilha do Som

Os ingressos do Festival Ilha do Som, em São Luís, esgotaram, mas os bares e a praça de alimentação tiveram cerca de 25% de prejuízo. Para descobrir a causa raiz, cruzamos os **relatos do público** (coletados pela Automação) com as **vendas por horário** da produtora (14 e 15/11/2026).

## Squad

| Integrante | Trilha |
|---|---|
| Francisco Leonel Ferreira dos Santos | Ciência de Dados |
| Alêsca Kamilly dos Reis Roque | Ciência de Dados |
| Cristiane França Duarte Vale | Ciência de Dados |
| Evelly Victory Vieira Pinto | Ciência de Dados |
| Mary Lúcia Sampaio Pestana | Ciência de Dados |
| Juliana Assis Barboza | Automação e AI |

## Ferramenta

Python (Pandas, Matplotlib e Seaborn) no **Google Colab**. O notebook lê as abas Vendas e Relatos direto da planilha do squad (via `gspread`) e grava o resultado final na aba Resumo, de onde a Automação monta o e-mail.

- **Planilha do squad (Leitor):** https://docs.google.com/spreadsheets/d/1uQilCvuCfVN6UcF14EhRZd0LFyN0b7FudvfeJZqoVtU/edit?usp=sharing
- **Notebook:** [`analise/analise.ipynb`](analise/analise.ipynb), já executado com todas as saídas.

## Estrutura do repositório

```
desafio03-festival-ilha-do-som/
├── README.md
├── dados/
│   ├── vendas_original.csv   # base da produtora, como veio
│   ├── relatos.csv           # relatos coletados pela Automação
│   └── vendas_tratada.csv    # base de vendas depois da limpeza
├── analise/
│   ├── analise.ipynb
│   └── requirements.txt
└── imagens/
    ├── mapa_vendas.png
    ├── mapa_relatos.png
    └── bonus_*.png
```

## Etapas da análise

**1. Tratamento das vendas.** Removemos 6 linhas repetidas (134 para 128), padronizamos os nomes dos setores (`bar central`, `Bar Principal`, `Praca de Alimentacao`) e das faixas horárias (`16:00-18:00` para `16h - 18h` etc.), convertemos `"R$ 1.100,11"` em número e padronizamos `estoque_zerado` em Sim/Não. Todos os números de conferência bateram: 4 setores, 4 faixas, R$ 225.993,47 vendidos e 339 transações recusadas.

**2. Preparação dos relatos.** Convertemos `data_hora` em data e hora, criamos a coluna `faixa_horaria` com as mesmas quatro faixas das vendas e separamos os relatos de problema (Fila, Estoque e Pagamento) nos 4 pontos de venda: 39 de 49 relatos.

**3. Cruzamento.** Resumimos as duas bases por setor e faixa horária e juntamos os resumos numa tabela de 16 linhas, mantendo com 0 os horários sem reclamação. Os valores do cruzamento também foram gravados na aba Cruzamento da planilha.

**4. Mapas de calor.** Dois mapas com local nas linhas e faixa horária nas colunas: um do valor vendido e outro dos relatos de problema.

**5. Variação das vendas.** Para cada local, comparamos cada faixa com a faixa anterior.

| Local | 18h - 20h | 20h - 22h | 22h - 00h |
|---|---|---|---|
| Bar Central | +65,12% | +84,74% | -33,90% |
| Bar Lagoa | +101,43% | +91,83% | -13,74% |
| Bar Palco Principal | +78,11% | +66,83% | -20,02% |
| Praça de Alimentação | +135,58% | **-18,53%** | -20,97% |

**6. Ponto crítico.** Partimos do quadro com mais relatos de problema e descemos a lista até o primeiro em que as vendas caíram. O primeiro já atende à regra: **Praça de Alimentação, 20h - 22h**, com 10 relatos e queda de 18,53%. A base de vendas confirma a história dos relatos nos dois dias:

- o estoque ficou zerado em todas as meias horas entre 20h e 22h;
- às 21h houve 26 (14/11) e 25 (15/11) transações recusadas, e as vendas daquela meia hora caíram para R$ 788,56 e R$ 1.275,86;
- os caixas abertos caíram de 6 para 4 em parte do pico.

## Mapas de calor

![Vendas por setor e faixa horária](imagens/mapa_vendas.png)

![Relatos de problema por setor e faixa horária](imagens/mapa_relatos.png)

## Respostas às perguntas do desafio

**1. Em qual horário e setor houve mais reclamação?**
Na Praça de Alimentação, entre 20h e 22h: 10 dos 39 relatos de problema.

**2. Qual foi o principal motivo das reclamações em cada local?**

| Local | Fila | Estoque | Pagamento | Principal motivo |
|---|---|---|---|---|
| Bar Central | 5 | 4 | 3 | Fila |
| Bar Lagoa | 3 | 1 | 3 | Fila e Pagamento (empate) |
| Bar Palco Principal | 3 | 2 | 4 | Pagamento |
| Praça de Alimentação | 3 | 5 | 3 | Estoque |

**3. Onde e quando as reclamações coincidem com a queda nas vendas?**
Na Praça de Alimentação, entre 20h e 22h: 10 relatos de problema e queda de 18,53% nas vendas em relação à faixa anterior (de R$ 33.803,26 para R$ 27.538,66, uma perda de R$ 6.264,60).

## Resumo (aba Resumo da planilha)

| Campo | Valor |
|---|---|
| `ponto_critico` | Praça de Alimentação, 20h - 22h |
| `principal_motivo` | Estoque |
| `qtd_relatos_ponto_critico` | 10 |
| `variacao_vendas` | -18,53% |
| `recomendacoes` | as 3 recomendações abaixo |

## Recomendações

1. Reforçar o abastecimento da Praça de Alimentação antes das 20h, com reposição programada dos pratos mais pedidos: o estoque ficou zerado em todas as meias horas entre 20h e 22h nos dois dias.
2. Revisar o sistema de pagamento da Praça de Alimentação entre 20h e 22h, com contingência (internet dedicada às maquininhas e um caixa reserva): às 21h houve 26 e 25 transações recusadas, e as vendas daquela meia hora caíram para R$ 788,56 e R$ 1.275,86.
3. Ampliar o atendimento da Praça de Alimentação no pico, mantendo os 6 caixas abertos das 20h às 22h: os caixas caíram para 4 justamente nesse horário, quando os relatos citam filas de até 1 hora.

## Bônus

**Média de estrelas por local e horário.** As menores notas ficam entre 20h e 00h. Na Praça de Alimentação, a média cai de 5,00 (16h - 18h) para 1,60 no ponto crítico.

![Média de estrelas](imagens/bonus_media_estrelas.png)

**Concentração de reclamações por autor.** Não há concentração: os 49 relatos vêm de 49 autores diferentes, e os 39 relatos de problema, de 39 autores. Os problemas foram percebidos por muita gente, não por poucos participantes insatisfeitos.

![Relatos por autor](imagens/bonus_autores.png)

**Gráfico da noite.** Somando os dois dias, enquanto os bares continuam crescendo até as 21h, a Praça de Alimentação cai do pico de R$ 12.287,50 às 19h30 para R$ 2.064,42 às 21h (queda de 83,2%), justamente no pico de transações recusadas e estoque zerado.

![Vendas por horário](imagens/bonus_vendas_noite.png)

**Correlação entre reclamações e variação das vendas.** Considerando as 12 faixas com faixa anterior, a correlação de Pearson é r = -0,35. Sem a última faixa (22h - 00h), em que todos os setores caem pelo fim do festival, ela chega a r = -0,93 (n = 8).

![Correlação](imagens/bonus_correlacao_vendas_relatos.png)

## Como executar

1. Abra `analise/analise.ipynb` no Google Colab.
2. Use *Ambiente de execução > Executar tudo* e autorize o acesso à conta Google quando for pedido (a planilha precisa estar acessível para essa conta).
3. Para rodar fora do Colab, instale as dependências com `pip install -r analise/requirements.txt`, mude `FONTE = 'csv'` na primeira célula e coloque os CSVs em `dados/`, na mesma pasta do notebook.
