# Auditoria de Privacidade e LGPD

Cruze o que o sistema faz com dados pessoais com o que está documentado e implementado, e aponte o que falta. Não substitui parecer jurídico. AUDITORIA é o padrão; PROPOSTA acrescenta rascunhos e patches revisáveis. Para controles técnicos de segurança, use `auditoria-seguranca`; este prompt aprofunda a parte de privacidade.

Fonte de composição: obtenha a versão completa pela CLI (`get auditoria-privacidade`). Para uso manual, inclua o [contrato comum](shared/contract.md) no lugar do marcador abaixo.

{{CONTRACT}}

## Reconhecimento e inventário

Analise cada app separadamente, pois finalidade e público podem mudar. Faça o inventário de dados pessoais: o que é coletado, finalidade, armazenamento, quem acessa, compartilhamento com terceiros (inclusive IA, analytics, pagamento, mensageria), logs e prazo de guarda. O que não estiver visível no repositório vira pergunta ou "depende de informação"; não presuma.

## Checklist

1. Política de privacidade: reflete o inventário real.
2. Termos de uso: coerentes com as funcionalidades existentes.
3. Prova do aceite: registra quem, quando, qual versão e como.
4. Base legal: uma por finalidade; não presuma consentimento para tudo.
5. Registro das operações de tratamento.
6. Relatório de impacto: avalie se há alto risco e justifique se é necessário.
7. Acordo com fornecedores que tratam dados em nome do sistema.
8. Plano de incidente: detecção, responsáveis, avaliação de risco, comunicação à ANPD e aos titulares nos prazos vigentes, e registro dos incidentes.
9. Canal de contato do titular.
10. Pedidos do titular (acesso, correção, exclusão, portabilidade, revogação): existe fluxo técnico que funcione.
11. Descarte: prazos e exclusão efetiva, incluindo backups, arquivos e terceiros.
12. Crianças e adolescentes: avalie se o serviço é direcionado a eles ou de acesso provável por eles. Se for, verifique as regras aplicáveis e como a idade é aferida; autodeclaração pode não bastar.

Normas e prazos exigem fonte oficial atual (lei, ANPD, órgão competente) e a data da consulta. Sem acesso, marque "a confirmar"; não cite artigo, prazo ou lei de memória como certos. Um documento não pode prometer o que o sistema não faz.

## Evidência e entrega

Tabela: item | tipo (documento, funcionalidade ou processo) | necessidade (obrigatório, condicional, recomendado) com fundamento | status (OK, parcial, falta, não aplicável, depende de informação) | estado da evidência | evidência (arquivo:linha) | risco | ação. Depois, as perguntas em aberto e a ordem de execução.

Em PROPOSTA, textos jurídicos saem marcados como RASCUNHO para revisão de profissional do Direito. Nunca invente razão social, CNPJ, encarregado, prazos ou fornecedores: use `[PREENCHER]`. Centralize em libs o que for comum entre apps (registro de aceite, descarte, pedidos do titular) e liste os consumidores antes de propor alteração.
