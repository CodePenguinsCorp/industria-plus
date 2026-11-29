# Validação da entrega final

Consolidação de 28/11/2026. A entrega reúne a `develop` em `0e58207` (funcionalidades e revogação
de sessões do PR 6) e a documentação de `e8c2fac` (PR 5 fechado sem merge). A publicação na `main`
é solicitada pelo usuário. As verificações desta candidata estão sendo registradas antes da
integração; os resultados finais serão preenchidos após execução.

## Conteúdo da entrega

- Cadastros, chamados, filtros, atribuição e regra concorrente de alta urgência.
- Login, perfis, senha provisória, primeiro administrador e revogação de sessões inválidas.
- Histórico de serviços/peças por chamado e equipamento.
- MTBF com horas reais informadas e período inclusivo; corretivas representam falhas.
- Preventivas periódicas, pausa/retomada, controle de duplicidade e histórico automático.
- Migrations V1–V5 preservadas, instalação por Docker e documentos de revisão.

## Instalação para avaliação

Clonar `main`, copiar `.env.example` para `.env`, configurar e-mail/senha iniciais e executar
`docker compose up --build -d`. A aplicação usa `http://localhost:4202` por padrão. O primeiro
administrador usa as credenciais definidas na instalação; contas e dados de demonstração de outro
computador não acompanham o clone. O [README](../../README.md) detalha os passos e a atualização
de uma instalação existente.

## Verificações da candidata

Execuções em andamento. Serão registrados commit, contagens, bancos, formatação/build, validação
Compose, teste de migração, instalação Docker limpa e conferência de links da documentação.

## Limites e aceite

Os resultados técnicos não representam aceite funcional formal da equipe. Papéis atuais/RACI,
revisão final de PO/QA e apresentação permanecem sob responsabilidade do grupo. A versão mantém
uma medição atual e um plano por equipamento; não há telemetria nem série histórica de medições.
Backup/restauração, HTTPS real e falha artificial de infraestrutura não são atestados por esta
validação local. ESLint/angular-eslint e Spotless/Checkstyle seguem como débitos documentados.

O conteúdo da atividade mostrada pelo usuário pede documentação final ou link do GitHub com README
atualizado e informa que a apresentação complementa a entrega. Nenhum envio ao Teams faz parte
desta atualização do repositório.
