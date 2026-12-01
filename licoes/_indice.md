# Lições ativas

Regras aprendidas na operação. Carregado em toda sessão pelo `CLAUDE.md`: manter **curto** (até ~40 linhas). Formato: `- **regra** — [detalhe](arquivo.md) (AAAA-MM-DD)`, numa seção por área (OCI, Oracle, APEX e ORDS, Docker, nginx, Integrações bancárias, JRI). A seção nasce com a primeira lição da área.

Passou do limite: consolidar lições parecidas, promover as maduras para o `CLAUDE.md` ou para um runbook, e retirar daqui.

## OCI

- **Upgrade da conta para Pay As You Go com cartão de crédito internacional da empresa, nunca pré-pago (o físico é o mais seguro; o virtual passou na Dolomiti em 2026-11-28, mas há relatos de recusa); a A1 grátis é 2 OCPU / 12 GB no total da conta; alerta de orçamento antes de subir recursos** — conta Free Tier tem menos capacidade A1 e sofre recolhimento por ociosidade — [lição](2026-09-16-conta-oci-paga-e-franquia-a1.md) (2026-09-16, ExpertBase)
- **Em VM Ubuntu da OCI, liberar cada porta no NSG e no `iptables` da imagem (só a 22 vem aberta), antes do Docker; depois dele, nunca `netfilter-persistent save`; porta publicada pelo Docker passa por fora do `INPUT`, então publicar só em `127.0.0.1` ou no IP privado** — [lição](2026-09-30-iptables-da-imagem-ubuntu-e-docker.md) (2026-09-30, ExpertBase)
- **Para pausar a cobrança, parar a VM pelo console, CLI ou API, nunca com `shutdown` no sistema operacional** — [lição](2026-11-05-parar-a-vm-pelo-console.md) (2026-11-05)

## Oracle

- **No Free, todo datafile da PDB nasce com teto, menos SYSTEM e SYSAUX (undo 2 GB, USERS e auditoria 1 GB), com `undo_retention` 900 sem garantia, e alerta acima de 9 GB** — acima de 12 GB a PDB não abre em nenhum modo (`ORA-12954`); os tetos ficam no [`pos-instalacao.sql`](../compose/banco/pos-instalacao.sql) — [lição](2026-11-24-free-pdb-nao-abre-acima-de-12-gb.md) (2026-11-24, uc-local-apex-dev)
- **No Free em contêiner, o `ENABLE_ARCHIVELOG` grava os archives em `$ORACLE_HOME/dbs`, dentro do contêiner: logo depois de criar o banco, apontar para uma FRA no volume, com teto, e conferir com `archive log current`** — a correção fica no [`pos-instalacao.sql`](../compose/banco/pos-instalacao.sql) — [lição](2026-12-01-archive-log-do-free-fica-dentro-do-conteiner.md) (2026-12-01)
- **Antes de levar código do 11g para o 21c ou mais novo, procurar no `dba_source` os recursos removidos (`dbms_obfuscation_toolkit`, `wm_concat`) e tratar cada um antes do import; senha só com `DBMS_CRYPTO` e salt por usuário, nunca `APEX_UTIL.GET_HASH`** — [lição](2026-11-10-recursos-removidos-no-21c.md) (2026-11-10)

## Docker

- **No compose do banco, `TZ=America/Sao_Paulo`, e conferir `select sysdate from dual` logo depois de subir** — o contêiner vem em UTC, e a produção roda no horário de Brasília — [lição](2026-11-05-conteiner-oracle-vem-em-utc.md) (2026-11-05)
- **No contêiner, `localhost` é o próprio contêiner: o banco chama o proxy pelos nomes `*.localhost`, apontados por `extra_hosts` para o IP privado da VM de aplicação** — [lição](2026-11-05-localhost-no-conteiner-e-o-proprio-conteiner.md) (2026-11-05)

## Integrações bancárias

- **Trocar o PFX do Sicoob só pelo [runbook](../runbooks/trocar-certificado-sicoob.md)** — a senha fica em mais de uma ocorrência do settings do suez, e só a busca do token valida a troca — [lição](2026-11-06-senha-do-pfx-em-todas-as-ocorrencias.md) (2026-11-06, promovida em 2026-11-10)
