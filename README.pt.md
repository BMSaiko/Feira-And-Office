# Feira & Office

[🇬🇧 English](README.md) · 🇵🇹 Português

> Aplicação desktop em JavaFX para um negócio de papelaria: loja para clientes e back office para stock, encomendas e pagamentos SEPA.

> Anteriormente `Sheets and Picks`; o projeto Gradle mantém esse nome.

| | |
|---|---|
| **Contexto** | CTESP — Desenvolvimento Ágil de Software |
| **Ano** | 2023/24 |
| **Equipa** | Grupo 2, Scrum com 6 sprints |
| **Stack** | Java 19 · JavaFX · Gradle · SQL Server (JDBC) · cliente REST (Jackson) · XML/XSD · JUnit 5 |

![Diagrama de casos de uso](Docs/Caso%20De%20Uso%20-%20Feira%26Office.png)

## O que este projeto demonstra
- Um cliente desktop sobre duas fontes de dados: uma **API REST** para produtos, clientes e encomendas, e **SQL Server** para utilizadores, stock e pagamentos.
- **XML validado com XSD**: importação das confirmações de encomenda dos fornecedores e geração de ficheiros SEPA de crédito e débito.
- **Scrum** ao longo de um semestre, com plannings, retrospetivas e plano de testes UAT.

## Funcionalidades
- **Clientes**: registo, login, consulta de produtos, carrinho e encomendas.
- **Funcionários**: login com papel (admin, operador, fornecedor), gestão de utilizadores, confirmação ou rejeição do stock recebido, gestão de encomendas e produtos.
- **Pagamentos**: ficheiros SEPA de crédito e débito por fornecedor, validados antes de usar.

## Estrutura
| Caminho | Conteúdo |
|---|---|
| `SheetsAndPicks/src/main/java/com/example/Feira_and_Office/` | Loja do cliente |
| `SheetsAndPicks/src/main/java/com/example/sheetsandpicks/` | Back office |
| `SheetsAndPicks/src/main/java/com/example/util/` | Cliente da API REST e modelos partilhados |
| `SheetsAndPicks/src/main/*.xsd` | Esquemas das confirmações de encomenda e SEPA |
| `Docs/` | Diagramas, documentos dos sprints, plano UAT |

## Como executar
Compila com JDK 21 (`./gradlew compileJava`). Para usar são precisos os dois serviços abaixo, que não fazem parte deste repositório.

| Variável | Significado |
|---|---|
| `SHEETS_DB_URL` | URL JDBC completo da base de dados SQL Server |
| `EG2_API_USER`, `EG2_API_PASSWORD` | Credenciais da API REST |

```bash
cd SheetsAndPicks
./gradlew run
```

## Notas
- O script da base de dados não está incluído, por isso o back office não arranca só com este repositório.
- Os testes chamam a API e a base de dados reais, por isso falham sem esses serviços.
- Os caminhos dos XSD estão fixos no código, por isso a validação de XML depende da pasta de trabalho.

## Documentação
- [Arquitetura e problemas conhecidos](Docs/ARCHITECTURE.pt.md) (descreve uma versão anterior do back office)
- [Setup](Docs/SETUP.pt.md)
- [Plano de testes UAT](Docs/UAT%20Test%20Plan.pdf)
