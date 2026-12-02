# Runbook — subir uma VM Ubuntu com Docker na OCI

- **Quando usar:** criar uma VM da Dolomiti na OCI, da rede até o banco no ar. A `vm-dev` foi a primeira vez. As VMs da produção (aplicação e banco, [ADR 0001](../decisoes/0001-producao-em-oracle-free-em-duas-vms.md)) repetem o procedimento com as diferenças marcadas como **Produção**. A seção 9 cobre a primeira subida do banco, e a seção 10, o APEX e o ORDS, ainda em execução.
- **Tempo estimado:** na `vm-dev`, a rede, a VM, o Docker e as imagens couberam num mesmo dia (2026-12-01). O upgrade da conta, feito uma vez só, levou menos de um dia para ser aprovado.
- **Pré-requisitos:**
  - conta Pay As You Go com orçamento (seção 0);
  - compartimento do ambiente: `dolomiti-dev` ou `dolomiti-prod`;
  - chave SSH ed25519 de quem vai acessar. Para criar: `ssh-keygen -t ed25519 -f ~/.ssh/dolomiti`. A privada nunca sai da máquina;
  - IP público de cada lugar de onde se vai acessar, conferido no dia com `curl -4 ifconfig.me`.
- **Última execução real:** 2026-12-01 (Tiago, `vm-dev`).

## Passos

Um passo por vez: conferir o resultado antes de seguir. IPs públicos, de pessoas ou da VM, não entram na KB ([ADR 0011](../decisoes/0011-nsg-por-vm-e-security-list-fechada.md)).

### 0. Uma vez por conta (feito)

1. **Upgrade para Pay As You Go** em *Billing & Cost Management* → *Upgrade and Manage Payment*. Usar um cartão de crédito da empresa com compra internacional, nunca pré-pago ([lição](../licoes/2026-09-16-conta-oci-paga-e-franquia-a1.md)). Até chegar o e-mail da Oracle, a página mostra *upgrade in progress*. A conta é a que o Tiago já tinha ([ADR 0012](../decisoes/0012-conta-oci-existente-do-tiago.md)). Feito em 2026-11-28.
2. **Orçamento** em *Billing & Cost Management* → *Budgets*, no compartimento raiz e com alvo na raiz: `orcamento-mensal`, R$ 400/mês. Alertas em gasto real de R$ 10 (absoluto), em gasto real de 75% e em previsão de 100%. Feito em 2026-12-01. O console grava acentos da descrição como entidade HTML (`&ccedil;`), então escrever a descrição sem acento.

### 1. Rede

1. **VCN** pelo assistente *Create VCN with Internet Connectivity*, que cria as subnets pública e privada, os gateways e as rotas.
   - Dev: `vcn-dev`, `10.1.0.0/16`, no `dolomiti-dev`. A subnet pública ficou com `10.1.1.0/24`.
   - **Produção:** `10.0.0.0/16` no `dolomiti-prod`. Anotar o CIDR de cada subnet, porque ele vai para o `.env` do compose e para as regras.
2. **NSG `nsg-<vm>`** na VCN, na aba *Security*, lista *Network security groups*. A console nova não tem mais o menu *Resources* na lateral. Criar uma regra de entrada por lugar em *Security rules* → *Add rules*, com estes valores:
   - *Stateless* desmarcado;
   - CIDR `<IP>/32`, TCP, *Source port range* vazio e destino `22`;
   - descrição dizendo de onde e, se o lugar for de uma pessoa só, de quem: `SSH escritorio`, `SSH casa do Tiago`.

   O IP vem de `curl -4 ifconfig.me`, rodado no lugar. Se o IP de um lugar mudar, editar a regra dele, não criar outra.

   Não criar regra de saída: a saída vem da security list.
   - **Produção:** as demais regras da tabela do [ADR 0011](../decisoes/0011-nsg-por-vm-e-security-list-fechada.md), com origem em outro NSG sempre que a origem for a outra VM. A VM banco não recebe a 22 da internet.
3. **Security lists** (a padrão, da subnet pública, e a da privada): apagar as regras de entrada TCP.
   - Na pública, a 22 vem aberta para `0.0.0.0/0`. Na privada, vem aberta para o CIDR da VCN.
   - Ficam as duas de ICMP e a de saída *All protocols*.
   - Se aparecer outra regra TCP ou UDP, parar e entender antes de apagar.
   - Depois de apagar, conferir que nenhuma regra ficou marcada na tela antes de sair.

### 2. Conferir a franquia (A1 grátis)

A A1 grátis é 2 OCPU / 12 GB e 200 GB de disco **no total da conta**. Uma instância parada conta na franquia ([lição](../licoes/2026-09-16-conta-oci-paga-e-franquia-a1.md)).

Na barra de busca do console → *Advanced resource query* (Resource Explorer). Cada consulta só roda ao clicar em **Search**:

```
query instance resources
query volume, bootvolume resources
query vcn resources
```

- As duas primeiras não podem trazer nada fora de *Terminated*, a não ser o que já se sabe que existe.
- A terceira é a prova de que a busca enxerga a conta: tem de mostrar a VCN. Sem isso, o vazio das outras não vale.
- **Produção:** E4 é paga, então a consulta serve para achar sobras que gerem custo, não para a franquia.

### 3. Criar a VM

*Compute* → *Instances* → compartimento → **Create instance**.

1. **Nome:** o nome da VM (`vm-dev`), no compartimento do ambiente.
2. **Shape primeiro:** *Change shape* → *Virtual machine*.
   - Dev: *Ampere* → `VM.Standard.A1.Flex`. Para mudar OCPU e memória, abrir o **triângulo ▸** da linha e colocar 2 OCPU e 12 GB. O `1 (80 max)` e o `6 (512 max)` da lista são o padrão e o máximo por instância, não limites da conta.
   - **Produção:** *AMD* → `VM.Standard.E4.Flex`, com 1 OCPU e 6 GB em cada VM ([ADR 0001](../decisoes/0001-producao-em-oracle-free-em-duas-vms.md)).
3. **Imagem:** *Change image* → *Ubuntu* → **Canonical Ubuntu 24.04**, a normal, com o build mais recente.
   - O build mostra só a data. A arquitetura segue o shape, e a imagem só aparece com `aarch64` no nome depois de criada.
   - Só as *Minimal* têm uma entrada `aarch64` separada na lista, então buscar "aarch64" não encontra a normal.
4. **Rede:**
   - VCN e subnet. Dev: a pública, com *Automatically assign public IPv4 address* ligado. **Produção:** a VM banco vai na privada, sem IP público.
   - IPv6 desligado. O aviso de que a VCN não tem IPv6 pode ser ignorado.
   - Em *Advanced options*, ligar *Use network security groups* e escolher o `nsg-<vm>`. O texto fala em "secondary VNIC", mas vale para a VNIC principal.
   - Hostname igual ao nome da VM.
5. **Chave SSH:** *Paste public keys*. No Mac, `pbcopy < ~/.ssh/dolomiti.pub`.
   - Um print copiado para a área de transferência apaga a chave, então colar antes de tirar print.
   - Alternativa: *Upload public key files* e, no seletor, Cmd+Shift+G com `~/.ssh/dolomiti.pub`.
   - Nunca usar *Generate a key pair for me*.
6. **Disco:** *Specify a custom boot volume size* com 50 GB e VPU 10. Deixar a criptografia no padrão.
7. **Revisão:** conferir o shape, OCPU e memória, a subnet, o IP público, o NSG, a chave `ssh-ed25519`, os 50 GB e o *Authorization header* ligado. Depois, **Create**.
   - Se der *Out of host capacity*, tentar mais tarde sem trocar o shape. São Paulo tem um único availability domain.

**Conferir:**
- a instância fica *Running* em 1 a 2 minutos;
- em *Details*, a imagem aparece como `Canonical-Ubuntu-24.04-aarch64-<build>` no dev, e o IP público aparece;
- em *Networking*, o NSG está na VNIC principal.

### 4. Primeiro acesso

Pelo Termius ou pelo terminal:

```bash
ssh -i ~/.ssh/dolomiti -o StrictHostKeyChecking=accept-new ubuntu@<IP público> \
  'uname -m; lsb_release -ds; nproc; free -h | head -2; df -h / | tail -1; timedatectl | grep "Time zone"'
```

Na `vm-dev`, a saída foi: `aarch64`, `Ubuntu 24.04.5 LTS`, `2` CPUs, `11Gi` de memória, 48 GB no `/` e fuso `Etc/UTC`. O fuso de Brasília vai no contêiner do banco ([lição](../licoes/2026-11-05-conteiner-oracle-vem-em-utc.md)), não na VM.

### 5. Atualizar o sistema

```bash
sudo apt-get update && sudo apt-get -y full-upgrade
[ -f /var/run/reboot-required ] && echo "PRECISA REINICIAR" || echo "sem reinicio"
```

- Se aparecer `Could not get lock /var/lib/dpkg/lock-frontend`, é o *unattended-upgrades* do primeiro boot. Esperar uns 5 minutos.
- Se pedir, rodar `sudo reboot`. Reiniciar pelo sistema é seguro; só *parar* a VM tem de ser pelo console ([lição](../licoes/2026-11-05-parar-a-vm-pelo-console.md)).

### 6. Firewall interno, antes do Docker (só na produção)

Ainda não foi executado na Dolomiti. O procedimento vem da ExpertBase ([lição](../licoes/2026-09-30-iptables-da-imagem-ubuntu-e-docker.md)).

- A imagem só aceita a 22 no `iptables`. Serviços que rodam **no host**, como o nginx da VM de aplicação nas portas 80, 443 e 3000, precisam de regra antes do `REJECT`.
- As portas publicadas pelo Docker não passam pela cadeia `INPUT`. É o caso da 1521 no IP privado e da 8181 em `127.0.0.1`.

```bash
sudo cp /etc/iptables/rules.v4 /etc/iptables/rules.v4.orig-AAAA-MM-DD
sudo iptables -I INPUT 5 -p tcp -m state --state NEW -m tcp --dport 443 -j ACCEPT
# uma linha por porta; origem restrita (-s <CIDR>) quando a origem for a outra VM
sudo netfilter-persistent save
sudo iptables -S INPUT
```

No dev, este passo é pulado: APEX, ORDS e a 1521 só são acessados por túnel SSH.

### 7. Docker

Pelo repositório oficial da Docker:

```bash
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker ubuntu
```

Sair e conectar de novo, porque o grupo `docker` só vale numa sessão nova. Depois, conferir:

```bash
docker version --format 'engine {{.Server.Version}} / {{.Server.Arch}}'
docker compose version
docker run --rm hello-world | grep "Hello from Docker" && docker image rm hello-world
```

**A partir daqui, nunca rodar `netfilter-persistent save`.** Mudança de firewall vai à mão em `/etc/iptables/rules.v4`.

### 8. Baixar as imagens do compose

As tags são as fixadas em [compose/](../compose/README.md):

```bash
docker pull container-registry.oracle.com/database/free:23.26.3.0
docker pull container-registry.oracle.com/database/ords:26.3.1
for i in container-registry.oracle.com/database/free:23.26.3.0 container-registry.oracle.com/database/ords:26.3.1; do
  docker image inspect --format "$i -> {{.Os}}/{{.Architecture}}" "$i"
done
df -h / | tail -1
```

- As duas imagens têm de vir como `linux/arm64` no dev e `linux/amd64` na produção.
- O digest do pull tem de bater com o anotado no changelog do [compose/README.md](../compose/README.md#changelog). Se for diferente com a mesma tag, a Oracle republicou a imagem: anotar e ler as notas antes de usar.
- O registro não pede login.
- **Produção:** a imagem do banco só é necessária na VM banco, e a do ORDS só na VM de aplicação.

### 9. Primeira subida do banco

O resumo e o porquê de cada item ficam no [compose/README.md](../compose/README.md#primeira-subida). Aqui está o passo a passo executado na `vm-dev` em 2026-12-01. **Produção:** na VM banco.

1. **Pastas:**
   ```bash
   sudo mkdir -p /opt/oracle/oradata /opt/dolomiti/compose/banco
   sudo chown 54321:54321 /opt/oracle/oradata && sudo chmod 750 /opt/oracle/oradata
   sudo chown -R ubuntu:ubuntu /opt/dolomiti
   ```
   **Produção:** antes disso, montar o block volume em `/opt/oracle/oradata`.
2. **Arquivos:** copiar `compose.yml`, `pos-instalacao.sql` e `.env.example` de `compose/banco/` para `/opt/dolomiti/compose/banco` pelo SFTP do Termius. O `.env.example` é oculto, então é preciso ativar os arquivos ocultos no painel local. Conferir o `sha256sum` na VM contra o `shasum -a 256` da KB no Mac.
3. **`.env`**, com a senha gerada na própria VM. Ela nunca passa pelo chat:
   ```bash
   cd /opt/dolomiti/compose/banco && umask 077
   SENHA="Dv$(tr -dc 'A-Za-z0-9' </dev/urandom | head -c 20)9"
   cat > .env <<EOF
   ORACLE_PWD=${SENHA}
   IP_PRIVADO=<IP privado desta VM>
   IP_APLICACAO=<IP privado da VM de aplicação>
   EOF
   unset SENHA; chmod 600 .env
   docker compose config --quiet && echo "compose OK"
   ```
   No dev, os dois IPs são o privado da própria VM. Copiar a senha para o gerenciador de senhas com `grep ^ORACLE_PWD .env`.
4. **Subir:** `docker compose up -d` e `docker logs -f dolomiti-banco`, até `DATABASE IS READY TO USE!`.
   - Na A1, levou ~7 min até o *healthy*.
   - O log tem de mostrar a criação do zero, de 7% a 100%, e três `Database altered`: archive log, *force logging* e abertura.
   - Os horários do alert log têm de sair em `-03:00`.
5. **Pós-instalação**, uma vez só:
   ```bash
   docker exec -i dolomiti-banco sqlplus -s / as sysdba < pos-instalacao.sql; echo "saida: $?"
   ```
   Conferir: `ARCHIVELOG` e `FORCE_LOGGING` `YES`; destino `USE_DB_RECOVERY_FILE_DEST`, com a FRA em `/opt/oracle/oradata/fra` e pelo menos 1 arquivo; hora de Brasília; `AL32UTF8`; só SYSTEM e SYSAUX sem teto; `saida: 0`. Se a saída não for 0, não rodar de novo: o script cria tablespaces.

Na `vm-dev`, ficaram 3,9 GB em `oradata` e 2,6 GiB de memória usados. Na primeira execução, a FRA foi criada à mão, porque o script ainda só mostrava o destino ([lição](../licoes/2026-12-01-archive-log-do-free-fica-dentro-do-conteiner.md)).

### 10. APEX e ORDS (em execução)

O resumo fica nos itens 5 a 8 do [compose/README.md](../compose/README.md#primeira-subida), e a versão, no [ADR 0013](../decisoes/0013-apex-26-2.md). Aqui está o passo a passo executado na `vm-dev` em 2026-12-01.

**Produção:**
- o zip e a instalação do APEX ficam na VM banco;
- o ORDS e a pasta `images/` ficam na VM de aplicação.

1. **Zip do APEX:**
   ```bash
   mkdir -p /opt/dolomiti/apex && cd /opt/dolomiti/apex
   curl -fL -o apex_26.2.zip https://download.oracle.com/otn_software/apex/apex_26.2.zip
   ls -l apex_26.2.zip; md5sum apex_26.2.zip; sha256sum apex_26.2.zip
   ```
   - Conferir o tamanho e os hashes contra o changelog do [compose/README.md](../compose/README.md#changelog).
   - Conferir o SHA256 também contra a [página de downloads do APEX](https://www.oracle.com/br/tools/downloads/apex-downloads.html), aberta no navegador. A página recusa leitura automática.
   - Na A1, o download levou 3 s.
2. **Memória do banco**, só leitura:
   ```bash
   docker exec -i dolomiti-banco sqlplus -s / as sysdba <<'EOF'
   column name format a25
   column display_value format a15
   select name, display_value from v$parameter
    where name in ('sga_target','sga_max_size','pga_aggregate_target',
                   'pga_aggregate_limit','memory_target','workarea_size_policy')
    order by name;
   EOF
   ```
   - O APEX 26.2 pede `sga_target` de pelo menos 1200M, `pga_aggregate_target` de pelo menos 300M e `workarea_size_policy` `AUTO`.
   - A imagem `23.26.3.0` já vem com 1536M, 512M e `AUTO`, o que soma os 2 GB do Free.

Próximo trecho, a escrever na execução: subir o ORDS, instalar o APEX e configurar o ORDS.

## Verificação

| O quê | Esperado |
|---|---|
| Instância | *Running*, com shape, OCPU e memória certos, e o NSG na VNIC |
| SSH | Entra só com a chave e só dos IPs do NSG |
| Security lists | Só ICMP na entrada |
| Docker | `docker version` sem `sudo`, com a arquitetura certa |
| Imagens | As duas com a tag e a arquitetura certas; disco livre anotado na tabela da análise |

## Se der errado

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| *Out of host capacity* ao criar a A1 | Falta máquina A1 em São Paulo | Tentar mais tarde, sem trocar o shape. Se persistir, ver o plano B do [ADR 0003](../decisoes/0003-dev-em-a1-com-o-compose-da-producao.md) |
| SSH dá *timeout* | O IP de quem acessa mudou, o NSG não está na VNIC ou a regra está errada | Conferir `curl -4 ifconfig.me` contra o NSG e a aba *Networking* da instância |
| `Permission denied (publickey)` | Chave ou usuário errado | Usar o usuário `ubuntu` e `-i ~/.ssh/dolomiti`; conferir a chave colada na criação |
| `docker: permission denied` | A sessão é anterior ao `usermod` | Sair e conectar de novo |
| `no matching manifest for linux/arm64/v8` | A tag não tem versão para ARM | Não forçar a plataforma; decidir o plano B do ADR 0003 |
| `unauthorized` no pull | O registro passou a pedir login | `docker login container-registry.oracle.com` com o token da conta Oracle, digitado no prompt e nunca salvo em arquivo da KB |
| Disco enchendo | Imagens, archive log e auditoria | Aumentar o boot volume pelo console. A franquia de disco é de 200 GB no total da conta, dividida com a produção |

## Histórico de ajustes

- 2026-12-01 (4): entrou a seção 10, APEX e ORDS, com o zip do APEX 26.2 e a conferência de memória.
- 2026-12-01 (3): o caminho do NSG na console nova ficou mais claro, porque a lista fica dentro da aba *Security* da VCN. Entraram a regra de um segundo lugar (a casa do Tiago) e a orientação de editar a regra quando o IP mudar.
- 2026-12-01 (2): entrou a seção 9, primeira subida do banco, executada na `vm-dev`. A FRA foi criada à mão e depois levada para o `pos-instalacao.sql`.
- 2026-12-01: runbook criado a partir da montagem da `vm-dev` ([análise, §6](../analise-producao-oci-vm-docker.md#montagem-da-vm-de-desenvolvimento-andamento)). Entraram as descobertas desta execução: a conferência da franquia pelo Resource Explorer, o ▸ para ajustar OCPU e memória, a imagem cujo build não mostra a arquitetura, a chave apagada da área de transferência pelos prints, a descrição do orçamento sem acento e a confirmação das imagens `arm64`. A seção 6 vem da ExpertBase e ainda não foi executada na Dolomiti.
