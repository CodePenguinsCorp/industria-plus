# Industria Plus

Helpdesk para organizar a manutenção preventiva e corretiva de equipamentos industriais. O sistema
usa Angular no frontend, Spring Boot no backend e MySQL, com execução local e implantação
conteinerizadas por Docker Compose.

## Versão final e instalação

A branch `main` é a referência da entrega final. Ela reúne login e permissões, histórico de
serviços e peças, MTBF com horas reais, preventivas automáticas e correções de concorrência e
revogação de sessões. A validação da entrega está registrada em
[validação final](docs/qualidade/validacao-entrega-final.md).

Para obter a versão publicada:

```shell
git clone --branch main https://github.com/CodePenguinsCorp/industria-plus.git
cd industria-plus
```

Em uma cópia existente, selecione `main` e execute `git pull --ff-only` antes de reconstruir as
imagens. Trocar a branch sozinha não atualiza containers que já estão rodando.

## Login, perfis e histórico

Esta versão adiciona autenticação por sessão, perfis Administrador/Gestor/Técnico, detalhes do equipamento e registro de serviços/peças. Técnicos são usuários com o perfil Técnico, vinculados a um gestor, e todo acesso cadastrado pelo administrador recebe uma senha provisória que deve ser trocada no primeiro login. Consulte [ATUALIZACAO.md](ATUALIZACAO.md) antes de atualizar uma instalação existente e para configurar o primeiro administrador.

## Equipe

Grupo: `Code Penguins`

- Matheus Büsemayer: Product Owner (PO) e Engenheiro de Requisitos
- Lucas Mönich Nunes: Quality Assurance (QA) e DevOps
- André Schultz: Desenvolvedor Frontend
- José Henrique Brühmüller: Desenvolvedor Backend

## Escopo do produto

A aplicação oferece cadastro e consulta de setores, equipamentos e técnicos, abertura de chamados
preventivos ou corretivos, filtros por status e urgência, atribuição e reatribuição de técnicos e o
acompanhamento do chamado até o encerramento.

Regra de negócio crítica: um técnico não pode ter mais de dois chamados com urgência `Alta`
abertos ao mesmo tempo. A validação é transacional no backend e protege atribuições concorrentes.

As funcionalidades incluem histórico de troca de peças por máquina, cálculo de MTBF e
agendamento automático de manutenções preventivas.

## Stack

- Frontend: Angular 21, servido por Nginx na imagem Docker
- Backend: Java 17 com Spring Boot 3.5
- Banco de dados: MySQL 8.4
- Persistência: Spring Data JPA e Flyway
- Infraestrutura: Docker Compose para desenvolvimento e produção
- Qualidade: testes Maven/Vitest, Prettier e `.editorconfig`

## Estrutura principal

- `frontend/`: aplicação Angular e configuração do Nginx
- `backend/`: API Spring Boot e migrations Flyway
- `docs/`: produto, governança, qualidade e arquitetura
- `compose.yaml`: stack local, construída a partir do código-fonte
- `compose.prod.yaml`: stack de produção, baseada em imagens publicadas
- `run-local.ps1` e `stop-local.ps1`: controle da stack local no Windows
- `scripts/init-prod-env.*`: criação segura do ambiente de produção
- `scripts/deploy-prod.*`: atualização e subida da stack de produção

## Pré-requisitos

Para a execução recomendada, instale Docker Desktop (Windows/macOS) ou Docker Engine com o
plugin Compose (Linux). Para desenvolvimento sem containers também são necessários Java 17,
Maven 3.9+, Node.js 22 e npm 10.

## Execução local com Docker

Com Docker Desktop aberto, crie o arquivo de configuração na raiz do repositório.

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Linux/macOS:

```shell
cp .env.example .env
```

Edite `.env` antes de iniciar e configure:

- `INITIAL_ADMIN_EMAIL`: e-mail do primeiro administrador; o modelo usa `admin@industria.local`.
- `INITIAL_ADMIN_PASSWORD`: senha exclusiva de pelo menos 12 caracteres e no máximo 72 bytes.
- `MYSQL_PASSWORD` e `MYSQL_ROOT_PASSWORD`: senhas do banco local.

Não existe senha administrativa padrão no repositório. As credenciais e os dados de outra
instalação não acompanham o clone. O primeiro administrador é criado quando ainda não existe
perfil Administrador, inclusive em uma base com técnicos migrados. Depois disso, modificar as
variáveis iniciais não redefine a conta existente.

Construa as imagens e inicie os serviços; este comando funciona nos três sistemas:

```shell
docker compose up --build -d
docker compose ps
```

Abra `http://localhost:4202` e entre com o e-mail e a senha definidos em `.env`. O build pode demorar
enquanto Maven, npm e Docker baixam dependências. Para acompanhar a inicialização e diagnosticar
falhas:

```shell
docker compose logs --tail=100 backend mysql
```

No Windows, `./run-local.ps1 -Build` executa a mesma rotina com os atalhos descritos abaixo.
Em uma atualização do código, reconstrua as imagens:

```shell
git switch main
git pull --ff-only
docker compose up --build -d
```

Endereços padrão:

- aplicação: `http://localhost:4202`
- backend: `http://localhost:8082`
- API: `http://localhost:8082/api`
- health check: `http://localhost:8082/api/health`
- MySQL: `127.0.0.1:3308`

Os valores podem ser alterados no `.env`. Esse arquivo é local e não deve ser commitado.
Se uma porta estiver ocupada, ajuste `FRONTEND_PORT`, `BACKEND_PORT` ou `MYSQL_PORT`. Os dados
persistem no volume MySQL; atualizar o código não exige apagá-lo. Instalações existentes devem
seguir também [ATUALIZACAO.md](ATUALIZACAO.md).

### Controle dos serviços

```powershell
# Reconstrói e sobe toda a aplicação
.\run-local.ps1 -Build

# Sobe somente o banco para desenvolvimento manual
.\run-local.ps1 -DatabaseOnly

# Sobe somente o backend (e sua dependência de banco)
.\run-local.ps1 -BackendOnly

# Sobe o frontend e as dependências exigidas pelo Compose
.\run-local.ps1 -FrontendOnly

# Para toda a stack
.\stop-local.ps1

# Para toda a stack e apaga os dados locais do MySQL
.\stop-local.ps1 -RemoveVolumes
```

`-RemoveVolumes` elimina o volume do banco e deve ser usado somente quando a perda dos dados
locais for intencional.

## Dockerização do banco

O serviço `mysql` está definido tanto no ambiente local quanto no de produção com:

- imagem oficial `mysql:8.4`;
- volume nomeado `mysql_data`, que preserva os dados entre reinícios;
- health check com `mysqladmin ping`;
- backend aguardando o banco ficar saudável antes de iniciar;
- banco, usuário e senhas recebidos por variáveis de ambiente;
- migrations Flyway executadas pelo backend ao conectar.

No ambiente local, a porta do MySQL é publicada como `3308` por padrão para permitir ferramentas
externas e a execução manual do backend. Em produção, o banco não publica porta no host: somente o
backend consegue acessá-lo pela rede interna do Compose, usando o hostname `mysql` e a porta
`3306`.

As variáveis `MYSQL_*` inicializam uma instalação nova. Se o volume `mysql_data` já existir, trocar
as senhas no arquivo de ambiente não recria automaticamente usuários nem altera suas credenciais.

Para verificar o estado e os logs do banco local:

```powershell
docker compose ps mysql
docker compose logs -f mysql
docker compose exec mysql mysqladmin ping -h 127.0.0.1 -uroot -p
```

## Implantação em produção

O acesso público deve usar HTTPS, com terminação TLS no proxy reverso ou balanceador à frente
do Nginx. A porta 80 abaixo representa o tráfego interno após essa terminação. O cookie de sessão
de produção usa `SESSION_COOKIE_SECURE=true`; o login pelo endereço HTTP direto não mantém a
sessão. Para desenvolvimento por HTTP, use o ambiente local descrito acima.

A topologia de produção expõe apenas o Nginx do frontend. Requisições para `/api` são encaminhadas
internamente ao backend, e o backend acessa o MySQL pela rede privada do Compose:

```text
Navegador -> frontend/Nginx :80 -> backend :8080 -> mysql :3306 -> volume mysql_data
```

### 1. Publique as imagens

Construa e publique as imagens do backend e do frontend em um registry acessível pelo servidor,
como GHCR, Docker Hub ou um registry privado:

```powershell
docker build -t ghcr.io/organizacao/industria-plus/backend:1.0.0 .\backend
docker build -t ghcr.io/organizacao/industria-plus/frontend:1.0.0 .\frontend
docker push ghcr.io/organizacao/industria-plus/backend:1.0.0
docker push ghcr.io/organizacao/industria-plus/frontend:1.0.0
```

Se o registry for privado, execute `docker login` no servidor antes do deploy.

### 2. Gere o ambiente de produção

No servidor, após clonar o repositório, gere `.env.prod` com senhas aleatórias e informe as imagens
publicadas:

```powershell
.\scripts\init-prod-env.ps1 `
  -BackendImage "ghcr.io/organizacao/industria-plus/backend:1.0.0" `
  -FrontendImage "ghcr.io/organizacao/industria-plus/frontend:1.0.0"
```

No Linux:

```sh
BACKEND_IMAGE=ghcr.io/organizacao/industria-plus/backend:1.0.0 \
FRONTEND_IMAGE=ghcr.io/organizacao/industria-plus/frontend:1.0.0 \
sh ./scripts/init-prod-env.sh
```

O arquivo `.env.prod` é ignorado pelo Git. Guarde uma cópia segura das credenciais. Para revisar o
formato sem valores reais, consulte `.env.prod.example`.

### 3. Faça o deploy

```powershell
.\scripts\deploy-prod.ps1
```

Ou, no Linux:

```sh
sh ./scripts/deploy-prod.sh
```

Os scripts validam os arquivos, baixam as imagens configuradas, atualizam os containers em segundo
plano e exibem o estado da stack. Para uma nova versão, altere `BACKEND_IMAGE` e `FRONTEND_IMAGE`
no `.env.prod` e execute novamente o mesmo comando.

Comandos operacionais úteis:

```powershell
docker compose --env-file .env.prod -f compose.prod.yaml ps
docker compose --env-file .env.prod -f compose.prod.yaml logs -f
docker compose --env-file .env.prod -f compose.prod.yaml down
```

Não use `down -v` em produção, pois esse parâmetro remove o volume persistente do MySQL.

## Execução manual para desenvolvimento

As datas do domínio usam `America/Sao_Paulo`. Fora dos containers, inicie a JVM com
`JAVA_TOOL_OPTIONS=-Duser.timezone=America/Sao_Paulo` para manter chamados, períodos do MTBF e
agendamentos no mesmo calendário local. Os containers já recebem esse fuso. Registros anteriores
não são reescritos automaticamente; confirme o fuso da instalação de origem ao importar históricos.

Use o `.env` já configurado na instalação e suba somente o banco:

```powershell
.\run-local.ps1 -DatabaseOnly
```

Em outro terminal, carregue as variáveis e execute o backend:

```powershell
Get-Content .\.env | ForEach-Object {
  if ($_ -and -not $_.StartsWith('#')) {
    $name, $value = $_.Split('=', 2)
    Set-Item -Path "Env:$name" -Value $value
  }
}

# O proxy do frontend aponta para a porta 8082 na execução manual.
$env:APP_PORT = '8082'
$env:DB_HOST = '127.0.0.1'
$env:DB_PORT = $env:MYSQL_PORT
$env:DB_NAME = $env:MYSQL_DATABASE
$env:DB_USER = $env:MYSQL_USER
$env:DB_PASSWORD = $env:MYSQL_PASSWORD
$env:JAVA_TOOL_OPTIONS = '-Duser.timezone=America/Sao_Paulo'

Set-Location backend
mvn spring-boot:run
```

Em um terceiro terminal, execute o frontend:

```powershell
Set-Location frontend
npm ci
npm start
```

## Validações

```powershell
# Backend
Set-Location backend
mvn test

# Frontend (execute a partir de frontend/)
npm run format
npm test
npm run build

# Validação estrutural dos arquivos Compose (a partir da raiz)
docker compose config --quiet
docker compose --env-file .env.prod.example -f compose.prod.yaml config --quiet
```

## Integração e entrega contínuas

O projeto usa GitHub Actions para testar o código, criar as imagens Docker e, quando configurado,
atualizar o servidor de produção. A automação está dividida em dois workflows.

### CI: validação do código

O workflow `CI` é executado em pull requests e em atualizações das branches `develop` e `main`. Ele
interrompe o processo caso alguma destas verificações falhe:

- compilação e testes do backend;
- formatação, testes e build do frontend;
- validação dos arquivos `compose.yaml` e `compose.prod.yaml`.

No GitHub, recomenda-se proteger `develop` e `main` e exigir a aprovação dos checks `Backend`,
`Frontend` e `Docker Compose` antes de permitir um merge.

### CD: publicação das imagens

Quando o CI de um commit da `main` termina com sucesso, o workflow `CD` cria uma imagem Docker do
backend e outra do frontend. As imagens são armazenadas no GitHub Container Registry (GHCR), que
funciona como um repositório de pacotes Docker associado ao projeto.

Por exemplo, para um repositório `code-penguins/industria-plus`, as imagens terão nomes semelhantes
a estes:

```text
ghcr.io/code-penguins/industria-plus/backend:sha-a1b2c3...
ghcr.io/code-penguins/industria-plus/frontend:sha-a1b2c3...
```

Cada imagem recebe duas identificações:

- `sha-<commit>` identifica exatamente o commit usado na construção e não muda;
- `latest` é um atalho que aponta para a publicação mais recente.

O deploy usa a identificação `sha-<commit>`. Isso permite saber exatamente qual versão está em
produção e facilita restaurar uma versão anterior. O GHCR apenas armazena as imagens: a aplicação
continua sendo executada no servidor de produção.

### Deploy automático no servidor

Por padrão, o CD termina depois de publicar as imagens. Para também atualizar um servidor por SSH:

1. Crie no GitHub a variável do repositório `PRODUCTION_DEPLOY_ENABLED` com o valor `true`.
2. Crie um environment chamado `production`.
3. Cadastre no environment as configurações abaixo.

| Nome              | Tipo                | Finalidade                                                   |
| ----------------- | ------------------- | ------------------------------------------------------------ |
| `DEPLOY_HOST`     | Secret              | Endereço IP ou domínio do servidor                           |
| `DEPLOY_USER`     | Secret              | Usuário usado na conexão SSH                                 |
| `DEPLOY_PATH`     | Secret              | Diretório da aplicação no servidor                           |
| `SSH_PRIVATE_KEY` | Secret              | Chave privada usada pelo GitHub Actions                      |
| `SSH_KNOWN_HOSTS` | Secret              | Identificação pública do servidor para validar a conexão SSH |
| `DEPLOY_PORT`     | Variável (opcional) | Porta SSH, caso seja diferente de `22`                       |

Antes do primeiro deploy, o servidor deve ter Docker com Compose instalado e um arquivo `.env.prod`
dentro de `DEPLOY_PATH`. Gere esse arquivo uma única vez com `scripts/init-prod-env.sh`; ele contém
as credenciais do banco e não deve ser enviado ao GitHub. Se as imagens do GHCR forem privadas,
execute `docker login ghcr.io` no servidor usando um token com permissão `read:packages`.

É recomendável configurar o environment `production` para exigir aprovação manual antes de cada
deploy.

## Fluxo principal

1. Cadastre um setor em `/setores`.
2. Cadastre um equipamento vinculado ao setor em `/equipamentos`.
3. Como administrador, cadastre um gestor e os técnicos em `/usuarios` (perfil Técnico e gestor
   vinculado). A equipe fica visível em `/tecnicos` para administradores e gestores.
4. Abra, priorize e atribua chamados em `/chamados`.
5. Inicie ou encerre o atendimento pela fila de chamados.
6. Registre serviços e peças antes de encerrar o chamado; consulte o histórico por equipamento.
7. Nos detalhes de equipamento, informe período e horas reais de operação para calcular MTBF.
8. Configure o plano preventivo, periodicidade em dias, próxima data e estado ativo/pausado.

MTBF usa `horas reais / chamados corretivos abertos no período`; preventivas não entram na conta.
Sem medição ou sem falhas, a interface mostra estados próprios. Há uma medição atual e um plano
por equipamento. O agendador verifica a cada minuto enquanto o backend está ligado e também ao
salvar plano vencido; uma ocorrência não é duplicada. Atrasos de vários períodos geram uma
ocorrência pendente e avançam a cadência até uma data futura.

Técnicos atendem chamados atribuídos; gestor/administrador configura medições e planos.
Exclusão de usuário e redefinição da senha invalidam sessões antigas. Ao alterar a própria senha,
a sessão atual é renovada e as demais deixam de ser aceitas.

A API usa o contexto `/api` e expõe `/sectors`, `/equipments`, `/technicians` (consulta, gestor
vinculado e exclusão), `/users` e `/maintenance-requests`. Os endpoints atuais estão em
[ATUALIZACAO.md](ATUALIZACAO.md) e nos [contratos de confiabilidade e preventivas](docs/produto/evolucao-n3.md).
A [premissa inicial](docs/produto/premissa-inicial%20N1.md) preserva os requisitos da primeira entrega.

## Documentação

- [Validação da entrega final e limitações](docs/qualidade/validacao-entrega-final.md)
- [Guia de revisão e testes de PO/QA](docs/qualidade/revisao-po-qa.md)
- [Como atualizar uma instalação e configurar o primeiro acesso](ATUALIZACAO.md)
- [Confiabilidade e preventivas automáticas](docs/produto/evolucao-n3.md)
- [Parecer do projeto e comparativo com o pacote recebido](docs/qualidade/parecer-do-projeto.md)
- [Relatório da Etapa 3 e pendências de homologação](docs/qualidade/relatorio-etapa-3.md)
- [Roteiro do pitch final](docs/apresentacao/roteiro-pitch-final.md)
- [Escopo funcional](docs/produto/escopo.md)
- [Premissa inicial e critérios de aceite da N1](docs/produto/premissa-inicial%20N1.md)
- [Matriz RACI](docs/governanca/raci.md)
- [Política de débito técnico](docs/governanca/politica-debito-tecnico.md)
- [Checklist de aprovação de requisitos](docs/governanca/aprovacao-requisitos.md)
- [Estratégia de testes](docs/qualidade/estrategia-testes.md)
- [Stack e organização técnica](docs/arquitetura/stack.md)
- [Branching, commits e linters](docs/qualidade/branching-commits-linters.md)
