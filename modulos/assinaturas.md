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
| `A` em lote | 348, Renovação de Assinaturas | valor, período, número de parcelas e vencimento da 1ª parcela da tela, **opcionais**; rota, tipo, dia de vencimento e tipo de pagamento copiados da assinatura atual |

A página 348 lista as assinaturas ativas que terminam no mês/ano escolhido, e o usuário marca as que vai renovar. O que for informado vale para **todos** os pedidos marcados. Campo em branco repete a assinatura atual de cada pedido:

| Campo | Em branco |
|---|---|
| Valor | total do item do pedido |
| Início | dia seguinte ao fim da assinatura atual |
| Fim | início + a mesma duração, em meses, da assinatura atual: `round(months_between(fim + 1, início))` |
| Número de parcelas | o da assinatura atual |
| Vencimento da 1ª parcela | dia 10 do mês seguinte à renovação |

- O número de parcelas usado fica gravado na nova assinatura e vira o padrão da próxima renovação.
- O vencimento entra pelo parâmetro `p_data_vencimento`, com `default null`, que só o modo `A` usa.

- A duração é contada com o fim + 1 dia: 01/01 a 31/12 renova para 01/01 a 31/12. A conta antiga, `trunc(months_between(fim, início))`, tirava um mês dessas assinaturas.
- Período quebrado (ex.: começou em 15/05 e vai até 31/12) renova com a mesma duração; para alinhar a um ano cheio, informar as datas.
- **A rotina recusa:**
  - valor zero ou negativo;
  - fim antes do início, ou início dentro da assinatura atual;
  - duração que não dá para calcular (assinatura com início depois do fim);
  - número de parcelas fora de 1 a 99 ou não inteiro;
  - vencimento anterior a hoje.
- **Parcelas:** valor dividido pelo número de parcelas, com a diferença do arredondamento na última. As seguintes vencem mês a mês, contadas a partir da 1ª (`add_months(1º vencimento, n - 1)`): 31/12 → 31/01 → 28/02, e 30/01 → 28/02 → 30/03, sem escorregar. O `DIA_VENCIMENTO` da assinatura não entra na conta.
- **Modo manual:** a 1ª parcela continua no dia 10 do mês seguinte.
- **Erro:** desfaz só o que foi gravado para aquele pedido (savepoint) e devolve `Pedido <id>: <mensagem>`.

## 4. Pendências

- **Valor informado não vira o "valor anterior" do ano seguinte.** Vai só para as parcelas; o item continua com o valor antigo, e a próxima renovação em branco volta a ele. Proposta: as duas renovações gravam `TF_VENCIMENTO_PEDIDO.ID_ASSINATURA_PEDIDO`, e o padrão passa a ser a soma das parcelas da última assinatura. Depende de a coluna existir na produção.
- No modo manual (página 347), a primeira parcela continua fixa no dia 10; o vencimento informado só existe no lote (§3).

## Changelog

- 2026-12-08 — Renovação em lote: número de parcelas e vencimento da 1ª parcela informados na página 348, opcionais. Parâmetro novo `p_data_vencimento` na spec. Compilação testada no DEV; falta validar na página.

- 2026-12-08 — Documento criado. A renovação em lote passou a aceitar valor e período informados na página 348, todos opcionais. O período padrão foi corrigido para não perder um mês. Agora é uma renovação por pedido, e um erro desfaz só o pedido que falhou. Validado no DEV.
