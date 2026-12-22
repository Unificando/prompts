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

Escolha o tópico:

- [Segurança e privacidade](#segurança-e-privacidade)
- [Qualidade e revisão](#qualidade-e-revisão)
- [Front-end e interface](#front-end-e-interface)
- [Back-end e full-stack](#back-end-e-full-stack)
- [Testes](#testes)
- [SEO](#seo)
- [Documentação e orquestração](#documentação-e-orquestração)

Comece por `auditoria` ou `proposta`, que não alteram nada. A coluna "Modo padrão" mostra o que acontece sem `--mode`.

## Segurança e privacidade

Para saber se o app e os dados dos clientes estão protegidos.

| Eu quero... | Use | Modo padrão |
| --- | --- | --- |
| Saber se meu site/app é seguro, incluindo deploy | `auditoria-seguranca` | Auditoria |
| Saber se estou adequado à LGPD (não substitui parecer jurídico) | `auditoria-privacidade` | Auditoria |
| Proteger dados de clientes no código, corrigindo só o que eu aprovar | `backend` ou `fullstack` com `--module dados-pessoais` | Implementação |
| Checar se o upload de arquivos é seguro, corrigindo só o que eu aprovar | `backend` ou `fullstack` com `--module uploads` | Implementação |

```bash
npx @unificando/prompts get fullstack --module dados-pessoais --mode auditoria --copy
```

As auditorias de segurança são análise estática, sem exploração ativa. `backend` e `fullstack` alteram código por padrão: use `--mode auditoria` para só diagnosticar.

## Qualidade e revisão

Para achar bugs, riscos e dívidas no código que já existe.

| Eu quero... | Use | Modo padrão |
| --- | --- | --- |
| Saber se o código está bem feito e onde estão os riscos | `auditoria-engenharia` | Auditoria |
| Achar bugs num arquivo ou funcionalidade específica | `revisao-codigo` | Auditoria |
| Saber se o usuário perde dados ou paga duas vezes quando algo interrompe o uso | `auditoria-resiliencia` | Auditoria |
| Reorganizar código grande aos poucos, sem quebrar | `refatoracao-faseada` | Implementação |

```bash
npx @unificando/prompts get revisao-codigo --mode proposta --scope "src/checkout" --copy
```

## Front-end e interface

Para o que o usuário vê e usa.

| Eu quero... | Use | Modo padrão |
| --- | --- | --- |
| Melhorar a tela: limpeza, arquitetura, performance, erros, framework e acessibilidade (React/Next.js) | `frontend` | Implementação |
| Saber se a interface é fácil de usar (20 leis de UX) | `auditoria-ux` | Auditoria |
| Corrigir só o texto (erros, tom), sem tocar na lógica | `revisao-copy` | Implementação |

```bash
npx @unificando/prompts get frontend --mode proposta --module performance --scope "src/Cart.tsx" --copy
```

## Back-end e full-stack

Para servidor, banco, APIs e funcionalidades que atravessam as duas camadas.

| Eu quero... | Use | Modo padrão |
| --- | --- | --- |
| Melhorar o servidor, banco de dados e APIs (NestJS) | `backend` | Implementação |
| Melhorar uma funcionalidade que passa pelos dois lados (Next.js) | `fullstack` | Implementação |

```bash
npx @unificando/prompts get backend --module banco,contratos-api --mode proposta --copy
```

`frontend`, `backend` e `fullstack` têm um núcleo curto e módulos. Sem `--module`, entram todos os módulos da disciplina, e o agente aplica só os pertinentes; escolher módulos reduz o texto. Veja os disponíveis com `list`.

## Testes

Do teste de comportamento ao CI.

| Eu quero... | Use | Modo padrão |
| --- | --- | --- |
| Criar testes para o que já existe | `testes` | Implementação |
| Preparar a base E2E com um teste de fumaça | `setup-e2e` | Implementação |
| Criar seletores estáveis para os testes | `auditoria-testid` | Implementação |
| Testar o app como um usuário real, do começo ao fim | `testes-e2e` | Implementação |
| Rodar os testes E2E no CI | `ci-e2e` | Proposta |

```bash
npx @unificando/prompts get setup-e2e --copy
```

Para E2E, comece por `setup-e2e` e siga com `testes-e2e`.

## SEO

Para buscadores e respostas de IA. Rode `seo` primeiro e reaproveite as evidências em `seo-llm`.

| Eu quero... | Use | Modo padrão |
| --- | --- | --- |
| Fazer o Google encontrar meu site | `seo` | Auditoria |
| Ser citado corretamente por ChatGPT, Gemini e similares | `seo-llm` | Auditoria |

```bash
npx @unificando/prompts get seo --copy
```

Não há garantia de ranking ou citação. Foco, limite de páginas e registro factual estão em [docs/seo.md](docs/seo.md).

## Documentação e orquestração

Para documentar o projeto, orientar a IA e combinar prompts.

| Eu quero... | Use | Modo padrão |
| --- | --- | --- |
| Documentar o projeto (pasta `docs/`) | `documentacao` | Implementação |
| Ensinar a IA a trabalhar no meu projeto (arquivo `AGENTS.md`) | `agents` | Implementação |
| Não sei por onde começar | `pipeline` | Implementação |

```bash
npx @unificando/prompts get documentacao --mode proposta --copy
```

Alcance, documentos gerados e regras de preservação estão em [docs/documentacao.md](docs/documentacao.md). O `pipeline` escolhe os prompts pelo objetivo, sem executar a biblioteca inteira; detalhes em [Pipeline e retomada](#pipeline-e-retomada).

## Palavras que aparecem por aqui

- **Prompt**: o texto de instrução que você dá à IA.
- **Agente**: a IA com acesso ao seu projeto, capaz de ler arquivos e rodar comandos.
- **Modo**: o quanto a IA pode mexer. `auditoria` só analisa, `proposta` mostra as mudanças sem aplicar, `implementacao` aplica as mudanças.
- **Módulo**: um pedaço opcional de um prompt (por exemplo, só "performance"). Escolher módulos deixa o texto menor.
- **Escopo** (`--scope`): onde a IA deve olhar, como um arquivo ou uma pasta.
- **Contrato comum**: regras que valem para todos os prompts, como "não invente, mostre a evidência" e "não faça commit sem eu pedir".
- **E2E** (ponta a ponta): teste que abre o app de verdade e simula um usuário.
- **SEO**: otimização para aparecer em buscadores.

## Modos (quanto a IA pode mexer)

| Modo | Comportamento |
| --- | --- |
| `auditoria` | Diagnóstico com evidências; sem escrita nem comandos que gerem artefatos |
| `proposta` | Análise e patches/textos revisáveis na resposta; sem aplicar |
| `implementacao` | Alterações locais no escopo e verificações pertinentes |

Autorizações já dadas valem durante a execução; não há pausa obrigatória a cada fase. Perguntas ficam para dados bloqueantes, decisões relevantes ou ações ainda não autorizadas. Commit, publicação, deploy e alterações de contas não estão implícitos.

`auditoria-engenharia`, `auditoria-seguranca`, `auditoria-ux`, `auditoria-resiliencia`, `auditoria-privacidade` e `revisao-codigo` suportam apenas auditoria e proposta. Segurança é análise estática, sem exploração ativa. Os demais suportam os três modos; respeitam a restrição de disciplina, como editar somente texto em `revisao-copy` ou somente AGENTS.md em `agents`.

## Detalhes técnicos da CLI

`get` entrega contrato comum, disciplina e módulos selecionados em um único texto. `--copy` copia esse mesmo conteúdo; se o clipboard falhar, o texto é impresso para cópia manual. `--scope` descreve o alvo, não verifica sua existência: o agente confirma isso no projeto de destino. A CLI compõe instruções; ela não executa o trabalho do agente.

`list` informa módulos e modos padrão. `inspect <id>` entrega JSON com versão do pacote/prompt/contrato, modos, entradas, saídas, dependências e SHA-256 da definição completa. Esse hash inclui metadados e conteúdo de contrato/módulos; registre também opções selecionadas quando precisar reproduzir uma execução.

A CLI rejeita opções, modos e módulos desconhecidos, seleções duplicadas e argumentos sem valor. Use IDs de módulos separados por vírgula, sem espaços. Modo aceita português com ou sem acento.

Para testar alterações deste repositório antes de publicar:

```bash
node bin/cli.js list
node bin/cli.js get frontend --module limpeza,performance --mode implementacao
node bin/cli.js get seo-llm --mode proposta --scope "identidade da página inicial"
node bin/cli.js validate
```

O modo arquivo único vale também para testes e relatórios: o agente examina as dependências necessárias, mas preserva arquivos e seções fora do alvo. Dá para delimitar isso no pedido, mesmo sem `--scope`.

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

## Instalação alternativa

```bash
npm install -g @unificando/prompts
unificando-prompts list
```

O projeto também possui workflow de publicação no GitHub Packages. Para usar esse registry, configure o escopo `@unificando` e autenticação de leitura conforme as permissões da sua conta, sem versionar credenciais. Publicação só ocorre mediante ação de release.

## Licença

MIT
