# Compose do banco e da aplicação

Os mesmos arquivos servem ao dev e à produção ([ADR 0003](../decisoes/0003-dev-em-a1-com-o-compose-da-producao.md)). Só o `.env` muda.

| Pasta | Onde roda na produção | O que sobe |
|---|---|---|
| [banco/](banco/) | VM banco, sem IP público | Oracle AI Database Free 26ai, com dados em `/opt/oracle/oradata` |
| [aplicacao/](aplicacao/) | VM de aplicação | ORDS com as imagens do APEX, só em `127.0.0.1:8181` |

No dev, as duas pastas sobem na mesma VM, e todos os IPs do `.env` são o IP privado dela. O nginx ([ADR 0004](../decisoes/0004-nginx-no-lugar-de-node4ords-e-suez.md)) e o Tomcat do JRI rodam no host, fora do compose.

**Por que um compose próprio, e não o do uc-local-apex-dev:** as imagens são as mesmas, mas o compose e os scripts de lá foram feitos para o notebook do desenvolvedor: portas em todas as interfaces, senhas em texto relaxadas, archive log desligado e `restart: no`. As diferenças estão na [análise, §7](../analise-producao-oci-vm-docker.md#7-o-que-precisa-mudar-em-relação-à-imagem-dos-links). Do projeto, aproveitamos os tetos de datafile e a limpeza da auditoria, no `pos-instalacao.sql`.

## Primeira subida

A ordem resumida, para uma VM já preparada pelo [runbook subir-vm-oci](../runbooks/subir-vm-oci.md), com Docker e imagens. O passo a passo com conferência entra naquele runbook na primeira execução no dev.

1. Na VM: criar `/opt/oracle/oradata` com dono `54321:54321`, o usuário `oracle` das imagens, e `/opt/dolomiti/ords/config` e `/opt/dolomiti/apex/images`.
2. Em cada pasta, copiar `.env.example` para `.env`, preencher e rodar `chmod 600 .env`.
3. Subir o banco (`docker compose up -d` em `banco/`) e esperar o *healthy*. A imagem já traz um banco pronto em `/opt/oracle/oradata`, mas o volume vazio da VM o esconde, e o `createDB.sh` cria um banco novo. Por isso a primeira subida leva alguns minutos, e as variáveis de criação, como `ENABLE_ARCHIVELOG`, só valem nela.
4. Rodar o [`pos-instalacao.sql`](banco/pos-instalacao.sql) e conferir as saídas: `ARCHIVELOG`, archives em `USE_DB_RECOVERY_FILE_DEST` com a FRA no volume, hora de Brasília, `AL32UTF8` e tetos. O script roda uma vez só: ele cria tablespaces.
5. Subir a aplicação (`docker compose up -d` em `aplicacao/`). Na primeira vez, a imagem instala o ORDS no banco. Desde o APEX 26.1, a Oracle recomenda instalar o ORDS antes do APEX ([ADR 0013](../decisoes/0013-apex-26-2.md)).
6. Instalar o APEX 26.2 ([ADR 0013](../decisoes/0013-apex-26-2.md)) dentro do contêiner do banco, na `FREEPDB1`:
   - antes, conferir os requisitos: SGA de pelo menos 1200 MB, PGA de pelo menos 300 MB e `workarea_size_policy = AUTO` no CDB. A imagem `23.26.3.0` já vem com 1536M, 512M e `AUTO`;
   - rodar `apexins.sql TBS_APEX TBS_APEX TEMP /i/`, depois o `apex_rest_config.sql` (exigido na instalação nova) e o `apxchpwd.sql`, que cria o admin da instância;
   - copiar a pasta `images/` do zip para `/opt/dolomiti/apex/images`.
7. Configurar o ORDS e reiniciar o contêiner:
   ```bash
   docker exec dolomiti-ords ords --config /etc/ords/config config --db-pool default set plsql.gateway.mode proxied
   docker exec dolomiti-ords ords --config /etc/ords/config config set database.api.enabled false
   docker exec dolomiti-ords ords --config /etc/ords/config config --db-pool default set feature.sdw false
   docker restart dolomiti-ords
   ```
8. Tirar o `ORACLE_PWD` do `.env` da aplicação. Ele só volta para atualizar o ORDS.

## Pendências

- **Disco do dev:** o boot de 50 GB da `vm-dev` ficou com 30 GB livres depois do pull das duas imagens. Com o archive log ligado, acompanhar o espaço desde a primeira subida. A franquia grátis de disco é de 200 GB no total da conta, dividida com os discos da produção. O que o dev usar a mais deixa de ser grátis para a produção.
- **Limpeza dos archives:** o `pos-instalacao.sql` cria a FRA em `/opt/oracle/oradata/fra`, com 10 GB no dev ([lição](../licoes/2026-12-01-archive-log-do-free-fica-dentro-do-conteiner.md)).
  - A FRA não entra nos 12 GB do Free, que limitam os dados do banco. O teto dela protege o disco da VM.
  - O plano é levar o backup e os archives para um bucket do Object Storage e apagá-los da FRA. Ela fica só como área de passagem.
  - Sem essa rotina, a FRA enche, e o banco para com `ORA-00257`.
  - Na produção, ainda falta decidir o teto e se a FRA fica no mesmo block volume dos datafiles.
- **Cópia do zip do APEX:** o `apex_26.2.zip` ([ADR 0013](../decisoes/0013-apex-26-2.md)) vai para o Object Storage quando o bucket do backup existir, para reinstalar sempre a mesma versão.
- **Retenção da auditoria:** 7 dias serve ao dev; definir a da produção.
- **Fora deste compose, por ora:** backup (RMAN, Data Pump, Object Storage), configuração do nginx e o JRI.

## Changelog

- **2026-12-01 (6):** `apex_26.2.zip` baixado na `vm-dev`, com tamanho e MD5 iguais aos da Oracle. O SHA256 `50e27e5451435aa79205acbcd22ee44353d36d96768634695eb01b93fa02d782` foi conferido pelo Tiago na página de downloads. A memória da imagem atende ao APEX 26.2 sem ajuste: SGA 1536M, PGA 512M, `workarea_size_policy` `AUTO` e `memory_target` 0.
- **2026-12-01 (5):** APEX 26.2 escolhido ([ADR 0013](../decisoes/0013-apex-26-2.md)). Arquivo `apex_26.2.zip`, com 336.985.587 bytes e MD5 `b55e2bf63b741cbb6cdce4e82c808b8f`, republicado pela Oracle em 2026-10-09. A primeira subida passou a instalar o ORDS antes do APEX, como a Oracle recomenda desde o 26.1, e ganhou a conferência de memória, o `apex_rest_config.sql` e o `apxchpwd.sql`. A pendência da versão do APEX virou a da cópia do zip no Object Storage. A da FRA ganhou o plano do bucket.

- **2026-12-01 (4):** o `pos-instalacao.sql` da primeira subida mostrou os archives em `$ORACLE_HOME/dbs`, dentro do contêiner. Na `vm-dev`, a FRA foi criada em `/opt/oracle/oradata/fra` com 10 GB, e o primeiro archive caiu nela. A correção virou a seção 0b do script ([lição](../licoes/2026-12-01-archive-log-do-free-fica-dentro-do-conteiner.md)). A cópia do script que está na VM é a anterior e já foi usada. As demais saídas conferiram: `ARCHIVELOG`, `FORCE_LOGGING`, hora de Brasília, `AL32UTF8` e tetos.
- **2026-12-01 (3):** primeira subida do banco na `vm-dev`, com os arquivos em `/opt/dolomiti/compose/banco`. O banco foi criado do zero, como esperado, e ficou *healthy* em ~7 min. O archive log e o *force logging* foram ligados na criação, sem `ORA-`. Ocupação: 3,9 GB em `/opt/oracle/oradata`, 26 GB livres no `/` e 2,6 GiB de memória usados na VM.
- **2026-12-01 (2):** `ENABLE_ARCHIVELOG` conferido nos scripts da imagem `23.26.3.0`. Ele funciona e já é o padrão da imagem, assim como `ENABLE_FORCE_LOGGING`. Só vale na criação do banco e não define o destino dos archives. O `pos-instalacao.sql` passou a mostrar o destino, e a pendência do archive log virou "destino e limpeza".
- **2026-12-01:** imagens confirmadas para `arm64` na `vm-dev`, sem login no registro. Digests do pull: `database/free:23.26.3.0` `sha256:f988b0c04c4c386cd306a2a914c0d7a9702d83acc31b064a28ad8eb6278a8fba` e `database/ords:26.3.1` `sha256:42276611be6b7ebb0a5fdc33b3fca027334745c982bef8dffc80539edc6c8129`. Se um pull futuro trouxer outro digest com a mesma tag, a Oracle republicou a imagem.
- **2026-11-24:** criado. Imagens `database/free:23.26.3.0` e `database/ords:26.3.1`, as mesmas do uc-local-apex-dev (branch `26-4`, commit `22d7c7c`, de 2026-11-22).
