# TG2 - Levantamento de requisitos
<center>

Número do Requisito | Descrição | Classificação | Dependências | Esforço | Relevância | Risco
-- | -- | -- | -- | -- | -- | --
R001 | Cadastrar item de coleção | RF |   | Médio | Alta | Médio
R002 | Visualizar itens cadastrados | RF |   | Baixo | Alta | Baixo
R003 | Pesquisar itens por nome ou categoria | RF |   | Médio | Alta | Médio
R004 | Atualizar informações de um item cadastrado | RF | R001 | Baixo | Alta | Baixo
R005 | Excluir um item cadastrado | RF | R001 | Baixo | Alta | Médio
R006 | Gerenciar empréstimos de itens | RF | R001 | Médio | Alta | Alto
R007 | Visualizar histórico de empréstimos de um item | RF | R001, R006 | Baixo | Média | Baixo
R008 | Controlar quantidade de itens disponíveis para empréstimo | RF | R001, R006 | Médio | Alta | Médio
R009 | Gerenciar vendas de itens | RF | R001 | Médio | Alta | Alto
R010 | Visualizar histórico de vendas de um item | RF | R001, R009 | Baixo | Média | Baixo
R011 | Controlar quantidade de itens disponíveis para venda | RF | R001, R009 | Médio | Alta | Médio
R012 | Gerenciar trocas de itens | RF | R001 | Médio | Média | Alto
R013 | Visualizar histórico de trocas de um item | RF | R001, R012 | Baixo | Média | Baixo
R014 | Classificar itens por categoria | RF |   | Baixo | Média | Baixo
R015 | Gerar relatório de itens cadastrados | RF |   | Médio | Média | Baixo
R016 | Gerar relatório de empréstimos de itens | RF | R006 | Médio | Média | Médio
R017 | Gerar relatório de vendas de itens | RF | R009 | Médio | Média | Médio
R018 | Gerar relatório de trocas de itens | RF | R012 | Médio | Média | Médio
R019 | Software suspender a conta do usuário após 10 minutos sem interação | RNF |   | Baixo | Baixa | Baixo
</center>