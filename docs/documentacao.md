# Documentação técnica do projeto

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
