# Churn: a lista que acha mais clientes perdidos alcança só 8% do dinheiro

Com ligação para 20% dos clientes, chamar os de **maior risco** alcança 31% dos que vão embora, mas só **8% do dinheiro** deles. Ordenando por **risco × valor**, a mesma equipe alcança **50%**.

![Resultado](images/hero.png)

## Problema
Todo modelo de churn diz quem vai sair. A equipe comercial precisa de outra resposta: **se eu só consigo ligar para 1 em cada 5 clientes, por quem eu começo?** Em compras eu usava a curva ABC para isso, olhar primeiro onde está o dinheiro.

## Dados
- **Fonte:** [Online Retail II, UCI](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (Chen, D.). **Dados reais** de um atacadista online do Reino Unido, de dez/2009 a dez/2011. O notebook baixa a cópia pública do pacote [onlineretail2](https://github.com/allanvc/onlineretail2).
- 1.067.371 linhas. Com cliente identificado, sem repetição e só produto: **794.163 linhas, 5.852 clientes, £ 17,1 milhões**.

| Termo | Significado |
|---|---|
| Cliente ativo | Comprou nos últimos 180 dias |
| Churn (perdido) | Ativo que passa os 90 dias seguintes sem comprar. **Definição minha**, a loja não tem contrato |
| Dinheiro em risco | O que o cliente perdido comprou nos 180 dias anteriores |
| AUC | Chance de pôr quem sai na frente de quem fica. 0,5 é sorteio |

## Abordagem
1. **Régua de churn pelos dados:** 80% das recompras vêm em até 90 dias.
2. **Fotos no tempo:** treino com 7 fotos de 2010, escolha em mar/2011, teste em jun e set/2011. O modelo nunca vê o futuro.
3. **Três modelos contra duas regras simples.**
4. **Cinco listas de ligação** com o mesmo tamanho (20% dos clientes), medidas em clientes e em dinheiro.
5. **Reamostragem** de 1.000 vezes, para ver se o resultado depende de poucos clientes grandes.

## Resultados
Média dos dois testes, ligando para 20% dos clientes:

| Como montar a lista | Clientes perdidos alcançados | Dinheiro alcançado |
|---|---|---|
| Sumiu há mais tempo | 29% | 24% |
| Maior risco (modelo) | 31% | **8%** |
| Tempo sumido × valor (planilha) | 16% | 45% |
| **Risco × valor (modelo)** | 14% | **50%** |

- AUC do modelo escolhido (regressão logística): 0,750 em junho e 0,735 em setembro. Os outros modelos empatam.
- Na reamostragem, o ganho sobre a conta de planilha foi de 2 a 8 pontos em junho e de 1 a 10 em setembro.

## Conclusão
A pergunta certa não é "quem vai sair?", é "quem vai sair e faz falta?". Uma conta de planilha já resolve a maior parte, e o modelo acrescenta 5 pontos. Eu começaria pela planilha e deixaria o modelo rodando ao lado.

## Limitações
- Alcançar não é segurar: a base não diz se a ligação faria o cliente ficar.
- Na lista por risco × valor, de 64% a 73% dos contatados não iam sair. Só vale com contato barato.
- O modelo errou o total em setembro (previu 49%, foram 39%), por causa do Natal. Serve para ordenar, não para prever quantos saem.
- Sem cliente identificado ficaram de fora 243 mil linhas.

## Próximos passos
- Teste com grupo de controle: ligar para metade da lista e comparar
- Incluir a época do ano no modelo
- Refazer com a régua de 60 e de 120 dias

## Tecnologias
Python (pandas, scikit-learn, matplotlib) · IA

## Como rodar
Abra `customer_churn.ipynb` no Google Colab e clique em "Executar tudo". Os dados são baixados na primeira execução.

---
*Construído com apoio de IA; a pergunta de negócio, as decisões e as conclusões são minhas.*
