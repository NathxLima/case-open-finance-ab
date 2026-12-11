# Open Finance: conversão e experimentação A/B

**Case independente de Business Analytics.** Todos os dados são sintéticos. O projeto não representa resultados, clientes ou processos internos de qualquer instituição financeira.

## A decisão

Um texto que explica a troca de aplicativo antes do redirecionamento pode aumentar a autorização de consentimentos sem piorar as métricas de proteção? O case mostra como sair de um funil diagnóstico e chegar a uma decisão de produto com um teste controlado.

![Funil histórico e comparação de autorização no teste sintético](graficos/resumo.svg)

## Como o case foi estruturado

- **Base:** 32.000 clientes fictícios, 34.925 jornadas e 162.719 eventos. O gerador usa Faker e semente 42. Clientes, jornadas, eventos, consentimentos e alocações são entidades distintas.
- **Diagnóstico:** no histórico, o funil usa clientes únicos, mesmo quando há retentativas. Se o retorno ao aplicativo não foi registrado, isso não basta para classificar abandono: a confirmação no servidor é a fonte do desfecho.
- **Teste:** A mantém o fluxo padrão e B explica o redirecionamento. O sorteio é por cliente, com 8.000 por grupo e alocação persistente entre canais. O desfecho é **ao menos uma autorização em 24 horas**, dividida por **todos os clientes sorteados**.
- **Análise:** o notebook reconstrói o denominador, confere chaves e janelas, e implementa teste bilateral de duas proporções, intervalo de confiança de 95% pelo método Newcombe, diferença em pontos percentuais e ganho relativo. As três métricas de proteção são mostradas à parte.

## Leitura dos resultados sintéticos

| Métrica | A | B |
|---|---:|---:|
| Autorização em 24 h | 4.462 / 8.000 (55,78%) | 4.606 / 8.000 (57,58%) |
| Clientes com chamado | 235 | 237 |
| Clientes com incidente confirmado | 20 | 10 |
| Clientes com revogação em 7 dias | 162 | 178 |

**Diferença descritiva: +1,80 ponto percentual.** O gerador tem uma premissa favorável a B na etapa de redirecionamento; o resultado serve para estudar o método, não para validar a intervenção em produção. Numa decisão real, eu verificaria a qualidade de instrumentação, o intervalo versus o ganho mínimo de negócio e os limites das métricas de proteção antes de expandir. Contagens baixas de incidentes não demonstram segurança.

## Reproduzir

1. Abra [o notebook](Open_Finance_AB_Faker.ipynb) no Colab ou baixe e importe o arquivo.
2. Execute as células em ordem. O notebook recria os dados, constrói a amostra e calcula as estatísticas.
3. A última célula, opcional, exporta os CSVs completos. A pasta [dados](dados/) tem os três agregados usados para construir os visuais no Looker Studio, aqui representados por uma figura estática.

**Referências:** [Banco Central: jornada de compartilhamento](https://www.bcb.gov.br/meubc/faqs/p/como-levar-seus-dados-de-um-banco-para-outro) · [Microsoft Research: robustez em testes A/B](https://www.microsoft.com/en-us/research/publication/trustworthy-analysis-of-online-a-b-tests-pitfalls-challenges-and-solutions/).
