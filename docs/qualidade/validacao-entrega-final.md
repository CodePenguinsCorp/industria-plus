# Validação da entrega final

Consolidação de 28/11/2026. A entrega reúne a `develop` em `0e58207` (funcionalidades e revogação
de sessões do PR 6) e a documentação de `e8c2fac` (PR 5 fechado sem merge). A publicação na `main`
é solicitada pelo usuário. A revisão de código executada em `797d20f` foi aprovada nas verificações
abaixo antes da integração; as alterações posteriores nesta entrega são documentais. O registro
estruturado está em [validacao-entrega-final.json](validacao-entrega-final.json).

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

| Verificação em 28/11/2026 | Resultado |
| --- | --- |
| Backend H2 | 105 testes, zero falhas/erros/ignorados. |
| Mesma suíte em MySQL 8.4 | 105 testes, zero falhas/erros/ignorados. |
| Migração com registros existentes até V5 | Um teste dedicado aprovado em MySQL. |
| Frontend | 38 testes aprovados em 12 arquivos. |
| Formatação e build do frontend | Aprovados. |
| Compose local e produção | Configurações válidas. |
| Cópia limpa e Docker | Imagens construídas com runtime Java 17 e banco novo, sem reutilizar dependências ou dados da cópia de desenvolvimento. |
| Aplicação integrada | Frontend/Nginx HTTP 200, login do administrador definido na instalação, setor/equipamento e chamados persistidos. |
| Confiabilidade e preventiva | 100 horas / duas corretivas = 50 h; uma preventiva gerada com histórico automático, sem entrar na contagem de falhas. |
| Links da documentação | 102 destinos locais verificados, nenhum inexistente. |
| Revisão independente | Sem achados críticos/importantes; ajustes menores de instruções manuais e texto aplicados. |

Os 105 casos são a mesma suíte executada em dois bancos; não são 210 testes distintos nem um
percentual de cobertura. A suíte inclui seis cenários novos de revogação de sessões em relação aos
99 casos da versão anterior. As execuções locais usaram JDK 22.0.2 compilando para Java 17 e Maven
3.9.12; a instalação Docker foi construída com Java 17. O banco, as contas e as ocorrências da
conferência Docker são fictícios e separados de outras instalações.

A [execução de CI por branch](https://github.com/CodePenguinsCorp/industria-plus/actions?query=branch%3Amain)
confirma compilação/testes, frontend e Compose no commit publicado da `main`. O fluxo de imagens
é descrito no README; construir a instalação local usa o código clonado, sem depender da tag de
uma imagem previamente instalada.

## Limites e aceite

Os resultados técnicos não representam aceite funcional formal da equipe. Papéis atuais/RACI,
revisão final de PO/QA e apresentação permanecem sob responsabilidade do grupo. A versão mantém
uma medição atual e um plano por equipamento; não há telemetria nem série histórica de medições.
Backup/restauração, HTTPS real e falha artificial de infraestrutura não são atestados por esta
validação local. ESLint/angular-eslint e Spotless/Checkstyle seguem como débitos documentados.

O conteúdo da atividade mostrada pelo usuário pede documentação final ou link do GitHub com README
atualizado e informa que a apresentação complementa a entrega. Nenhum envio ao Teams faz parte
desta atualização do repositório.
