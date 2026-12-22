# Rede Neutra

ERP web para cadastro e provisionamento de ONTs/ONUs em uma rede neutra. Interface em português, Django 5.2 e Docker, com cadastros em SQLite e histórico de inventário em PostgreSQL.

## O que funciona

- Login, usuários de consulta e operadores (`is_staff`); superusuários gerenciam contas em `/admin/`.
- Cadastro e edição de provedores, VLANs, CTOs, OLTs e ONTs/ONUs.
- Descrição automática `provedor - cliente`, por exemplo, `acert - adriano`.
- VLAN exclusiva por número nesta rede, vinculada a um provedor. VLANs compartilhadas ou reutilizadas por domínio não fazem parte deste MVP.
- Reserva exclusiva de porta na CTO, ONT ID por PON e service-port por OLT; validação da capacidade da CTO e do provedor da VLAN.
- Plano de provisionamento, confirmação pelo operador, execução e histórico com usuário/data/resultado.
- Busca de ONTs não provisionadas por OLT, usando `display ont autofind all` no adaptador Huawei, com seleção da ONT e preenchimento de serial e PON.
- Teste de comunicação por OLT e na tela de busca, com diagnóstico de chave SSH, rede, autenticação, CLI e firmware, e histórico por operador.
- Perfis de provisionamento por provedor/OLT com VLAN de serviço, VLAN do cliente, line profile, service profile e GEM port. Os parâmetros são copiados para o cadastro da ONU e preservados após edições do perfil.
- Consulta pontual de TX/RX **na ONU**, em dBm, com data da leitura. O estado “Provisionada” indica sucesso do cadastro na integração, e não monitoração online/offline.
- Relatórios com filtros por descrição/serial, provedor, situação, VLAN, CTO e OLT, e exportação CSV compatível com Excel. Leituras simuladas são identificadas na tela e no CSV.
- Coleta diária e manual do inventário das OLTs Huawei, com histórico em PostgreSQL, contagem por provedor no painel e exportação XLSX.
- Simulação de todo o fluxo sem conexão com equipamentos; adaptadores separados por fabricante.

## Iniciar com Docker

Use Docker Engine com Compose 2.33.1 ou posterior e Python 3.12 para gerar a configuração inicial.

```sh
cd /workspace/rede-neutra
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python scripts/init_env.py
docker compose up -d --build
docker compose exec web python manage.py createsuperuser
```

A aplicação escuta na porta **8000**, publicada somente na interface local da máquina. O container executa migrações e coleta os arquivos estáticos antes de iniciar o Gunicorn como usuário sem privilégios. O healthcheck verifica `/health/` e o acesso ao banco. Ajuste `ERP_PORT` se a porta já estiver ocupada.

Os cadastros ficam no volume `erp_data` e o histórico de inventário no volume `inventory_data`. O Compose conecta o PostgreSQL ao ERP por uma rede privada. Inclua os dois volumes e o `.env` no backup da aplicação.

Em uma instalação existente, rode novamente `scripts/init_env.py` antes de `docker compose up -d --build`. O script preenche a senha de inventário e conserva os valores já salvos.

Se o build Docker não consegue resolver os registries, mas o host tem acesso ao PyPI, use o build sem rede abaixo em um host Linux com Python 3.12 e a mesma arquitetura da imagem. O download mantém TLS e a verificação de integridade do PyPI; o build instala os mesmos pacotes fixados sem consultar a rede. Os wheels são locais e não entram no Git.

```sh
.venv/bin/pip download --only-binary=:all: -r requirements.txt -d .wheelhouse
docker compose -f compose.yaml -f compose.offline.yaml build
docker compose up -d --no-build
```

Nesta máquina de nuvem, o diretório padrão de configuração do Docker é somente leitura. Se necessário, use `mkdir -p /tmp/rede-neutra-docker` e prefixe os comandos Docker com `DOCKER_CONFIG=/tmp/rede-neutra-docker`.

Para uma demonstração **em base vazia**, sem acessar OLTs:

```sh
docker compose exec web python manage.py seed_demo
```

O comando cria as ONUs ainda não provisionadas; selecione `acert - adriano`, confira o plano, simule o provisionamento e clique em **Atualizar TX/RX**. A senha do administrador é a definida em `createsuperuser`.

## Desenvolvimento sem Docker

```sh
cd /workspace/rede-neutra
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python scripts/init_env.py
.venv/bin/python manage.py migrate --noinput
.venv/bin/python manage.py migrate --database inventory --noinput
.venv/bin/python manage.py collectstatic --noinput
.venv/bin/python manage.py createsuperuser
.venv/bin/python manage.py seed_demo  # opcional, somente base vazia
.venv/bin/gunicorn config.wsgi:application --bind 0.0.0.0:8000 --workers 2 --threads 4 --timeout 180
```

`init_env.py` gera chaves exclusivas e preenche os campos ausentes ou vazios do `.env`. Guarde `DJANGO_SECRET_KEY`, `OLT_CREDENTIAL_KEY`, `INVENTORY_DB_PASSWORD` e os backups em local seguro. Em desenvolvimento, o banco de inventário local usa SQLite. Para rodar o coletor fora do Docker, configure `INVENTORY_DB_HOST`, `INVENTORY_DB_PASSWORD` e, se necessário, `INVENTORY_DB_NAME`, `INVENTORY_DB_USER` e `INVENTORY_DB_PORT`, aplique a migração desse banco e execute `python manage.py inventory_worker`.

Em cada tarefa na nuvem use o checkout existente: o ambiente já é isolado, não é necessário criar worktrees.

## Huawei: alvos informados

| Modelo | Firmware esperado | Integração |
| --- | --- | --- |
| MA5800-X7 | MA5800V100R022C11 | SSH ou Telnet experimental |
| MA5683T | MA5600V800R017C10 | SSH ou Telnet experimental |
| ZTE, FiberHome, outros | A definir | Simulação; adaptador físico ainda não implementado |

O adaptador Huawei consulta `display ont autofind all`, gera `ont add` por SN/OMCI e `service-port` com tradução de VLAN e consulta `display ont optical-info`. O perfil permite definir a VLAN do cliente; em branco, usa a mesma VLAN de serviço. Cada perfil utiliza um GEM port. **VLAN, line profile, service profile e mapeamento GEM devem já existir na OLT.** Cadastrar VLAN ou perfil no ERP não os cria no equipamento. Configuração WAN, PPPoE, portas Ethernet, TR-069 e perfis de bridge/router não são configurados neste MVP.

### Buscar e provisionar uma ONT

1. Em **Perfis de provisionamento**, selecione o provedor, a OLT e a VLAN de serviço. As VLANs com a mesma descrição no mesmo provedor aparecem como uma opção de grupo. Preencha os IDs de line/service profile, o GEM e, opcionalmente, a VLAN do cliente. Também é possível cadastrar manualmente uma ONU sem perfil, usando os padrões da OLT.
2. Em **ONTs e ONUs**, clique em **Buscar ONTs não provisionadas**, selecione a OLT e execute a busca. Em SSH, a consulta Huawei usa `enable`, `config` e `display ont autofind all`. Em simulação, aparecem três ONTs fictícias, identificadas como demonstrativas.
3. Clique em **Provisionar** na ONT desejada. O serial e a PON serão preenchidos a partir da consulta; a seleção é válida por 15 minutos e vinculada ao operador. Se já houver um cadastro pendente do mesmo serial, o sistema permite continuar esse cadastro em vez de duplicá-lo.
4. Selecione o perfil para preencher provedor e OLT. Se ele usar um grupo, selecione o número da VLAN de serviço no cadastro da ONU. Informe cliente e CTO/porta e reserve ONT ID e service-port livres. As sugestões de IDs consideram **somente o inventário local** e não garantem disponibilidade física na OLT.
5. Clique em **Salvar e revisar provisionamento**, confira o plano e confirme o envio. Para ONTs vindas da busca, o adaptador Huawei consulta novamente o autofind antes de `ont add`; se o serial não estiver na mesma PON, nenhum comando de alteração será enviado.

Buscas exigem usuário operador e proteção CSRF. O histórico guarda OLT, usuário, data, quantidade e resultado, sem armazenar a resposta bruta da CLI, LOID ou senha das ONTs. O parser suporta registros Huawei com `F/S/P`, `Ont SN`, `Ont VendorID` e `Ont EquipmentID`, variações de espaços, rótulos SN (HEX/ASCII) e códigos de cor do terminal; formatos desconhecidos geram erro de interpretação em vez de um resultado vazio incorreto. A paginação dividida entre pacotes SSH é tratada. A homologação dos retornos do firmware real continua necessária.

A tela informa a quantidade retornada pela OLT, a quantidade disponível para continuar e quantas ONTs exigem conferência. Uma ONU marcada como provisionada no ERP permanece visível se a OLT ainda a retorna no autofind, com aviso e acesso para conferir o cadastro; um novo envio automático é bloqueado. A lista só fica vazia quando a consulta interpretada da OLT realmente não contém ONTs. Erros de permissão da CLI geram falha explícita. A busca textual do inventário reconhece seriais Huawei nos formatos ASCII, ASCII com hífen e hexadecimal.

### Consultar ONTs provisionadas por provedor

Em **Relatórios → Inventário de ONTs por VLAN**, selecione o provedor e clique em **Baixar último XLSX**. O arquivo usa a última coleta em que todas as VLANs daquele provedor foram lidas. O nome e a aba **Consultas** indicam a data da coleta. O histórico oferece os arquivos anteriores e identifica as tentativas parciais e as falhas.

O coletor executa diariamente a partir das **03h no horário de Recife**. Operadores podem solicitar uma execução em **Coletar agora** e acompanhar o resultado no histórico. Cada execução reúne as VLANs vinculadas por perfis ou cadastros de ONU, consulta cada OLT Huawei por SSH ou Telnet e grava os resultados em PostgreSQL. O XLSX é gerado a partir dos dados armazenados.

O XLSX identifica o serial GPON de `sn-auth`, o MAC de autenticação de `mac-auth`, quando configurado, e os MACs associados aos service-ports, que podem pertencer a equipamentos conectados à ONT. No painel **Visão geral**, a contagem do inventário considera uma vez cada posição PON/ONT por OLT, mesmo quando ela aparece em várias VLANs do mesmo provedor. A coluna de provisionamento no ERP usa o estado dos cadastros locais.

### Testar a comunicação com a OLT

Em **OLTs**, clique em **Testar comunicação** na linha do equipamento; o mesmo acesso está na edição de uma OLT já salva. Confirme os dados salvos e execute o teste. Na tela de descoberta também é possível selecionar uma OLT e clicar em **Testar comunicação**, antes da busca.

O teste abre a conexão na porta configurada, autentica, recebe o prompt e executa `display version` para conferir o firmware. Em SSH, também valida a chave em `known_hosts`. O resultado mostra a etapa que falhou, o tempo decorrido e a data. O histórico armazena destino e responsável, sem senha ou transcrição bruta da sessão.

Testes, autofind, inventário e leituras ópticas são consultas e funcionam com `ENABLE_LIVE_OLT=0`. O envio de provisionamento continua bloqueado até `ENABLE_LIVE_OLT=1`. A integração física exige modelo/firmware suportados e credenciais válidas. No modo simulação, o resultado é demonstrativo. Chaves SSH desconhecidas ou alteradas são recusadas. Para portas SSH diferentes de 22, a entrada em `known_hosts` deve usar `[host]:porta`.

Para Telnet, selecione **Telnet • Huawei (experimental)** na edição da OLT, confira a porta Telnet (23 por padrão) e salve as credenciais da conta de gerenciamento. O serviço Telnet da OLT deve estar acessível pela rede de gerenciamento. Como o protocolo transmite credenciais sem criptografia, use uma rede de gerenciamento isolada ou uma VPN.

Os perfis funcionam como modelos de parâmetros no ERP. Alterações futuras de nome ou IDs do perfil não modificam o conjunto já copiado para uma ONU cadastrada; para mudar os parâmetros de um cadastro ainda não provisionado, selecione outro perfil. Não é permitido trocar provedor, OLT ou VLAN de um perfil em uso. Desativar um perfil impede sua seleção em novos cadastros.

O firmware é comparado com `display version` antes de enviar comandos. A compatibilidade da CLI depende do hardware, do patch de firmware, dos perfis e das permissões da conta. Os testes automatizados usam respostas simuladas.

Para homologar SSH em laboratório:

1. Cadastre uma OLT em simulação e confira a topologia e os IDs. Use outro cadastro para a conexão física. Uma OLT com ONUs provisionadas pode alternar entre SSH e Telnet no mesmo endereço de gerenciamento.
2. Garanta que a máquina/container alcança o endereço de gerenciamento. Libere apenas o destino necessário nas configurações de rede do ambiente. Uma VPN deve ser configurada pelo ambiente, sem cliente VPN dentro do container.
3. Cadastre o modelo e o firmware exatos, usuário dedicado, senha, perfis existentes e GEM port. A senha é criptografada no banco com Fernet; não é exibida novamente. A rotação da chave exige recadastrar as senhas ou fazer migração própria.
4. Instale em `data/known_hosts` (ou `OLT_KNOWN_HOSTS`) a chave SSH da OLT, conferindo a impressão digital por um canal confiável com o administrador. Em Docker o arquivo deve estar dentro do volume `/app/data`, legível pelo UID 10001. Chaves desconhecidas ou alteradas são recusadas. Não use aceitação automática nem habilite algoritmos legados sem avaliação específica.
5. Configure a OLT como SSH e use **Testar comunicação** e **Buscar ONTs não provisionadas** para validar as consultas. O padrão `ENABLE_LIVE_OLT=0` mantém o envio de provisionamento bloqueado. **Depois de revisar a CLI e homologar os perfis**, defina `ENABLE_LIVE_OLT=1` no `.env` e recrie o container: `docker compose up -d --force-recreate`.
6. Reserve uma porta CTO, posição GPON/ONT e service-port livres, confira o plano e teste com uma ONU de laboratório. Confirme na CLI a configuração e a leitura óptica. Não forneça senhas no chat nem no repositório.

O ERP não executa `save`, reboot, exclusão remota ou rollback automático. Siga a política operacional da rede para persistir a configuração da OLT. Uma falha após `ont add` pode deixar configuração parcial; o ERP bloqueia o reenvio e marca **Conferir na OLT**. Uma interrupção do processo também pode deixar **Em provisionamento**; confira o estado antes de reconciliar. Não repita comandos manualmente sem verificar a OLT.

Após conferência manual, um administrador com acesso ao terminal pode reconciliar o estado, registrando o motivo:

```sh
docker compose exec web python manage.py reconcile_onu HWTC00000001 \
  --state active --verified-on-olt \
  --reason 'ONT e service-port confirmados na CLI pelo operador responsável'
```

Use `--state draft` apenas quando confirmar que **não há** cadastro nem configuração parcial na OLT. Pare/aguarde qualquer operação em andamento antes de reconciliar. O comando não altera o equipamento. Para adicionar fabricantes, implemente `discover`, `plan`, `provision` e `optics` em `network/adapters.py`, registre o adaptador e crie testes com transcrições reais sanitizadas.

## Validação

```sh
.venv/bin/python manage.py check
.venv/bin/python manage.py makemigrations --check --dry-run
.venv/bin/python manage.py test --verbosity 2
docker compose config --quiet
docker compose exec web python manage.py test
```

Os testes exercitam restrições de cadastro, permissões, CSRF, fluxo completo de simulação, CSV, criptografia, geração de CLI Huawei, parser óptico, falhas parciais, bloqueio de reenvio e reconciliação. A homologação física fica separada desses testes.

## Publicação e operação

### Diagnosticar Server Error (500)

A página 500 oculta detalhes internos. O traceback fica no terminal ou em `docker compose logs`, inclusive com `DJANGO_DEBUG=0`; mantenha essa configuração em produção. Para coletar o erro no Docker:

```sh
docker compose ps
docker compose logs --tail=100 web
```

Recarregue a página que falhou e consulte os logs novamente. Não compartilhe `.env`, senhas ou chaves. O healthcheck verifica banco e processo, mas uma rota específica ainda pode falhar; o log identifica a causa.

Se **todas as rotas**, inclusive `/health/`, retornam 500 apesar de migrações e coleta de estáticos concluídas, verifique se `DJANGO_SECRET_KEY` está vazia. Versões anteriores do gerador não preenchiam uma cópia existente de `.env.example`. Confira apenas a presença, sem imprimir a chave:

```sh
docker compose exec -T web python -c "import os; print('DJANGO_SECRET_KEY:', 'definida' if os.getenv('DJANGO_SECRET_KEY', '').strip() else 'VAZIA')"
```

Para reparar as chaves ausentes/vazias e carregar a configuração atualizada:

```sh
git pull --ff-only
.venv/bin/python scripts/init_env.py
docker compose up -d --build --force-recreate
```

Em Windows, use `.venv\Scripts\python.exe scripts/init_env.py`. O comando de reparo preserva chaves já preenchidas, configurações existentes e o banco. Recriar o container é necessário: `docker compose restart` sozinho não recarrega o `.env`. Sem uma chave válida, a versão atual interrompe a inicialização com uma mensagem clara em vez de aceitar requisições que falharão.

Em Linux, caso não tenha o ambiente virtual no host, use a imagem já instalada para executar o gerador atualizado, com o usuário dono do projeto:

```sh
git pull --ff-only
docker compose run --rm --no-deps --user "$(id -u):$(id -g)" --volume "$PWD:/app" web python scripts/init_env.py
docker compose up -d --build --force-recreate
```

Se o log indicar `no such table`, verifique as migrações **na mesma instalação e no mesmo banco usado pelo servidor**:

```sh
docker compose exec web python manage.py migrate --noinput
```

Se indicar `Missing staticfiles manifest entry`, execute:

```sh
docker compose exec web python manage.py collectstatic --noinput
docker compose restart web
```

Sem Docker, pare o servidor, execute os comandos correspondentes com o Python do ambiente virtual e reinicie o servidor. Em Linux/macOS, use `.venv/bin/python manage.py ...`; em Windows, `.venv\Scripts\python.exe manage.py ...`. Não apague o banco ou o volume para investigar um erro 500. Outros erros exigem diagnóstico pelo traceback.

### Publicação

Para acesso externo, coloque um proxy com HTTPS à frente da aplicação, ajuste `DJANGO_ALLOWED_HOSTS` e `CSRF_TRUSTED_ORIGINS` para o domínio exato e defina `COOKIE_SECURE=1`. A configuração padrão é local e mantém `DJANGO_DEBUG=0`. A aplicação não assume cabeçalhos de proxy confiáveis; configure essa relação explicitamente na sua infraestrutura.

Crie usuários de consulta sem `is_staff`; operadores possuem `is_staff`; apenas superusuários devem administrar contas. Os operadores desta versão têm acesso à rede inteira. Isolamento de acesso por provedor, faturamento, SNMP, coleta periódica, descoberta agendada, desprovisionamento e suporte físico a outros fabricantes ficam para próximas etapas.

Faça backup consistente de SQLite (API de backup ou serviço parado), do arquivo de chaves e de `known_hosts`, protegendo esses materiais. Nunca copie um banco em escrita sem garantir consistência. As chaves de configuração e as senhas não fazem parte dos arquivos distribuídos no repositório.

## Manutenção e governança

Adriano de Lima Alves (@adrianoMe98) — desenvolvedor responsável pelas contribuições próprias e mantenedor deste repositório. Desenvolvimento assistido por IA, sob supervisão humana. Os direitos e créditos de terceiros são preservados.

Consulte [instruções de desenvolvimento](AGENTS.md), [conformidade](COMPLIANCE.md), [segurança](SECURITY.md), [requisitos de privacidade](PRIVACY.md) e [contribuição](CONTRIBUTING.md). Essas políticas orientam o desenvolvimento; não constituem garantia ou certificação de conformidade legal.
