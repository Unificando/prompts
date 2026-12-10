# Auditoria de Resiliência e Interrupções

Verifique se o sistema preserva dados e estado, e não duplica operações, quando o uso é interrompido (ligação, bloqueio de tela, troca de app, perda de rede, sessão expirada). AUDITORIA é o padrão; PROPOSTA acrescenta patches revisáveis. Implementação pertence ao prompt corretivo adequado (ex.: `frontend`, `backend`).

Fonte de composição: obtenha a versão completa pela CLI (`get auditoria-resiliencia`). Para uso manual, inclua o [contrato comum](shared/contract.md) no lugar do marcador abaixo.

{{CONTRACT}}

## Reconhecimento

Identifique a plataforma (web, PWA, mobile, desktop) pelos arquivos, sem presumir, e as camadas existentes. Liste apps, serviços e libs compartilhadas com seus consumidores. O que depender de uma camada ausente do repositório é "Dependência externa": descreva o que ela precisa garantir. Itens pensados para mobile nativo recebem o equivalente da plataforma detectada; se não houver equivalente, são não aplicáveis.

## Checklist

1. Ligação durante o pagamento: o pagamento sobrevive à perda de foco, sem cobrança duplicada e com status consultável no servidor (idempotência).
2. Bateria acaba ao salvar: gravação atômica, rascunho persistido e retomada. Não dependa de evento de fechamento.
3. Troca de app/aba durante upload: o envio continua, retoma ou avisa com clareza.
4. Sair para copiar um código: ao voltar, tela, campos e prazo do código seguem válidos.
5. Tela bloqueia durante vídeo/áudio: posição salva e reprodução retomada corretamente.
6. Biometria ou método principal de acesso falha: existe alternativa. Sem biometria, não aplicável.
7. Economia de energia: nada crítico depende de timer, animação, autoplay ou tarefa em segundo plano.
8. Interrupção de áudio e foco (alarme, chamada): não quebra o fluxo.
9. Perda momentânea de foco (painel do sistema, janela sobreposta): não reinicia o fluxo nem dispara ações.
10. Notificação ou overlay sobre o botão: toque perdido ou repetido não causa ação errada nem duplicada.
11. App ou aba descartados em segundo plano: estado restaurado na reabertura.
12. Retorno dias depois: sessão expirada, dados velhos e versão nova do app são tratados sem perder o que o usuário digitou.

Comportamento que só se comprova em aparelho ou rede reais fica como não verificado, com o teste manual necessário. Ausência de tratamento no código não prova falha se o framework ou o servidor o oferecem; procure antes.

## Evidência e entrega

Tabela: item | status do controle (OK, parcial, falta, não aplicável, dependência externa) | estado da evidência | evidência (arquivo:linha) | risco | correção proposta | como testar. Depois, a ordem de correção por risco e o que não foi verificado.

Se a mesma falha aparecer em vários apps, proponha a correção na lib compartilhada e liste os consumidores afetados. Não adicione itens fora do checklist; se notar algo grave, registre como observação, sem implementar.
