## Módulo: dados-pessoais

### Proteção de dados pessoais de clientes

Objetivo: nenhum dado de cliente vaze, seja acessado por quem não deve ou fique exposto além do necessário. Identifique no projeto a aplicação, a stack, os dados pessoais tratados, os perfis de acesso e a legislação aplicável (LGPD, salvo indicação contrária); pergunte o que não der para identificar e bloquear a avaliação. Traduza cada princípio para o mecanismo equivalente da stack. Aspectos jurídicos e documentais são de `auditoria-privacidade`.

#### Princípios (avalie todos os 19)

Controle de acesso
1. Autorização por registro em todas as tabelas/coleções, negando por padrão e liberando só por regra explícita.
2. Cada usuário só enxerga e altera o que é dele; acesso mais amplo só pelo perfil que o exige.
3. Leitura, alteração e exclusão por identificador validam no servidor que o solicitante pode acessar o dado; nunca confie no ID vindo do cliente.
4. Respostas trazem só os campos que a tela usa, não o objeto inteiro.

Arquivos
5. Arquivos de clientes em armazenamento privado, sem acesso público.
6. Acesso por links assinados com expiração curta.

Proteção do dado
7. Dados sensíveis criptografados em repouso e em trânsito, com chaves fora do código e do banco.
8. Identificadores pessoais mascarados na exibição (ex.: CPF como ***.123.456-**); o dado completo só quando estritamente necessário.

Vazamento colateral
9. Nenhum dado pessoal em logs, mensagens de erro ou ferramentas de monitoramento.
10. Nenhum dado pessoal em URLs (path ou query string).

Uso de IA
11. Enviar à IA só o mínimo necessário, anonimizando ou mascarando o que for possível antes do envio.

Minimização e ambientes
12. Coletar apenas o necessário à finalidade declarada.
13. Nenhum dado real em teste, desenvolvimento ou homologação; use dados fictícios ou anonimizados.

Administração e rastreabilidade
14. Menor privilégio: o mínimo de pessoas com visão de tudo.
15. Autenticação em duas etapas obrigatória em contas administrativas.
16. Log de auditoria de quem acessou o quê e quando, sem gravar o dado sensível.
17. Alerta automático para exportações ou acessos em massa fora do padrão.

Continuidade e direitos do titular
18. Backups criptografados, com acesso restrito e retenção definida.
19. O cliente consegue pedir a exclusão da conta e dos dados, alcançando backups, logs e terceiros no prazo legal. Confirme prazo e exceções de guarda em fonte oficial; sem acesso, marque "a confirmar".

#### Regras deste módulo

- Valem para o trabalho sob este módulo; os demais módulos selecionados mantêm as próprias regras.
- Risco fora dos 19 princípios: registre em "Observações fora do escopo" e não aja sobre ele. Não crie melhorias ou refatorações por conta própria.
- Não marque ATENDIDO sem evidência concreta. Controle fora do repositório (painel, infraestrutura, processo) é SEM INFO, com o que precisa ser conferido e por quem.
- Em IMPLEMENTAÇÃO, corrija somente os princípios PARCIAL ou VIOLADO que o usuário aprovou. Sem aprovação no pedido, entregue a tabela e o plano e pergunte quais aplicar.

#### Entrega

1. Tabela: nº | princípio | status (ATENDIDO, PARCIAL, VIOLADO, SEM INFO ou NÃO APLICÁVEL) | evidência (arquivo, trecho ou componente) | risco (alto, médio, baixo).
2. Plano de correção priorizado por risco, só para PARCIAL e VIOLADO.
3. Perguntas pendentes.
4. Observações fora do escopo, apenas listadas.
