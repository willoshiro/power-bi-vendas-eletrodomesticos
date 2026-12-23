# Dashboard de Vendas de Eletrodomésticos — Power BI

Dashboard em Power BI para acompanhar as vendas de eletrodomésticos de uma loja de varejo: quantas unidades foram vendidas, em quais estados, de quais itens e como as vendas evoluíram ao longo dos anos.

> Projeto de estudo desenvolvido em curso de Power BI (novembro/2023), reunindo importação de dados, modelagem simples e construção de visuais interativos. As imagens abaixo são uma recriação visual da página do dashboard, gerada a partir dos dados reais contidos no arquivo `.pbix` original.

![Página completa do dashboard](imagens/print-dashboard.png)

![Dashboard com filtro aplicado (Item = Fogão)](imagens/print-dashboard-filtro.png)

## O que o projeto responde

- Quais estados concentram o maior volume de unidades vendidas?
- Quais itens (eletrodomésticos) mais vendem?
- Como as vendas de cada item evoluíram ano a ano?
- Qual é o total de unidades vendidas no período selecionado?

## Principais resultados

Na base analisada (43 pedidos, de junho/2020 a junho/2021), foram vendidas **2.121 unidades**:

| Item | Unidades |
|---|---:|
| Fogão | 994 |
| Micro-ondas | 722 |
| Geladeira | 395 |
| Lavadora | 10 |

- **São Paulo lidera com folga: 755 unidades**, seguido de Rio de Janeiro (263) e Bahia (192).
- As vendas cresceram de **956 unidades em 2020 para 1.165 em 2021**, com o Fogão assumindo a liderança entre os itens em 2021.

## Dados usados

- Tabela única **Varejo**, com os campos: data do pedido, estado, item e unidades vendidas.
- Base de vendas de eletrodomésticos utilizada no curso: 43 pedidos entre junho/2020 e junho/2021.
- A base e o arquivo `.pbix` não acompanham este repositório por enquanto; as imagens mostram a página com os dados reais do arquivo.

## Página e visuais

Página única **"Loja a Varejo"**, com título "Vendas de Eletrodomésticos", contendo:

- **Gráfico de colunas** — unidades vendidas por estado;
- **Mapa** — distribuição geográfica das unidades vendidas por estado;
- **Gráfico de fita (ribbon)** — evolução das unidades por ano, separada por item, mostrando a troca de liderança entre itens ao longo do tempo;
- **Medidor (gauge)** — total de unidades vendidas;
- **Segmentadores (slicers)** — filtro interativo por item, ano e estado, que atualiza todos os visuais da página.

## Principais medidas e cálculos

- Soma de unidades vendidas, recortada por estado, item e ano;
- Hierarquia de datas do pedido (ano) para a análise temporal;
- Filtros interativos cruzados entre os visuais (cross-filtering).

## O que aprendi

- Importar e preparar dados no Power BI Desktop;
- Montar uma página de dashboard com identidade visual (título e logo);
- Escolher o visual certo para cada pergunta: mapa para geografia, fita para evolução e ranking, medidor para o total;
- Usar segmentadores para transformar um relatório estático em ferramenta de exploração;
- **Qualidade de dados importa:** revisando a base, encontrei um estado grafado como "Pernanbumco" (60 unidades), separado de "Pernambuco" (152) — um erro de digitação que distorce o mapa e os rankings. Tratar a base antes de publicar o dashboard evita esse tipo de leitura errada.

## Como abrir

1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito, Windows);
2. Abra o arquivo `.pbix` do projeto (a ser adicionado a este repositório);
3. Use os segmentadores de item, ano e estado para explorar.

## Sobre

Projeto de **William Oshiro** — Customer Success/CX com dados aplicados a vendas e clientes, estudante de Banco de Dados (Mackenzie EAD).
LinkedIn: https://www.linkedin.com/in/williamoshiro/

## Outros projetos

- 🐍 **[Análise de Vendas em Python](https://github.com/willoshiro/analise-vendas-python)** — análise com pandas respondendo 5 perguntas de negócio sobre 1.668 pedidos.
- 🗄️ **[SQL — Banco de Dados para Data Science](https://github.com/willoshiro/sql-banco-de-dados-data-science)** — modelagem da Fábrica Aurora em SQL Server 2025 Express.
- 👤 **[Meu perfil no GitHub](https://github.com/willoshiro)** — CS/CX com dados aplicados a vendas e clientes.
