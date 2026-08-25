# Projeto 3 — Estatísticas do PIX

Este projeto não possui arquivos estáticos armazenados no repositório. 
Os dados são ingeridos diretamente via API pública do Banco Central do Brasil 
(Plataforma Olinda), no momento da construção do dashboard.

## Fonte dos dados

- **Serviço:** Estatísticas do Pix - v1
- **Recurso:** Transações Pix por Município
- **Documentação:** [Olinda - Plataforma Ágil de Serviços de Dados](https://olinda.bcb.gov.br/olinda/servico/Pix_DadosAbertos/versao/v1/aplicacao)

## Endpoint utilizado (exemplo — referência 2020-01)


## Parâmetros principais

| Parâmetro | Descrição | Exemplo |
|---|---|---|
| `DataBase` | Ano e mês de referência (obrigatório) | `202401` |
| `$top` | Limite de registros retornados | `10000` |
| `$format` | Formato de saída | `json` |
| `$select` | Campos retornados (ver abaixo) | — |

## Campos selecionados

| Campo | Descrição |
|---|---|
| `AnoMes` | Data-base (ano/mês) |
| `Municipio_Ibge` | Código IBGE do município |
| `Municipio` | Nome do município |
| `Estado_Ibge` | Código IBGE do estado |
| `Estado` | Nome do estado |
| `Sigla_Regiao` | Sigla da região |
| `Regiao` | Nome da região |
| `VL_PagadorPF` | Valor total pago por pessoa física |
| `QT_PagadorPF` | Quantidade de transações pagas por PF |
| `VL_PagadorPJ` | Valor total pago por pessoa jurídica |
| `QT_PagadorPJ` | Quantidade de transações pagas por PJ |
| `VL_RecebedorPF` | Valor total recebido por PF |
| `QT_RecebedorPF` | Quantidade de transações recebidas por PF |
| `VL_RecebedorPJ` | Valor total recebido por PJ |
| `QT_RecebedorPJ` | Quantidade de transações recebidas por PJ |
| `QT_PES_PagadorPF` | Quantidade de pessoas físicas pagadoras |
| `QT_PES_PagadorPJ` | Quantidade de pessoas jurídicas pagadoras |
| `QT_PES_RecebedorPF` | Quantidade de pessoas físicas recebedoras |
| `QT_PES_RecebedorPJ` | Quantidade de pessoas jurídicas recebedoras |

## Como usar no Power BI

No Power Query, use **Obter Dados → Web** e cole a URL substituindo o valor 
de `DataBase` (ex.: `202401`, `202402`...) conforme o período desejado. 
Para consolidar múltiplos meses, use uma função parametrizada e o recurso 
de **Invoke Custom Function** aplicado a uma lista de datas-base.
