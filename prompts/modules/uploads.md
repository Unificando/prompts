## Módulo: uploads

### Upload seguro de arquivos

Mapeie todos os pontos que recebem, processam, armazenam e entregam arquivos. A validação que vale é a do servidor; a do cliente só melhora a experiência. Sem servidor no repositório, nenhuma proteção é presumida: marque "dependência externa" e descreva o que o servidor precisa garantir. Sem upload algum, informe e encerre o módulo.

1. SVG com código ativo: sanitizar ou rejeitar; nunca servir de forma que execute script na origem da aplicação.
2. Conteúdo disfarçado (executável com extensão .jpeg): valide o conteúdo real (assinatura e decodificação), não só extensão e tipo declarado; armazene sem permissão de execução.
3. Arquivo compactado malicioso: limite tamanho expandido, taxa de compressão, número de arquivos, profundidade e tempo; rejeite caminhos com `..` ou absolutos (path traversal).
4. Imagem gigante: confira dimensões e total de pixels antes de decodificar; limite memória.
5. Metadados de localização (GPS): remova antes de armazenar ou publicar, preservando a orientação correta.
6. Uso como hospedagem gratuita: autenticação, cota, limite de requisições e de tamanho, expiração de órfãos e controle de acesso aos links.
7. PDF com formulário ou link de phishing: reduza o risco (download em vez de exibição na origem principal, domínio isolado, denúncia e remoção). Declare o que não dá para detectar automaticamente.
8. Varredura de malware: avalie se é necessária ao risco e onde roda; ausência de antivírus não é achado por si só.

Limites numéricos devem ser configuráveis; proponha valores e justifique, sem inventar números como fato. Prefira bibliotecas mantidas à validação artesanal. Teste só em ambiente local, com arquivos inofensivos que comprovem a proteção; não use arquivos realmente maliciosos. Em monorepo, concentre regras e limites numa lib compartilhada, sem expor ao cliente segredos ou código exclusivo de servidor.

Em IMPLEMENTAÇÃO, corrija neste módulo somente os itens que o usuário aprovou. Sem aprovação no pedido, entregue o diagnóstico e a correção proposta para cada item e pergunte quais aplicar. Os demais módulos selecionados mantêm as próprias regras.
