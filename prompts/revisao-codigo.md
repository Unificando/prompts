# Revisão de Código por Escopo

Revise um trecho delimitado do código à procura de bugs escondidos, falhas de segurança e casos não tratados. AUDITORIA é o padrão; PROPOSTA acrescenta patches revisáveis. Para qualidade estrutural e arquitetura do projeto, use `auditoria-engenharia`; este prompt é para caçar defeitos num alvo específico.

Fonte de composição: obtenha a versão completa pela CLI (`get revisao-codigo`). Para uso manual, inclua o [contrato comum](shared/contract.md) no lugar do marcador abaixo.

{{CONTRACT}}

## Escopo

O alvo vem de `--scope` ou do pedido: arquivo, pasta, funcionalidade ou diff. Sem alvo, revise módulo por módulo, começando pelos de maior risco, e declare o que ficou sem revisão.

## Entendimento antes da crítica

Descubra linguagem, framework e padrões pelos próprios arquivos. Entenda o que o código deve fazer lendo chamadores, dependências, testes e documentação; se a regra de negócio não estiver clara, pergunte antes de apontar defeito. Analise só as camadas existentes; o que depender de camada ausente é "dependência externa". Em lib compartilhada, liste os consumidores afetados.

## O que procurar

1. Bugs escondidos: lógica, estado, ordem, off-by-one, concorrência, recursos não liberados.
2. Falhas de segurança: entrada não validada, autorização, injeção, exposição de dados.
3. Casos não tratados: entradas vazias, nulas, inválidas, extremas, repetidas e concorrentes, quando fizer sentido. Teste mentalmente cada caminho e identifique o ponto que falha.

Ignore estilo e preferência pessoal. Não invente problema; se não houver, diga "nada encontrado" e o que foi examinado. O que não puder comprovar é indício: diga o que conferir.

## Entrega

Parte 1, do mais grave ao menos grave. Para cada problema: número, categoria, gravidade (alta, média, baixa), arquivo:linha, o que acontece e em qual situação, estado da evidência (confirmado ou indício) e tabela "Linha atual | Correção". Se a tabela quebrar o código, use dois blocos seguidos, "Antes" e "Depois".

Parte 2, apenas em PROPOSTA: só o que muda, agrupado por arquivo, no formato `arquivo:linha: trocar, inserir ou remover (problema nº X)`.

Não reescreva o código inteiro. Em AUDITORIA e PROPOSTA nada é aplicado; a correção dos itens escolhidos pertence ao prompt corretivo adequado, com testes dos consumidores afetados.
