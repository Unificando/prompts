# Prompts Unificando

[![npm version](https://img.shields.io/npm/v/@unificando/prompts.svg)](https://www.npmjs.com/package/@unificando/prompts)
[![license](https://img.shields.io/npm/l/@unificando/prompts.svg)](./LICENSE)

## O que é isso?

Uma coleção de **prompts prontos** (instruções escritas com cuidado) para colar em um assistente de IA que trabalha no seu código, como Claude Code, Cursor ou Copilot. Em vez de escrever do zero "revise a segurança do meu projeto", você pega um prompt testado que diz à IA **o que olhar, como provar o que encontrou e o que não pode mexer**.

Você não precisa saber programar para entender o resultado, mas precisa de um assistente de IA com acesso ao projeto. Este pacote **não executa nada sozinho**: ele só monta o texto do prompt.

## Comece em 3 passos

Requer [Node.js](https://nodejs.org) 18 ou mais novo.

```bash
# 1. Veja os prompts disponíveis
npx @unificando/prompts list

# 2. Copie o que você escolheu (aqui, uma auditoria de segurança)
npx @unificando/prompts get auditoria-seguranca --copy

# 3. Cole no seu assistente de IA, dentro do projeto que quer analisar
```

Se a cópia automática falhar, o texto aparece na tela para você copiar à mão.

## Qual prompt eu uso?

| Eu quero... | Use |
| --- | --- |
| Saber se meu site/app é seguro | `auditoria-seguranca` |
| Saber se o código está bem feito e onde estão os riscos | `auditoria-engenharia` |
| Saber se a interface é fácil de usar | `auditoria-ux` |
| Saber se o usuário perde dados ou paga duas vezes quando algo interrompe o uso | `auditoria-resiliencia` |
| Saber se estou adequado à LGPD (privacidade) | `auditoria-privacidade` |
| Achar bugs num arquivo ou funcionalidade específica | `revisao-codigo` |
| Proteger dados de clientes no código (auditar e corrigir o que eu aprovar) | `backend` ou `fullstack` com `--module dados-pessoais` |
| Checar se o upload de arquivos é seguro | `backend` ou `fullstack` com `--module uploads` |
| Melhorar a tela (visual, acessibilidade, velocidade) | `frontend` |
| Melhorar o servidor, banco de dados e APIs | `backend` |
| Melhorar uma funcionalidade que passa pelos dois lados | `fullstack` |
| Criar testes para o que já existe | `testes` |
| Testar o app como um usuário real, do começo ao fim | `setup-e2e`, depois `testes-e2e` |
| Fazer o Google encontrar meu site | `seo` |
| Ser citado corretamente por ChatGPT, Gemini e similares | `seo-llm` |
| Documentar o projeto (pasta `docs/`) | `documentacao` |
| Ensinar a IA a trabalhar no meu projeto (arquivo `AGENTS.md`) | `agents` |
| Corrigir só o texto (erros, tom), sem tocar na lógica | `revisao-copy` |
| Reorganizar código grande aos poucos, sem quebrar | `refatoracao-faseada` |
| Não sei por onde começar | `pipeline` (escolhe os prompts pelo seu objetivo) |

A tabela completa, com o que cada um entrega, está em [Catálogo](#catálogo).

## Palavras que aparecem por aqui

- **Prompt**: o texto de instrução que você dá à IA.
- **Agente**: a IA com acesso ao seu projeto, capaz de ler arquivos e rodar comandos.
- **Modo**: o quanto a IA pode mexer. `auditoria` só analisa, `proposta` mostra as mudanças sem aplicar, `implementacao` aplica as mudanças.
- **Módulo**: um pedaço opcional de um prompt (por exemplo, só "performance"). Escolher módulos deixa o texto menor.
- **Escopo** (`--scope`): onde a IA deve olhar, como um arquivo ou uma pasta.
- **Contrato comum**: regras que valem para todos os prompts, como "não invente, mostre a evidência" e "não faça commit sem eu pedir".
- **E2E** (ponta a ponta): teste que abre o app de verdade e simula um usuário.
- **SEO**: otimização para aparecer em buscadores.

## Exemplos de uso

Comece sempre pelo modo mais seguro: `auditoria` ou `proposta` não alteram nada no seu projeto.

```bash
npx @unificando/prompts get frontend --mode proposta --module performance --scope "src/Cart.tsx" --copy
npx @unificando/prompts inspect frontend
```

Para testar alterações deste repositório antes de publicar:

```bash
node bin/cli.js list
node bin/cli.js get frontend --module limpeza,performance --mode implementacao
node bin/cli.js get seo-llm --mode proposta --scope "identidade da página inicial"
node bin/cli.js validate
```

## Detalhes técnicos da CLI

`get` entrega contrato comum, disciplina e módulos selecionados em um único texto. `--copy` copia esse mesmo conteúdo; se o clipboard falhar, o texto é impresso para cópia manual. `--scope` descreve o alvo, não verifica sua existência: o agente confirma isso no projeto de destino. A CLI compõe instruções; ela não executa o trabalho do agente.

`list` informa módulos e modos padrão. `inspect <id>` entrega JSON com versão do pacote/prompt/contrato, modos, entradas, saídas, dependências e SHA-256 da definição completa. Esse hash inclui metadados e conteúdo de contrato/módulos; registre também opções selecionadas quando precisar reproduzir uma execução.

A CLI rejeita opções, modos e módulos desconhecidos, seleções duplicadas e argumentos sem valor. Use IDs de módulos separados por vírgula, sem espaços. Modo aceita português com ou sem acento.

## Modos (quanto a IA pode mexer)

| Modo | Comportamento |
| --- | --- |
| `auditoria` | Diagnóstico com evidências; sem escrita nem comandos que gerem artefatos |
| `proposta` | Análise e patches/textos revisáveis na resposta; sem aplicar |
| `implementacao` | Alterações locais no escopo e verificações pertinentes |

Autorizações já dadas valem durante a execução; não há pausa obrigatória a cada fase. Perguntas ficam para dados bloqueantes, decisões relevantes ou ações ainda não autorizadas. Commit, publicação, deploy e alterações de contas não estão implícitos.

`auditoria-engenharia`, `auditoria-seguranca`, `auditoria-ux`, `auditoria-resiliencia`, `auditoria-privacidade` e `revisao-codigo` suportam apenas auditoria e proposta. Segurança é análise estática, sem exploração ativa. Os demais suportam os três modos; respeitam a restrição de disciplina, como editar somente texto em `revisao-copy` ou somente AGENTS.md em `agents`.

## Catálogo

| ID | Escopo | Padrão |
| --- | --- | --- |
| `frontend` | UI, limpeza, arquitetura, performance, erros, framework, acessibilidade | Implementação |
| `backend` | NestJS, banco, segurança, performance, erros, testes e contratos | Implementação |
| `fullstack` | Integração entre UI/servidor, segurança, performance, erros e testes | Implementação |
| `testes` | Comportamentos, reconciliação, risco e alvo único | Implementação |
| `setup-e2e` | Base E2E mínima com smoke test executado | Implementação |
| `auditoria-testid` | Seletores estáveis no alvo; data-testid quando necessário | Implementação |
| `testes-e2e` | Jornadas relevantes, isolamento e falhas aplicáveis | Implementação |
| `ci-e2e` | Pipeline CI revisável; implementação local opcional | Proposta |
| `auditoria-engenharia` | Qualidade e riscos com evidências e contraexemplos | Auditoria |
| `auditoria-seguranca` | Controles, privacidade, deploy e modelagem de abuso | Auditoria |
| `auditoria-ux` | Interface pelas 20 leis de UX, com acessibilidade à parte | Auditoria |
| `auditoria-resiliencia` | Perda de dados e ações duplicadas em interrupções (pagamento, upload, sessão, retorno) | Auditoria |
| `auditoria-privacidade` | LGPD: dados pessoais, documentos, base legal, direitos do titular; não substitui parecer jurídico | Auditoria |
| `revisao-codigo` | Bugs, falhas de segurança e casos não tratados num trecho delimitado | Auditoria |
| `revisao-copy` | Texto, preservando significado, idioma, placeholders e lógica | Implementação |
| `refatoracao-faseada` | Lotes verificáveis e reversão localizada | Implementação |
| `seo` | Identidade, palavras-chave, conteúdo, indexação e busca local | Auditoria |
| `seo-llm` | Identificação correta e conteúdo citável em respostas de IA | Auditoria |
| `documentacao` | Documentos técnicos em docs/, com evidências e atualização incremental | Implementação |
| `agents` | Criação ou reconciliação factual de AGENTS.md | Implementação |
| `pipeline` | Orquestração por objetivo, com versões e estado verificável | Implementação |

## Módulos e escopo

`frontend`, `backend` e `fullstack` têm núcleo curto e módulos compartilhados. Sem `--module`, `get` inclui todos os módulos daquela disciplina; o agente deve aplicar somente os pertinentes. A seleção explícita reduz o texto recebido.

```bash
node bin/cli.js get backend --module banco,contratos-api --mode proposta
node bin/cli.js get fullstack --module dados-pessoais --mode auditoria
node bin/cli.js get frontend --module acessibilidade --scope "src/Checkout.tsx"
```

O modo arquivo único vale também para testes e relatórios: examine dependências necessárias, mas preserve arquivos e seções fora do alvo. O usuário pode delimitar isso no pedido mesmo sem `--scope`.

## SEO e respostas de IA

SEO é tratado pelos prompts dedicados, separadamente do frontend. Execute `seo` e reutilize suas evidências em `seo-llm`. Ambos aceitam no briefing:

- Foco: `completo`, `identidade`, `local`, `indexacao` ou `conteudo`.
- Limite de páginas prioritárias: três por padrão, ajustável ao pedido.
- Registro factual compartilhado: `seo-facts.md`, com fonte, data, estado e páginas consumidoras.
- Critérios de conclusão por página e separação entre diagnóstico, proposta, implementação verificada e bloqueio.

Exemplo de pedido após colar o prompt:

```text
Modo: PROPOSTA
Foco: local
Páginas prioritárias: 2
Projeto: [caminho]
Objetivo: atender buscas por serviço + cidade.
Use apenas serviços e credenciais confirmados no projeto.
```

As melhorias não garantem ranking, indexação ou recomendação por IA. Uma consulta isolada não comprova causa técnica. Resultados de busca exigem observação real e acompanhamento.

## Documentação técnica do projeto

Use `documentacao` para gerar/reconciliar `docs/` no projeto de destino:

```bash
node bin/cli.js get documentacao --mode implementacao --scope completo --copy
node bin/cli.js get documentacao --mode implementacao --scope incremental --copy
node bin/cli.js get documentacao --mode proposta --scope "documento:API.md" --copy
```

Cole a saída no agente que está trabalhando no projeto a documentar. O modo controla se há escrita; o alcance controla quais documentos serão tratados. Sem alcance, o prompt usa completo se docs/ não existir e incremental se existir. A CLI fornece o prompt; quem lê o projeto e gera os arquivos é o agente.

O catálogo inicial, extensível e sem limite fixo de documentos, contempla ARCHITECTURE.md, DEVELOPMENT.md, SECURITY.md e, conforme recursos existentes, API.md, DATABASE.md, BUSINESS_RULES.md, USER_STORIES.md, CRON.md, DESIGN_SYSTEM.md, MCP.md e DEPLOYMENT.md. Inclui índices e documentação de componentes, hooks, services e utils quando justificados. O agente também identifica assuntos que mereçam documentos próprios, como INTEGRATIONS.md, OBSERVABILITY.md, EVENTS.md ou TESTING.md, sempre com evidências e sem duplicar conteúdo existente.

A escrita fica em docs/. O manifesto acompanha fontes e baseline por documento, incluindo mudanças locais e arquivos novos. Conteúdo manual é preservado; recurso removido não causa exclusão automática de documentação. Em documento único, índices/manifesto ficam apenas propostos, salvo autorização para atualizá-los também.

`documentacao` descreve o sistema; `agents` cria um guia de trabalho autossuficiente, com comandos, limites, critérios de validação e decisões contextualizadas. O guia referencia documentação existente e prompts complementares por situação, sem exigir uma auditoria completa ou acesso à biblioteca para tarefas comuns. Use ambos quando precisar dessas duas entregas, sem duplicar responsabilidades.

## Pipeline e retomada

O pipeline seleciona disciplinas pelo objetivo, não executa automaticamente toda a biblioteca. Testes de comportamento acompanham alterações arriscadas, em vez de começar somente no final. Setup E2E, seletores, CI e SEO entram quando pertinentes.

O estado registra versões exatas, hashes, modos, módulos, escopo, código/alterações locais, dependências e evidências. Uma fase concluída pode ficar desatualizada se seus arquivos, contrato ou dependências mudarem; revalide o necessário e preserve fases independentes.

Para reprodução, use `npx @unificando/prompts@<versão-exata> ...` com uma versão realmente disponível. Não misture o prompt de uma versão com módulos de outra. Sem rede, uma cópia local verificada pode ser utilizada.

## Fontes, manutenção e avaliação

- [Contrato comum](prompts/shared/contract.md): evidência, modos, autorização, escopo e validação.
- [Catálogo versionado](prompts/manifest.json): metadados e módulos.
- [Avaliações comportamentais](evals/README.md): fixtures, rubrica e registro reproduzível de respostas reais.
- [Changelog](CHANGELOG.md): alterações e migração.

Os arquivos Markdown em `prompts/` são fontes de composição. `{{CONTRACT}}` e `{{MODULES}}` são substituídos pela CLI. Para copiar manualmente, inclua o contrato e os módulos referenciados; prefira `get` para não perder instruções. Não cole apenas um bloco interno de SEO sem o contrato.

Ao alterar um módulo compartilhado, revise todos os prompts consumidores, seus critérios e versões. Preserve IDs públicos; mudanças de contrato/modo incompatíveis pedem versão principal. Não use selos de qualidade sem avaliação.

```bash
npm test
npm run validate
npm run evals -- list
node bin/evals.js show public-route
node bin/evals.js template > /tmp/prompt-eval-results.json
node bin/evals.js check /tmp/prompt-eval-results.json
```

`npm test` verifica CLI, composição, metadados, consistência estrutural e ferramenta de avaliações. **Não mede sozinho a qualidade das respostas de uma IA.** O último comando retorna código 2 enquanto a avaliação não tiver sido executada/revisada; isso evita aprovar um relatório vazio.

## Migração da biblioteca 1.x

IDs, `list`, `get <id>` e `--copy` continuam disponíveis. A saída de `get` passa a ser composta e inclui metadados; não é uma cópia byte a byte do arquivo fonte. Os três prompts maiores agora têm módulos. Foram removidos gates repetitivos e regras absolutas sem contexto; `ci-e2e` permite implementação local quando explicitamente escolhida. Scripts que dependiam de títulos internos ou toleravam opções desconhecidas devem ser atualizados.

A versão 2.4.0 deste checkout está preparada localmente; a publicação é uma ação separada.

## Instalação alternativa

```bash
npm install -g @unificando/prompts
unificando-prompts list
```

O projeto também possui workflow de publicação no GitHub Packages. Para usar esse registry, configure o escopo `@unificando` e autenticação de leitura conforme as permissões da sua conta, sem versionar credenciais. Publicação só ocorre mediante ação de release.

## Licença

MIT
