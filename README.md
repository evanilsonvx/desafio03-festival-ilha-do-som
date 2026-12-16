# Desafio 03 — O Mistério do Festival Ilha do Som

**Squad SuperTech** · Programa Trilhas Inova 3 · SECTI/FAPEMA — Edital nº 06/2026

O Festival Ilha do Som (14 e 15 de novembro de 2026, São Luís/MA) esgotou os ingressos, mas a
receita de alimentos e bebidas ficou muito abaixo do esperado. Cruzamos **as reclamações do
público** com **os dados de vendas** para descobrir onde, quando e por que o dinheiro foi
perdido — e, principalmente, **qual problema realmente custou dinheiro**.

---

## 1. Squad

| Integrante | Trilha | Responsabilidade |
|---|---|---|
| Leonardo Rayan Costa de Sousa | Ciência de Dados | Passo 1 — tratamento da base de vendas |
| Cesar Luis Conceição Sousa Junior | Ciência de Dados | Passo 2 — preparação dos relatos |
| Ana Clara Araujo da Cruz | Ciência de Dados | Passo 3 — cruzamento das informações |
| Sarah Cristinny Castro Monteiro | Ciência de Dados | Passo 5 — análise e conclusão |
| Evanilson Alves dos Santos Ximenes | Ciência de Dados | Passo 4 — mapas de calor · Passo 6 — documentação e entrega |

**Todos os cinco integrantes do grupo participaram da entrega.**

O desafio previa um integrante da trilha de **Automação** para coletar os relatos do site via
Make e enviar o e-mail ao diretor, só que o mesmo não cumpriu o desafio e saiu do time informando que não faria ( Lucas Frazão ). Nosso grupo na plataforma é formado apenas por integrantes
de Ciência de Dados, e não conseguimos a participação de alguém de Automação dentro do prazo.
A coleta dos 49 relatos foi então feita manualmente, a partir do site de feedback do festival,
para que a análise pudesse seguir — a base está em [`dados/relatos.csv`](dados/relatos.csv) e
confere com os números do LEIA-ME (49 relatos, 39 de problema).

## 2. Ferramenta usada

**Google Sheets** como ferramenta principal e **Python** (pandas, matplotlib, seaborn) para os
mapas de calor e a estimativa de perda.

- [`analise/planilha_squad.xlsx`](analise/planilha_squad.xlsx) — a planilha do squad, com as
  abas **Vendas**, **Relatos**, **Cruzamento** e **Resumo**
- [`analise/analise.ipynb`](analise/analise.ipynb) — notebook executado, com as saídas visíveis

## 3. Planilha do squad

`preencher: link da planilha no Google Sheets, com compartilhamento em "Qualquer pessoa com o link: Leitor"`

A mesma planilha está neste repositório em
[`analise/planilha_squad.xlsx`](analise/planilha_squad.xlsx).

---

## 4. Como fizemos

**Passo 1 — Tratamento das vendas.** A base veio com 134 linhas e três problemas: duplicatas,
nomes escritos de formas diferentes (`bar central`, `Bar Principal`, `Praca de Alimentacao`) e
o valor como texto (`R$ 1.100,11`). Removemos as cópias (134 → 128 linhas), padronizamos
setores e faixas horárias e convertemos o valor para número.

**Passo 2 — Preparação dos relatos.** A equipe de Automação coletou 49 relatos do site de
feedback do festival. As vendas estão agrupadas por faixa horária, mas os relatos têm hora
exata (`14/11/2026 às 19:40`), então criamos a mesma faixa nos dois lados para as bases
"conversarem". Separamos os 39 relatos de problema (Fila, Estoque, Pagamento).

**Passo 3 — Cruzamento.** Não dá para usar PROCV direto: as duas bases têm várias linhas para
o mesmo setor e horário. Resumimos cada base por `setor + faixa_horaria` e juntamos os resumos
pelas duas chaves, gerando 16 linhas (4 setores × 4 faixas). Os 39 relatos de problema foram
todos cruzados — nenhum se perdeu por nome escrito diferente.

**Passo 4 — Mapas de calor.** Dois mapas: valor vendido e relatos de problema, ambos por setor
e faixa horária, com cor forte = valor alto.

**Passo 5 — Análise.** Calculamos a variação de cada faixa em relação à anterior dentro do
mesmo setor e identificamos o ponto crítico. No bônus, estimamos quanto cada causa custou em
reais pelo método das meias-horas vizinhas, com checagem cruzada por um segundo método.

---

## 5. Os dois mapas de calor

![Mapa de vendas](imagens/mapa_vendas.png)

![Mapa de relatos](imagens/mapa_relatos.png)

---

## 6. As respostas às 3 perguntas

### Pergunta 1 — Em qual horário e setor aconteceram mais reclamações?

**Praça de Alimentação, das 20h às 22h — 10 relatos de problema.**

Nenhum outro quadro do mapa passa de 5. É o dobro do segundo colocado.

| Setor | 16-18h | 18-20h | 20-22h | 22-00h |
|---|:-:|:-:|:-:|:-:|
| Bar Central | 0 | 4 | 3 | 5 |
| Bar Lagoa | 0 | 2 | 4 | 1 |
| Bar Palco Principal | 0 | 1 | 5 | 3 |
| **Praça de Alimentação** | 0 | 0 | **10** | 1 |

### Pergunta 2 — Qual foi o principal problema em cada local?

| Local | Fila | Estoque | Pagamento | Total | Principal |
|---|:-:|:-:|:-:|:-:|---|
| Bar Central | **5** | 4 | 3 | 12 | Fila |
| Bar Lagoa | **3** | 1 | 3 | 7 | Fila |
| Bar Palco Principal | 3 | 2 | **4** | 9 | Pagamento |
| Praça de Alimentação | 3 | **5** | 3 | 11 | Estoque |

*No Bar Lagoa há empate entre Fila e Pagamento (3 cada); adotamos Fila por ordem alfabética.*

### Pergunta 3 — Em qual local e horário as reclamações coincidiram com a queda nas vendas?

**Praça de Alimentação, 20h-22h: 10 reclamações e vendas em -18,5%.**

O que torna esse quadro conclusivo não é a queda em si, e sim a comparação. Na **mesma faixa
de 20h-22h**, todos os outros setores **subiram**:

| Setor | Relatos | Vendas na faixa | Variação vs. faixa anterior |
|---|:-:|---:|:-:|
| Bar Central | 3 | R$ 17.282 | +84,7% |
| Bar Lagoa | 4 | R$ 14.776 | +91,8% |
| Bar Palco Principal | 5 | R$ 16.728 | +66,8% |
| **Praça de Alimentação** | **10** | R$ 27.539 | **−18,5%** |

A Praça foi a única que caiu, justamente no horário de pico. Isso não é sazonalidade — é
problema operacional.

---

## 7. Resumo (contrato de saída)

| Campo | Valor |
|---|---|
| `ponto_critico` | Praça de Alimentação, 20h - 22h |
| `principal_motivo` | Estoque |
| `qtd_relatos_ponto_critico` | 10 |
| `variacao_vendas` | -18.5% |
| `recomendacoes` | ver seção 8 |

> **Nota sobre o `principal_motivo`.** As 10 reclamações do ponto crítico se dividem em
> Estoque (4), Fila (3) e Pagamento (3). Pelo critério do tutorial — *a tag que mais aparece* —
> o `principal_motivo` é **Estoque**, e é esse o valor no contrato de saída. Mas a análise
> financeira abaixo mostra que o maior prejuízo isolado veio das **falhas de pagamento**.
> Registramos os dois, porque o desafio pedia exatamente para separar "o mais reclamado" de
> "o que custou dinheiro".

---

## 8. As 3 recomendações para a diretoria

**1. Garantir redundância no sistema de pagamento no pico de 20h às 22h, na Praça de
Alimentação e no Bar Palco Principal.** Links de internet independentes e modo offline nas
maquininhas. Falhas de pagamento respondem por **70% de toda a perda estimada (R$ 12.592)**.
Só as quedas das 21h dos dois dias na Praça custaram cerca de **R$ 6.700 em duas meias-horas**,
com 26 e 25 transações recusadas — contra uma mediana de **1 recusa** no resto do festival.

**2. Repor o estoque da Praça de Alimentação antes das 20h.**
Os itens mais procurados (arroz de cuxá, camarão, peixe frito, caranguejo) acabaram antes das
21h nos dois dias. O campo `estoque_zerado` ficou em "Sim" nas **8 meias-horas** da faixa
20h-22h, nos dois dias.

**3. Não reduzir caixas no horário de pico.**
A Praça caiu de 6 para 4 caixas às 20h30 do dia 14, e o Bar Central operou com apenas 2 caixas
na faixa 20h-22h do dia 14 — com 3 relatos de fila nesse recorte.

---

## Bônus — Qual problema realmente custou dinheiro

Por **contagem de relatos**, Fila lidera (14 relatos). Mas ao medir quanto cada meia-hora
vendeu abaixo do esperado, o ranking se inverte por completo:

![Perda por causa](imagens/perda_por_causa.png)

| Causa raiz | Meias-horas afetadas | Perda estimada | % da perda |
|---|:-:|---:|:-:|
| **Pagamento (sistema fora do ar)** | 8 | **R$ 12.592** | **70,1%** |
| Estoque (produto esgotado) | 2 | R$ 3.025 | 16,8% |
| Fila (poucos caixas) | 4 | R$ 2.341 | 13,0% |

**Perda total estimada: R$ 17.958**, sobre um potencial de R$ 243.952 — ou seja, **7,4%**.

| Perda por setor | | Perda por faixa horária | |
|---|---:|---|---:|
| Praça de Alimentação | R$ 8.763 | **20h - 22h** | **R$ 14.163** |
| Bar Central | R$ 3.630 | 22h - 00h | R$ 2.721 |
| Bar Palco Principal | R$ 3.538 | 18h - 20h | R$ 1.074 |
| Bar Lagoa | R$ 2.027 | 16h - 18h | R$ 0 |

**79% de toda a perda está concentrada numa única faixa: 20h às 22h.**

### O episódio mais caro

Às **21h dos dois dias**, na Praça de Alimentação, aconteceu a mesma coisa:

| Dia | Vendas às 21h | Meias-horas vizinhas | Queda | Transações recusadas |
|---|---:|---:|:-:|:-:|
| 14/11 | R$ 788,56 | R$ 3.754,35 | −79,0% | **26** |
| 15/11 | R$ 1.275,86 | R$ 5.057,29 | −74,8% | **25** |

E no Bar Palco Principal, 15/11 às 20h30: R$ 895,01 contra R$ 2.456,82 das vizinhas (−63,6%),
com **32 recusas** — a maior marca de uma única meia-hora no festival.

A mediana de recusas em todas as meias-horas do evento é **1**. E o relato de
**Diego M., às 21:15 do dia 14**, descreve em palavras o que os números mostram: o sistema de
fichas ficou fora do ar por cerca de 30 minutos no pico.

**Apenas 10 meias-horas concentram 189 das 339 transações recusadas do festival inteiro.**
Não foi um problema difuso: foram quedas pontuais de sistema em momentos de pico.

### Diagnóstico de contexto

| Indicador | Valor |
|---|---:|
| Vendas concluídas | 8.772 |
| Receita realizada | R$ 225.993,47 |
| Transações recusadas | 339 |
| Ocorrências de estoque zerado | 30 |
| Relatos do público | 49 |

A faixa 20h-22h concentrou simultaneamente a maior receita (R$ 76.324,11), **176 das 339
recusas** (mais da metade), 12 ocorrências de estoque zerado e **22 dos 49 relatos** (44,9%).
A Praça de Alimentação foi o motor financeiro do evento (R$ 97.455,65 e maior ticket médio,
R$ 41,92) e também onde mais dinheiro se perdeu.

*Nota: 6 linhas da base têm `qtd_vendas` em branco com valor faturado, então as 8.772 vendas e
os tickets médios estão levemente subestimados. Não afeta nenhuma conclusão.*

### Como a perda foi estimada

Usamos o **método das meias-horas vizinhas**: para cada meia-hora, a referência é a **média
das duas meias-horas vizinhas do mesmo setor, no mesmo dia**. Meias-horas que venderam 25% ou
mais abaixo dessa referência foram marcadas como queda, e a diferença somada como perda.

A referência vizinha acompanha a curva natural do evento — às 21h espera-se vender mais que às
18h — e isola a falha pontual sem confundi-la com a subida normal da noite.

Cada queda foi atribuída a uma causa pelos próprios dados de vendas:

- `transacoes_recusadas >= 10` → falha de pagamento
- `estoque_zerado = Sim` → falta de produto
- `caixas_abertos <= 2` → gargalo de atendimento

**Checagem cruzada.** Para não depender de uma única régua, refizemos a conta usando a mediana
das 8 meias-horas de cada setor e faixa como referência. Dois métodos independentes chegam a
valores próximos:

| Método | Perda estimada | % do potencial |
|---|---:|:-:|
| Meias-horas vizinhas (principal) | R$ 17.958 | 7,4% |
| Mediana do setor na faixa (checagem) | R$ 21.298 | 8,6% |

**Sobre a perda de 25%.** O enunciado do desafio parte de uma perda de cerca de 25% da receita
de alimentos e bebidas, e a aba Cruzamento da planilha do squad registra esse percentual como
premissa, com o potencial calculado a partir dele (R$ 225.993,47 ÷ 0,75 = R$ 301.324,63).

Optamos por **não apresentar esse número como resultado da nossa análise**, porque ele é
circular: o potencial sai da premissa dos 25%, e a perda é, por construção, exatamente 25%
dele — nenhum dado teria sido medido. O que medimos a partir das quedas observadas, meia-hora
a meia-hora, foi **7,4%** (R$ 17.958), confirmado por um segundo método em 8,6% (R$ 21.298).

A diferença entre os 25% do enunciado e os 7,4% que medimos tem uma leitura possível: a nossa
estimativa só captura a receita perdida **nas meias-horas em que houve queda visível**. Ela não
captura demanda reprimida — gente que nem chegou a entrar na fila, ou que desistiu de voltar
depois de uma experiência ruim. Vários relatos descrevem exatamente isso ("saí da fila sem
comprar", "fui embora sem comprar", "desisti e fui embora com fome"). Nossos 7,4% são, portanto,
o **piso** da perda, não o teto.

---

## Conferência

Todos os números de validação do LEIA-ME foram reproduzidos:

| Conferência | Esperado | Obtido |
|---|---|:-:|
| Linhas antes da limpeza | 134 | 134 |
| Linhas depois de remover cópias | 128 | 128 |
| Setores após padronizar | 4 | 4 |
| Faixas após padronizar | 4 | 4 |
| Soma do valor vendido | R$ 225.993,47 | R$ 225.993,47 |
| Soma das transações recusadas | 339 | 339 |
| Bar Central, 16h-18h | R$ 5.665,44 | R$ 5.665,44 |
| Linhas do Cruzamento | 16 | 16 |
| Relatos no site | 49 | 49 |
| Relatos de problema | 39 | 39 |

---

## Estrutura do repositório

```
desafio03-festival-ilha-do-som/
├── README.md
├── dados/
│   ├── vendas_original.csv    base de vendas como veio da produtora (134 linhas)
│   ├── relatos.csv            aba Relatos exportada depois que a automação rodou (49)
│   ├── vendas_tratada.csv     base de vendas depois da limpeza (128 linhas)
│   └── cruzamento.csv         as 16 linhas do cruzamento
├── analise/
│   ├── planilha_squad.xlsx    planilha do squad (Vendas, Relatos, Cruzamento, Resumo)
│   ├── analise.ipynb          notebook executado, com as saídas
│   └── requirements.txt       pandas, matplotlib e seaborn
└── imagens/
    ├── mapa_vendas.png
    ├── mapa_relatos.png
    └── perda_por_causa.png    gráfico do bônus
```

### Como reproduzir

```bash
pip install -r analise/requirements.txt
jupyter notebook analise/analise.ipynb
```

O notebook lê de `../dados/` e grava as imagens em `../imagens/`, então basta executá-lo de
dentro da pasta `analise/`.

---

## Fontes dos dados

- **Vendas por horário:** planilha enviada pela produtora do festival
- **Relatos do público:** site de feedback do festival (49 mensagens, 14 e 15/11/2026),
  coletados pela equipe de Automação

*Festival Ilha do Som é um evento fictício, criado para fins educacionais.*
