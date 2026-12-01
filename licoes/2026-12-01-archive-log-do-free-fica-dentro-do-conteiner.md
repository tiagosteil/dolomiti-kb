---
data: 2026-12-01
area: oracle
ocorrencias: 1
---

# No Free em contêiner, o archive log nasce gravando dentro do contêiner

## Regra
No Oracle Free em contêiner, logo depois de criar o banco, apontar os archives para uma área de recuperação (FRA) dentro do volume e conferir com `alter system archive log current`. Os parâmetros são `db_recovery_file_dest` com teto e `log_archive_dest_1 = 'LOCATION=USE_DB_RECOVERY_FILE_DEST'`. O `ENABLE_ARCHIVELOG` liga o modo, mas não define o destino.

## Contexto
Primeira subida do banco na `vm-dev` em 2026-12-01, com a imagem `container-registry.oracle.com/database/free:23.26.3.0` e o [compose](../compose/README.md) da Dolomiti. O volume é um bind mount da VM em `/opt/oracle/oradata`. O archive log faz parte do plano de backup ([análise, §7](../analise-producao-oci-vm-docker.md#7-o-que-precisa-mudar-em-relação-à-imagem-dos-links)).

## O que aconteceu
- O banco foi criado com `LOG_MODE = ARCHIVELOG` e `FORCE_LOGGING = YES`, sem erro.
- A conferência do `pos-instalacao.sql` mostrou `LOG_ARCHIVE_DEST_1 = /opt/oracle/product/26ai/dbhomeFree/dbs/arch`, com `db_recovery_file_dest` vazio e tamanho 0.
- Os archives iriam para o `ORACLE_HOME`, na camada gravável do contêiner. Eles sumiriam quando o contêiner fosse recriado, e o disco da VM encheria sem aviso do Oracle.

## Causa raiz
No caminho do Free, o `createDB.sh` da imagem só roda `ALTER DATABASE ARCHIVELOG`. Ele não define `log_archive_dest_n` nem `db_recovery_file_dest`, e o `oracle-free-26ai configure` também não cria uma FRA. Sem nenhum dos dois, o Oracle usa o destino padrão, `$ORACLE_HOME/dbs/arch`. A opção `-archiveLogDest` do `createDB.sh` só existe no caminho do DBCA, que a imagem do Free não usa.

## Como foi resolvido
Na `vm-dev`, com o banco ainda vazio e sem reiniciar:

```sql
alter system set db_recovery_file_dest_size = 10G scope = both;
alter system set db_recovery_file_dest = '/opt/oracle/oradata/fra' scope = both;
alter system set log_archive_dest_1 = 'LOCATION=USE_DB_RECOVERY_FILE_DEST' scope = both;
alter system archive log current;
```

A pasta foi criada antes com o usuário `oracle` do contêiner. O primeiro archive caiu em `/opt/oracle/oradata/fra/FREE/archivelog/2026_12_01/`. A correção passou para a seção 0b do [`pos-instalacao.sql`](../compose/banco/pos-instalacao.sql), e a produção já nasce com ela.

## Sinais de alerta
- `select destination from v$archive_dest where status = 'VALID'` aponta para fora de `/opt/oracle/oradata`.
- `v$recovery_file_dest` com `space_limit` 0.
- O disco da VM diminui sem o `du` do volume crescer junto: é a camada do contêiner.

## Onde se aplica
Toda subida do Oracle Free em contêiner da Dolomiti, no dev e na produção, e qualquer recriação do banco com o volume vazio. O teto da FRA da produção e a decisão de deixá-la ou não no mesmo block volume dos datafiles entram no desenho do backup ([análise, §10](../analise-producao-oci-vm-docker.md#10-itens-em-aberto)). Sem backup que apague os archives, a FRA enche, e o banco para com `ORA-00257`.
