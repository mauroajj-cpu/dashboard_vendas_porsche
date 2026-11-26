# Dashboard de vendas da Porsche 

Dashboard interativo construído a partir de uma planilha de 100 vendas de Porsche (valores em dólares, cidades dos EUA), com filtros por modelo, ano-modelo, cidade e forma de pagamento.
---

Link publicado: https://mauroajj-cpu.github.io/dashboard_vendas_porsche/

---

## 1. KPIs

As três perguntas vieram do briefing do pedido. Abaixo, o que cada uma resolve e o limite que os dados impõem.

1. **Quais os principais modelos vendidos por cidade?** Mostra onde cada modelo tem tração e orienta estoque e mix local. Limite: a maioria das cidades tem 1 ou 2 vendas, então o "modelo líder" de cada uma é indicativo, não conclusivo. Empates aparecem listados.
2. **Qual o ano-modelo mais vendido em um período?** Mostra quais anos-modelo giram mais e ajuda a decidir quais comprar ou ofertar. Por isso existe o filtro de período (de/até, por mês).
3. **Insights de carros populares por cidade.** Mostra onde os modelos mais acessíveis pesam mais no resultado. A base não traz a classificação "popular", então defini: **venda de até a mediana de preço da base (cerca de US$ 115 mil)**. Se houver um critério melhor, como a linha do modelo, basta trocar.

Indicadores de apoio: vendas, receita, ticket médio, modelo líder, ano-modelo líder e formas de pagamento.

---

## 2. Prompt e evolução

**Prompt original** (resumo fiel do pedido):

> Utilize o recurso de canvas e renderize uma dashboard em HTML ao lado. Filtros: modelo da Porsche, model year, city, pay method. Perguntas de negócio e KPIs: principais modelos vendidos por cidade; ano de modelo mais vendido em um período; insights de vendas de carros populares com base nos dados de cada cidade. UI/UX baseada no site oficial da Porsche Brasil, com ar elegante e refinado.

**O que mudou até a versão final:**

| Rodada | Pedido | Resultado |
|---|---|---|
| 1 | Prompt original | Dashboard no estilo Porsche: fundo branco, preto profundo, tipografia leve, vermelho só como destaque, modo escuro. Acrescentei filtro de período e a opção de excluir cancelados, porque a pergunta 2 exige período. |
| 2 | "Melhore a UI/UX para o nível do site da Porsche" | Cabeçalho fixo com navegação, faixa de abertura escura, filtros fixos com etiquetas removíveis, indicadores em faixa, tipografia maior, rodapé e alternância de tema. |
| 3 | Versão Power BI, segunda regra para `INVALID`, agente com duas skills | Foram criados cartões brancos com título sobre fundo cinza, painel de filtros à direita com seleção múltipla, indicadores, matriz, barras, colunas, rosca, caixa de insights e abas de página ("Visão geral" e "Populares"). Análise da ordem das datas pelo sale_id, criação da regra de interpolação e das colunas data_final, data_origem, data_min, data_max e data_futura. E ao final foram inseidos 2 agents, Agente com duas skills. tratar-dados limpa a base e desenhar-dashboard gera o HTML nos dois estilos. O agent.md orquestra a ordem e exige que as ressalvas sejam informadas. |

Dentro da rodada 1 corrigi um conflito de nomes no código (o campo de estado e o de status de entrega usavam a mesma chave), antes de publicar.

---

## 3. Tratamento da base antes de ir para a IA

A planilha já trazia colunas `*Sanitized`, mas ainda tinha problemas:

- **24 de 100 datas com o texto `INVALID`.** Na primeira versão, essas vendas ficaram fora de qualquer filtro de período. Nada foi estimado nesse momento.
- **Datas futuras:** 24 vendas com data posterior a 24/11/2026. Foram apenas sinalizadas, não corrigidas.
- **Nomes** de clientes e vendedores fora de padrão.
- **Pouco volume por cidade:** 100 vendas em cerca de 85 cidades.

Na rodada 3 o tratamento virou código (`tratar-dados`), com duas regras:

1. **Regra 1, validação.** Data só vale no formato `yyyy-mm-dd`. `INVALID` vira data ausente. Nomes ficam em formato título.
2. **Regra 2, recuperação.** O `sale_id` segue quase a ordem das datas (4 quedas em 76 válidas). Descartam-se as datas fora de ordem e cada data ausente é interpolada entre o vizinho anterior e o seguinte. Resultado: **24 datas estimadas**, cada uma com intervalo mínimo e máximo, marcadas como `estimada`.

Datas estimadas são aproximações. O relatório Power BI permite desmarcar "Incluir datas estimadas".

---

## 4. Ferramentas usadas

**Os dois, no ambiente do Claude (não foi usado o ChatGPT):** por falta de tokens.

- **Artefato HTML (equivalente ao Canvas):** as duas dashboards foram geradas e publicadas como páginas ao lado da conversa.
- **Agente com skills:** na rodada 3 montei o agente `analista-vendas-porsche` com duas skills (veja abaixo). As skills são arquivos executáveis; o tratamento e a versão Power BI foram gerados rodando seus scripts. O agente está empacotado, mas não foi executado como processo separado.


- Cidades com poucas vendas geram rankings pouco conclusivos.
- A definição de "popular" é minha e está explícita na página.
- O dashboard Porsche já publicado usa a base anterior à regra 2; a versão Power BI usa a base tratada.
- A versão gerada pelo agente no estilo Porsche usa as datas estimadas sem marcá-las.
- Eu não abri as páginas renderizadas para conferência visual, só validei a sintaxe do código.

---

## 5. Autor!

* [@mauroajj-cpu](https://github.com/mauroajj-cpu)
* [Linkedin](https://www.linkedin.com/in/mauro-jansen-204488104/)
* [Gmail](mailto:mauroajj@gmail.com?subject=Olá,%20Contrate-me%21%21)
* [Whatsapp](https://wa.me/5598985947388)

---
