Projeto pessoal com dados reais e públicos da Olist (marketplace brasileiro), de janeiro de 2017 a agosto de 2018.

## A pergunta

O atraso na entrega derruba a avaliação do cliente? Onde agir primeiro?

## Resposta curta

* 6,8% dos 96.203 pedidos analisados chegaram depois do prazo.
* A nota média é 4,28 no prazo e 2,26 com atraso. Notas 1 e 2 passam de 10% para 63%.
* O atraso subiu de 3,5% para 7,7% (janeiro a agosto, 2017 contra 2018), com pico de 19% em março de 2018.
* 72% dos pedidos atrasados foram postados pelo vendedor dentro do limite.
* O Rio de Janeiro tem 12,1% de atraso, contra 4,5% em São Paulo.
* 77 vendedores (com 50 pedidos ou mais e atraso acima de 10%) somam 23% dos atrasos.

## Recomendação

1. Revisar transporte e prazo prometido nas rotas para o RJ e a BA.
2. Acompanhar os 77 vendedores com um plano de postagem.
3. Alertar quando o % de atraso de um mês, estado ou vendedor passar de 10%.
4. Testar um aviso proativo ao cliente quando o pedido for estourar o prazo, e medir o efeito na nota.

## Arquitetura

CSV > Databricks (bronze, silver, gold em SQL) > Power BI (modelo em estrela, DAX, RLS por região)

## Telas

!\[Resumo](imagens/01-resumo.png)
!\[Detalhamento](imagens/02-detalhamento.png)



## Fonte

Brazilian E-Commerce Public Dataset by Olist, disponível no Kaggle. Os arquivos originais não estão neste repositório.

