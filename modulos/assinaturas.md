# Módulo Assinaturas

Pedidos de assinatura de jornal: período, rota de entrega, renovação e parcelas. Convenções gerais em [../convencoes/](../README.md).

## 1. Modelo de dados

| Tabela | Papel | Observações |
|---|---|---|
| `TF_PEDIDO` | pedido | assinatura = `TIPO_PEDIDO = 'A'`; cancelado = `DATA_CANCELAMENTO` preenchida |
| `TF_ITEM_PEDIDO` | item do pedido | na assinatura, **um item só** (§2) |
| `TF_ASSINATURA_PEDIDO` | período da assinatura | `STATUS` `A` ativa / `I` inativa; `TIPO_ASSINATURA` `D`/`F`; `NRO_PARCELAS_RENOVACAO` e `ID_TIPO_PAGTO_RENOVACAO` obrigatórios; log em `LTF_ASSINATURA_PEDIDO` |
| `TF_VENCIMENTO_PEDIDO` | parcelas | `ID_ASSINATURA_PEDIDO` (FK para a assinatura) existe no DEV, mas nenhuma rotina preenche (§4) |

O código fica no pacote `TF_PCK_PEDIDO` (`prc_renova_assinatura`, `prc_entrega_assinatura`).

## 2. Regras de negócio

- **Pedido de assinatura tem um item só.** O valor do item é o valor de referência da assinatura (`tf_pck_pedido.fnc_valor_pedido`).
- **Uma assinatura ativa por pedido:** a de maior `ID_ASSINATURA_PEDIDO` com `STATUS = 'A'`. Renovar é inativar a atual, gravar a nova como ativa e gerar as parcelas dela.

## 3. Renovação

`tf_pck_pedido.prc_renova_assinatura`, em dois modos:

| Modo | Página | De onde vêm os dados |
|---|---|---|
| `M` manual | 347 | tudo da tela: rota, tipo, período, valor, parcelas, tipo de pagamento, dia de vencimento |
| `A` em lote | 348, Renovação de Assinaturas | valor e período da tela, **opcionais**; rota, tipo, dia de vencimento, parcelas e tipo de pagamento copiados da assinatura atual |

A página 348 lista as assinaturas ativas que terminam no mês/ano escolhido, e o usuário marca as que vai renovar. Valor e datas informados valem para **todos** os pedidos marcados. Campo em branco repete a assinatura atual de cada pedido:

| Campo | Em branco |
|---|---|
| Valor | total do item do pedido |
| Início | dia seguinte ao fim da assinatura atual |
| Fim | início + a mesma duração, em meses, da assinatura atual: `round(months_between(fim + 1, início))` |

- A duração é contada com o fim + 1 dia: 01/01 a 31/12 renova para 01/01 a 31/12. A conta antiga, `trunc(months_between(fim, início))`, tirava um mês dessas assinaturas.
- Período quebrado (ex.: começou em 15/05 e vai até 31/12) renova com a mesma duração; para alinhar a um ano cheio, informar as datas.
- **A rotina recusa** valor zero ou negativo, fim antes do início, início dentro da assinatura atual e duração que não dá para calcular (assinatura com início depois do fim).
- **Parcelas:** valor dividido pelo número de parcelas, com a diferença do arredondamento na última. A primeira vence sempre no **dia 10 do mês seguinte à renovação**, sem olhar o `DIA_VENCIMENTO` nem o início do período.
- **Erro:** desfaz só o que foi gravado para aquele pedido (savepoint) e devolve `Pedido <id>: <mensagem>`.

## 4. Pendências

- **Valor informado não vira o "valor anterior" do ano seguinte.** Vai só para as parcelas; o item continua com o valor antigo, e a próxima renovação em branco volta a ele. Proposta: as duas renovações gravam `TF_VENCIMENTO_PEDIDO.ID_ASSINATURA_PEDIDO`, e o padrão passa a ser a soma das parcelas da última assinatura. Depende de a coluna existir na produção.
- Primeira parcela fixa no dia 10 (§3).

## Changelog

- 2026-12-08 — Documento criado. A renovação em lote passou a aceitar valor e período informados na página 348, todos opcionais. O período padrão foi corrigido para não perder um mês. Agora é uma renovação por pedido, e um erro desfaz só o pedido que falhou. Validado no DEV.
