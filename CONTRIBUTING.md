# Guia de contribuição — UAI

O UAI (UNIFESSPA AI Gateway) dá acesso a modelos de IA por um único serviço, com autenticação, limites de uso e auditoria. Este guia vale para pessoas e agentes de IA.

> A solution ainda não existe. O primeiro PR de código cria a base do projeto com todas as verificações deste guia já bloqueando o merge, antes de qualquer funcionalidade.

## Regras sem exceção

1. **Nada que varie entre ambientes fica fixo no código**, principalmente porta e endereço.
2. **O repositório é público:** nada de segredo, dado pessoal, informação de máquina ou rede interna, captura bruta ou planejamento interno, inclusive em commit, issue e PR.
3. **Nenhum PR deixa dívida técnica.** Se faltar tempo, reduza o escopo, não a qualidade.

## Sem dívida técnica

Não é integrado à `main`:

- aviso de compilação ou de analisador, nem supressão de aviso;
- `TODO`, `FIXME`, código comentado, sem uso, duplicado ou provisório;
- teste ignorado, instável ou alterado só para passar;
- comportamento sem teste, ou contrato, configuração e operação sem documentação;
- dependência sem uso, vulnerável, sem manutenção ou com licença incompatível.

Problema fora do escopo vira issue. Problema criado ou agravado pelo PR é corrigido nele. Decisão de arquitetura é registrada em `docs/adr/` antes do código.

## Configuração

O mesmo binário ou imagem roda em qualquer ambiente. A regra vale também para testes, scripts, contêineres e exemplos.

| Vem de configuração | É contrato e fica no código |
|---|---|
| Porta, endereço, prefixo geral, TLS, proxies | Caminhos dos protocolos (`/anthropic`, `/openai/v1`, `/gemini`, `/codex/models`) |
| Banco, provedor de identidade, telemetria | Campos e formatos de cada protocolo |
| Modelos, engines, GPUs, concorrência | Códigos de erro |
| Tempos, limites, fila, quotas, retenção, caminhos de arquivo | Nomes das chaves de configuração |

- **Precedência:** `appsettings.json` neutro → arquivo do ambiente, fora do repositório → variáveis `UAI_` (com `__` entre seções) → linha de comando. Segredo vem de cofre ou arquivo protegido.
- Cada seção tem uma classe `*Options`, validada com `ValidateOnStart()`. Fora da composição da aplicação, não se lê `IConfiguration` nem variável de ambiente.
- Item obrigatório não tem padrão: se faltar, o gateway não inicia e informa a chave, sem mostrar segredo. Tempo e limite têm padrão seguro em `appsettings.json`, nunca em constante.
- Em `src/`, comportamento não depende do nome do ambiente (`IsDevelopment()`, `IsEnvironment(...)`).
- Sem caminho absoluto nem sistema operacional pressuposto. A falta de GPU não impede o gateway de iniciar.
- Chave nova é documentada no mesmo PR: finalidade, tipo, obrigatoriedade e padrão. Exemplos usam valores fictícios.

## Arquitetura

Uma única aplicação, com fronteiras verificadas por ArchUnitNET. Cada projeto é criado quando recebe a primeira funcionalidade, nunca vazio.

| Projeto (`Unifesspa.Uai.*`) | Responsabilidade | Pode referenciar |
|---|---|---|
| `Domain` | Modelos, políticas, quotas e reservas | Nenhum |
| `Authorization` | Perfis, permissões, concessões e decisão de acesso | `Domain` |
| `Application` | Casos de uso e interfaces externas | `Domain`, `Authorization` |
| `Protocols.*` | Contrato, erros e streaming de cada protocolo | `Application`, `Domain` |
| `Inference.*` | Comunicação com cada engine | `Application`, `Domain` |
| `HostManagement` | Inventário de GPUs e supervisão de engines | `Application`, `Domain` |
| `Infrastructure` | Banco, telemetria e integrações | `Application`, `Authorization`, `Domain` |
| `Api` | Composição, rotas e autenticação | Todos |

Um protocolo não conhece outro nem conhece engine. Abstração só com necessidade real. Mensageria, cache distribuído ou novo serviço exige ADR.

### Regras do gateway

- O prefixo da rota define o protocolo e o formato do erro. `User-Agent`, cabeçalho e corpo não mudam isso. Em `/admin/v1`, erro é `ProblemDetails`.
- Modelo desconhecido, não autorizado ou diferente do carregado é erro. Nunca trocar de modelo nem usar serviço externo sem configuração explícita.
- Recurso não suportado é recusado. Não ignorar campo em silêncio nem inventar contagem, assinatura ou resultado. Valor ausente não é zero.
- Streaming é repassado aos poucos, em ordem e com memória limitada.
- Cancelamento chega ao engine, e a reserva da GPU só é liberada com o término confirmado. Sem nova tentativa depois que a geração pode ter começado.
- Autorização, quota e fila são as mesmas em todos os protocolos.

## Segurança e privacidade

- Enquanto a autenticação não estiver implementada, o gateway só aceita endereço de loopback e recusa iniciar em outro.
- **O SSO só autentica; quem autoriza é o módulo `Authorization`.** Role, grupo ou escopo do token não dá acesso: `[Authorize(Roles = ...)]`, `IsInRole` e leitura dessas claims são proibidos.
- Todo endpoint exige autenticação e uma permissão do módulo; exceção é declarada e testada. Autenticado sem concessão recebe 403. Na dúvida ou em falha, negar.
- Revogação vale para a requisição seguinte, mesmo com token válido. Mudança de acesso é auditada.
- Conversa, documento, argumento de ferramenta, token e cabeçalho de autorização nunca vão a log, métrica, trace, banco ou mensagem de erro. Métrica não identifica pessoa nem requisição.
- A credencial de quem chama não é repassada ao engine. O destino de rede é sempre um backend configurado, nunca um endereço da requisição.
- Token é validado pela biblioteca da plataforma. Processo externo é iniciado sem shell, a partir de perfil aprovado.
- Vulnerabilidade é informada em particular aos mantenedores, não em issue pública. Segredo enviado por engano é revogado imediatamente.

## Código

- **Idioma:** o código é 100% em inglês: nomes, comentários, documentação XML, testes, logs, mensagens e códigos de erro, chaves de configuração, banco, migrations e scripts (`CapacityReservation`, `AccessPolicy`). Commits são em inglês. Documentação em Markdown, issues e PRs são em português. Texto de interface do portal é em português e fica em arquivo de tradução, fora do código.
- **Nomes:** dizem a intenção, sem abreviação. Campo de protocolo externo mantém o nome original.
- **C#:** `sealed` por padrão, namespace no escopo do arquivo, `record` para valor imutável, sem `!` para calar o compilador. Conceito com regra própria é um tipo, não `string` solta.
- **Falhas:** a esperada volta como resultado tipado; exceção é para o inesperado.
- **Assíncrono:** toda E/S recebe e repassa `CancellationToken`. Sem `.Result`, `.Wait()` ou `async void`, e sem E/S dentro de `lock`.
- **Tempo:** UTC, por `TimeProvider`. **HTTP:** por `IHttpClientFactory`. **Log:** só por `[LoggerMessage]`.
- **Comentário** explica o porquê, não o que o código já diz.
- **Banco:** PostgreSQL com EF Core, `snake_case` e `IEntityTypeConfiguration<T>`. Mudança de modelo traz migration que preserva os dados; migration já integrada não é editada.

### Métricas

Valem para produção e testes. Passar do limite é **erro de compilação**.

| Regra | Limite |
|---|---|
| `MA0051` | 15 linhas por método |
| `S104` | 400 linhas de código por arquivo |
| `S107` | 7 parâmetros |
| `S3776` | Complexidade cognitiva 15 |
| `S1541` | Complexidade ciclomática 10 (só produção) |

- **Supressão é proibida:** `[SuppressMessage]`, `#pragma warning disable`, `GlobalSuppressions.cs`, `<NoWarn>` e `WarningsNotAsErrors`. Corrija a causa.
- Regra que não se aplica a uma camada inteira é desligada no `.editorconfig`, com o motivo. Isentar um arquivo ou tipo é supressão.
- Código feito só para caber na métrica é reprovado, como método que apenas repassa a chamada ou objeto criado só para reduzir parâmetros.

## Testes

- xUnit, AwesomeAssertions (não FluentAssertions), NSubstitute e Testcontainers. Projetos `*.UnitTests`, `*.IntegrationTests`, `*.ArchTests` e `*.AcceptanceTests`.
- Nome no formato `Method_Scenario_ExpectedResult`, em inglês. Defeito começa por um teste que falha.
- Porta livre atribuída pelo sistema, dados sintéticos e `FakeTimeProvider`. Sem depender de ordem, máquina, internet, GPU ou serviço em execução, e sem espera fixa.
- Streaming é testado com fragmentação, erro tardio, cliente lento e cancelamento; fila e reserva, com concorrência.
- Cobertura mínima de 80% em `Domain` e `Application`.
- Teste com engine real é separado e não roda na integração contínua.

## Verificações antes do push

```bash
dotnet restore Unifesspa.Uai.slnx --locked-mode
dotnet format Unifesspa.Uai.slnx --verify-no-changes --no-restore
dotnet build Unifesspa.Uai.slnx --no-restore
dotnet test Unifesspa.Uai.slnx --no-build
```

Confira o total de testes: um filtro sem correspondência também termina com sucesso. A integração contínua repete essas verificações e procura segredos, valores de ambiente fixos, migration faltante e dependências vulneráveis. Versões de pacotes ficam em `Directory.Packages.props`, com arquivos de lock atualizados.

## Fluxo de trabalho

1. **Issue** com problema, critérios de aceite e o que fica fora. Sem issue, sem código.
2. **Branch** a partir da `main`: `feature/{issue}-{resumo}`, `fix/`, `refactor/`, `test/`, `chore/` ou `docs/`. Nunca trabalhar na `main`.
3. **Commits** em [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), em inglês, cada um compilando e passando nos testes.
4. **PR** pequeno e completo, com `Closes #N` na descrição, o motivo, os testes feitos, o risco e como desfazer.
5. **Revisão** por quem não escreveu o código. Todas as conversas resolvidas antes do merge; não se aprova com promessa de corrigir depois.
6. **Integração** por rebase, com histórico linear. Reenvie a própria branch só com `--force-with-lease`.

```text
<type>(<scope>): <short description>

<why the change is necessary>
```

- **Tipos:** `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `ci`, `perf`, `build`.
- **Escopos:** `domain`, `application`, `infra`, `api`, `anthropic`, `openai`, `gemini`, `inference`, `host`, `auth`, `authorization`, `db`, `config`, `arch`, `ci`, `docker`, `deps`.
- **Assunto:** presente (`adiciona`, `corrige`), minúsculas, sem ponto final, até 72 caracteres. Descreve a mudança, não o processo: nada de `WIP`, `ajustes da revisão` ou número de PR.
- Adicione arquivos um a um, confira a autoria e não use `--no-verify`.
- Sem `Co-Authored-By` nem outra atribuição de ferramenta de IA.

Exemplos: `feat(anthropic): preserve streaming event order` · `fix(auth): reject token issued for another audience`
