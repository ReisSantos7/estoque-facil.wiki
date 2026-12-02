# Estoque Fácil

Projeto acadêmico da disciplina PDS — Grupo 10.

**Autor:** Vinicius Reis dos Santos.

## Objetivo

Controlar o cadastro de produtos, as entradas e saídas de mercadorias, os saldos e o histórico de estoque em uma aplicação web local, com banco relacional e sem custo de hospedagem.

## Documentação

- [Relatório final do projeto](https://github.com/ReisSantos7/estoque-facil/blob/main/docs/RELATORIO-FINAL.md)
- [Manual de instalação e operação](https://github.com/ReisSantos7/estoque-facil/blob/main/docs/MANUAL.md)
- [Arquitetura e validação automatizada](https://github.com/ReisSantos7/estoque-facil/blob/main/docs/ARQUITETURA.md)
- [Dicionário de dados](https://github.com/ReisSantos7/estoque-facil/blob/main/docs/DICIONARIO.md)
- [Código-fonte](https://github.com/ReisSantos7/estoque-facil)

## Funcionalidades e entregas

| Sprint | Tickets | Funcionalidades |
|---|---|---|
| 1 | SCRUM-13, SCRUM-17, SCRUM-21 | Requisitos, organização do Jira e estrutura técnica |
| 2 | SCRUM-5, SCRUM-6, SCRUM-7 | Cadastro, pesquisa e edição de produtos |
| 3 | SCRUM-8, SCRUM-9, SCRUM-10 | Entradas, saídas e consulta de saldo |
| 4 | SCRUM-11, SCRUM-12 | Estoque baixo e histórico de movimentações |

A implementação foi adiantada em relação às entregas parciais. A divisão por sprint organiza a apresentação e a validação das funcionalidades.

## Telas

**Produtos:** cadastro, pesquisa por código ou descrição e edição.

**Consulta de Produtos:** saldo atual, estoque mínimo, pesquisa por produto/grupo e filtro de estoque baixo.

**Portal de Compras:** lançamento e confirmação de entradas, pesquisa de documentos e filtros.

**Portal de Vendas:** lançamento e confirmação de saídas com validação de saldo.

**Gerência de Grupos:** cadastro de grupos e extrato por período, grupo, produto, tipo de movimento e operação.

**Cadastros de apoio:** parceiros e tipos de operação (TOP).

**DBExplorer:** inspeção das tabelas e consultas SQL somente de leitura, com limite de 500 linhas e aproximadamente 2 segundos.

## Tecnologias e arquitetura

Python 3.14 no ambiente do autor, Flask 3.1.2, SQLite, HTML/Jinja2, CSS e JavaScript. Git/GitHub são utilizados para versionamento e Jira para organização das entregas.

A aplicação é um monólito local. As rotas ficam em `app.py`; entidades, serviços e persistência em `domain.py`; as consultas de leitura em `explorer.py`; e o esquema relacional em `schema.sql`. As classes de serviço separam validações e regras de estoque das rotas.

## Banco de dados

O banco é criado automaticamente em `instance/estoque.db`.

| Tabela | Chave primária | Finalidade |
|---|---|---|
| TGFPRO | CODPROD | Produtos |
| TGFGRU | CODGRUPOPROD | Grupos |
| TGFVOL | CODVOL | Unidades |
| TGFPAR | CODPARC | Parceiros |
| TGFTOP | CODTIPOPER + DHALTER | Operações e versões |
| TGFCAB | NUNOTA | Cabeçalho de notas |
| TGFITE | NUNOTA + SEQUENCIA | Itens de notas |
| TGFEST | CODEMP + CODLOCAL + CODPROD + CONTROLE + TIPO + CODPARC | Saldos |
| TSIEMP | CODEMP | Empresa |
| TGFLOC | CODLOCAL | Local de estoque |

Produtos referenciam grupo e unidade. Notas referenciam parceiro, empresa e versão da operação. Itens relacionam notas e produtos. Chaves estrangeiras e transações preservam a consistência.

## Regras de estoque

- Notas pendentes não alteram o estoque.
- A confirmação aplica o efeito da operação; repetir a confirmação não duplica o movimento.
- TOP 1100: compra com entrada. TOP 2100: venda com baixa.
- TOP 1000 e 2000: pedidos sem atualização de estoque.
- Saídas sem saldo suficiente são bloqueadas, com reversão integral em caso de falha.
- Estoque baixo significa saldo menor que o mínimo; saldo igual ao mínimo não é baixo.
- Excluir uma nota confirmada reverte seu efeito. A exclusão é bloqueada se causar saldo negativo.
- Produtos e cadastros vinculados possuem restrições de exclusão.
- O extrato deriva das notas confirmadas com efeito de estoque. Notas excluídas deixam de compor o extrato.

## Instalação no macOS

Com Python 3.14 instalado, abra o Terminal na pasta do projeto e execute:

```bash
python3.14 -m venv .venv314
source .venv314/bin/activate
python -m pip install -r requirements.txt
```

SQLite é acessado pelo módulo sqlite3 do Python, sem necessidade de servidor separado.

## Iniciar e parar

Na instalação do autor:

```bash
cd "$HOME/Downloads/estoque-facil"
source .venv314/bin/activate
python app.py
```

Acesse http://127.0.0.1:5000 e mantenha o Terminal aberto. Para parar, pressione **Control + C** nesse Terminal. Para reiniciar, repita os comandos. O banco é preservado ao encerrar o servidor. Se o projeto estiver em outra pasta, ajuste o comando `cd`.

## Testes

```bash
python -m unittest discover -s tests -v
```

Em 30/11/2026, a suíte do código publicado foi executada em Linux, Python 3.12 e Flask 3.1.2: **55 execuções, sem falhas, em 2,830 segundos**. A contagem inclui testes herdados/importados repetidos, não 55 cenários únicos. Foram usados bancos temporários; o banco do autor não foi alterado.

Os testes abrangem produtos, entradas/saídas, saldo, transações, filtros, exclusões, DBExplorer e rotas HTTP. A conferência visual das telas é complementar.

## Limites do projeto

Sistema acadêmico local, sem emissão fiscal, autenticação por usuário ou infraestrutura de produção. A interface utiliza empresa 1, local 1 e estoque próprio. Não há auditoria permanente das exclusões.
