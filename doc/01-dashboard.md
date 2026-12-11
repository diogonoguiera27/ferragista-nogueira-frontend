# DOC-01 — Dashboard

**Sistema:** Ferragista Nogueira\
**Módulo:** Dashboard\
**Versão:** 1.0\
**Desenvolvimento:** Frontend\
**Status:** Planejado

## 1. Objetivo da tela

Desenvolver a tela principal do sistema Ferragista Nogueira, permitindo acompanhar de forma simples, rápida e organizada a situação financeira, comercial e operacional da loja de materiais de construção.

O Dashboard deverá ser a primeira tela apresentada ao abrir o sistema, sem necessidade de login ou autenticação.

## 2. Referência visual

![Tela do Dashboard — Ferragista Nogueira](./images/dashboard.png)

A imagem fornecida deverá ser utilizada como referência principal para o desenvolvimento da interface.

O frontend deverá respeitar a estrutura, organização, posicionamento dos componentes, identidade visual, cores e estilo apresentados na imagem.

Utilizar o logotipo oficial da Ferragista Nogueira disponibilizado no projeto.

## 3. Identidade visual

| **Elemento**                    | **Cor**        | **Código HEX** |
| ------------------------------- | -------------- | -------------- |
| Cor principal                   | Laranja        | #F97316        |
| Barra lateral                   | Laranja escuro | #EA580C        |
| Menu selecionado                | Laranja claro  | #FB923C        |
| Fundo principal                 | Cinza-claro    | #F3F4F6        |
| Cards                           | Branco         | #FFFFFF        |
| Texto principal                 | Cinza-escuro   | #111827        |
| Texto secundário                | Cinza          | #6B7280        |
| Bordas                          | Cinza-claro    | #E5E7EB        |
| Entradas e resultados positivos | Verde          | #16A34A        |
| Saídas e valores negativos      | Vermelho       | #DC2626        |
| Alertas                         | Amarelo        | #D97706        |
| Informações                     | Azul           | #2563EB        |

**Fonte:** Inter.

Utilizar cantos arredondados, sombras suaves, ícones modernos e espaçamentos padronizados.

## 4. Barra lateral — Sidebar

A barra lateral deverá possuir fundo laranja, logotipo oficial da empresa na parte superior, ícones brancos e textos brancos.

### Menus

1. Dashboard
2. Produtos
3. Estoque
4. Vendas
5. Clientes
6. Crediário
7. Fornecedores
8. Compras
9. Orçamentos
10. Entregas
11. Financeiro
12. Relatórios
13. Ferramentas
14. Configurações

O menu selecionado deverá possuir um destaque visual em laranja mais claro.

A sidebar deverá ser criada como um componente reutilizável, mantendo exatamente a mesma estrutura, ordem, cores e dimensões em todas as telas do sistema.

## 5. Cabeçalho — Header

O cabeçalho deverá apresentar:

- Botão para recolher ou expandir a barra lateral.
- Título da página atual.
- Campo de pesquisa global.
- Ícone de pesquisa.
- Ícone de notificações.
- Contador de notificações pendentes.
- Data atual.

Não deverá possuir foto de perfil, identificação de usuário, botão de login ou botão de sair.

## 6. Área principal

Na parte superior da área principal, apresentar:

- Título: Dashboard.
- Subtítulo: Visão geral da loja.
- Filtro de período.
- Botão de atualização dos indicadores.

### Opções de filtro

- Hoje.
- Ontem.
- Últimos 7 dias.
- Últimos 30 dias.
- Este mês.
- Mês anterior.
- Este ano.
- Período personalizado.

Os indicadores explicitamente identificados como diários ou mensais deverão manter seus respectivos períodos claramente informados.

## 7. Cards de indicadores

O Dashboard deverá apresentar sete cards principais.

### 7.1. Capital investido

Apresentar o valor total aportado pelos proprietários na empresa.

- Ícone de carteira.
- Cor laranja.
- Valor em reais.
- Descrição: Total aportado na loja.

### 7.2. Vendas de hoje

Apresentar o valor total das vendas realizadas no dia, incluindo vendas à vista e fiadas, descontando os cancelamentos aplicáveis.

- Ícone de carrinho.
- Cor verde.
- Valor total vendido.
- Comparação percentual com o dia anterior.

### 7.3. Entradas de hoje

Apresentar todo dinheiro efetivamente recebido pela empresa no dia.

- Ícone de seta para baixo.
- Cor verde.
- Valor recebido.
- Comparação com o dia anterior.

### 7.4. Saídas de hoje

Apresentar todo dinheiro efetivamente pago pela empresa no dia.

- Ícone de seta para cima.
- Cor vermelha.
- Valor total pago.
- Comparação com o dia anterior.

### 7.5. Lucro no mês

Apresentar o resultado financeiro gerencial da empresa no mês, considerando receitas, custos das mercadorias vendidas, despesas e tributos aplicáveis.

- Ícone de gráfico de crescimento.
- Cor verde para lucro e vermelha para prejuízo.
- Valor do resultado.
- Comparação com o mês anterior.

### 7.6. Valor em estoque

Apresentar o valor total das mercadorias disponíveis e reservadas que ainda pertencem ao estoque da empresa, calculado pelo custo.

- Ícone de caixa.
- Cor laranja.
- Valor total em estoque.
- Quantidade de produtos cadastrados.

### 7.7. Compras fiadas a receber

Apresentar o valor total que os clientes ainda devem à loja.

- Ícone de clientes.
- Cor laranja.
- Valor total pendente.
- Quantidade de clientes com saldo devedor.

## 8. Gráfico de movimentação financeira

Apresentar um gráfico de barras comparando entradas e saídas financeiras da empresa.

### Características

- Entradas representadas pela cor laranja.
- Saídas representadas pela cor cinza.
- Eixo horizontal com os dias ou meses.
- Eixo vertical com os valores monetários.
- Legenda de identificação.
- Tooltip com informações ao passar o mouse.
- Filtro de período.
- Atualização dinâmica dos dados.

O gráfico deverá considerar os recebimentos e pagamentos efetivamente realizados, e não apenas o faturamento das vendas.

## 9. Gráfico de vendas por categoria

Apresentar um gráfico de rosca demonstrando a distribuição das vendas por categoria de produtos.

### Categorias de exemplo

- Cimentos.
- Alvenaria.
- Agregados.
- Tintas.
- Ferragens.
- Outros.

### Informações apresentadas

- Valor total vendido no centro do gráfico.
- Percentual de participação por categoria.
- Valor vendido por categoria.
- Legenda com cores.
- Filtro de período.

As categorias deverão ser carregadas conforme os produtos cadastrados no sistema.

## 10. Últimas vendas

Apresentar uma tabela resumida das vendas mais recentes realizadas na loja.

### Colunas

| **Coluna**         | **Descrição**          |
| ------------------ | ---------------------- |
| Nº da venda        | Identificador da venda |
| Cliente            | Nome do comprador      |
| Valor              | Valor total da venda   |
| Forma de pagamento | Modalidade utilizada   |

### Formas de pagamento

- Pix.
- Dinheiro.
- Cartão de crédito.
- Cartão de débito.
- Fiado.
- Pagamento misto.

### Ações

- Visualizar venda.
- Ver todas as vendas.

O botão Ver todas deverá direcionar para a tela de histórico de vendas.

## 11. Produtos com estoque baixo

Apresentar uma listagem dos produtos que precisam de reposição.

### Informações

- Ícone ou imagem do produto.
- Nome do produto.
- Código interno.
- Quantidade atual.
- Unidade de medida.

Os produtos deverão ser destacados quando o estoque disponível atingir ou ficar abaixo do limite mínimo configurado.

Produtos sem estoque deverão receber destaque vermelho.

### Ações

- Visualizar produto.
- Ver produtos com estoque baixo.

## 12. Alertas e pendências

Apresentar uma área destinada às situações que precisam de atenção do proprietário.

| **Alerta**                    | **Cor**  |
| ----------------------------- | -------- |
| Contas próximas do vencimento | Vermelho |
| Clientes com compras fiadas   | Amarelo  |
| Produtos sem estoque          | Vermelho |
| Entregas pendentes            | Azul     |

Cada alerta deverá apresentar:

- Ícone de identificação.
- Título.
- Descrição.
- Quantidade de registros.
- Redirecionamento para o módulo correspondente.

Os alertas deverão ser gerados automaticamente conforme os registros existentes no sistema.

## 13. Regras de funcionamento

- O sistema deverá iniciar diretamente no Dashboard.
- Vendas fiadas deverão aumentar o valor vendido, mas não as entradas financeiras até que sejam pagas.
- O recebimento de uma dívida deverá aumentar as entradas financeiras e reduzir o saldo devedor do cliente.
- O recebimento de uma dívida não deverá gerar uma nova venda.
- Compras de mercadorias deverão atualizar o estoque após o recebimento dos produtos.
- Pagamentos de despesas deverão atualizar os indicadores de saídas financeiras.
- O capital investido não deverá ser confundido com faturamento.
- O valor do estoque deverá ser calculado pelo custo das mercadorias.
- Os indicadores deverão ser atualizados conforme as movimentações do sistema.

## 14. Componentes reutilizáveis

| **Componente** | **Responsabilidade**            |
| -------------- | ------------------------------- |
| AppLayout      | Estrutura global do sistema     |
| Sidebar        | Menu lateral                    |
| Header         | Cabeçalho                       |
| PageHeader     | Título e descrição da página    |
| StatCard       | Cards de indicadores            |
| PeriodFilter   | Filtro de período               |
| FinancialChart | Gráfico financeiro              |
| CategoryChart  | Gráfico de vendas por categoria |
| RecentSales    | Tabela de últimas vendas        |
| LowStockList   | Produtos com estoque baixo      |
| AlertsPanel    | Alertas e pendências            |
| StatusBadge    | Indicadores de situação         |

## 15. Responsividade

A interface deverá se adaptar a computadores, notebooks, tablets e smartphones.

Em telas menores:

- A barra lateral deverá ser recolhível.
- Os cards deverão ser reorganizados.
- Os gráficos deverão se ajustar ao espaço disponível.
- As tabelas deverão permitir rolagem horizontal quando necessário.
- Nenhum componente deverá ultrapassar os limites da tela.

## 16. Desenvolvimento inicial

Nesta primeira etapa, desenvolver somente o frontend utilizando dados simulados (mocks).

Os dados simulados deverão ficar separados dos componentes visuais, permitindo a futura integração com a API.

Não implementar:

- Login.
- Autenticação.
- Recuperação de senha.
- Gerenciamento de usuários.
- Banco de dados.
- Backend.

## 17. Critérios de conclusão

- Interface desenvolvida conforme a imagem de referência.
- Logotipo oficial da Ferragista Nogueira aplicado.
- Barra lateral laranja.
- Todos os menus disponíveis.
- Cards financeiros implementados.
- Gráficos implementados.
- Filtros de período funcionais com dados simulados.
- Tabela de últimas vendas implementada.
- Listagem de estoque baixo implementada.
- Alertas e pendências implementados.
- Layout responsivo.
- Componentes reutilizáveis.
- Ausência de tela de login.
- Ausência de erros na execução do frontend.

## 18. Resultado esperado

Uma tela de Dashboard moderna, profissional, organizada e funcional, seguindo a identidade visual da Ferragista Nogueira e servindo como padrão visual para todas as demais telas do sistema.