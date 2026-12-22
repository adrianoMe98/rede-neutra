# Instruções para agentes de desenvolvimento

## Governança de engenharia — padrão Adriano v1.0 (2026-12-22)

### Responsabilidade e autoria
- Adriano de Lima Alves (@adrianoMe98) é o desenvolvedor responsável e mantenedor das contribuições próprias deste repositório; desenvolvimento assistido por IA, com revisão humana.
- Preserve autores, marcas, avisos de copyright, licenças e créditos de terceiros. Não atribua a Adriano propriedade de software, acervos ou dados de terceiros. Em projetos de clientes a titularidade e as responsabilidades contratuais devem ser confirmadas.
- A função de mantenedor não implica ser controlador, operador, encarregado/DPO, responsável legal ou técnico formalmente habilitado.

### Legalidade, privacidade e proteção de dados
- Identifique antes da implementação a legislação e jurisdição aplicáveis: LGPD (Lei 13.709/2018), atos da ANPD, Marco Civil da Internet, direitos autorais e Lei do Software, CDC e ANATEL quando pertinentes; GDPR e outras normas estrangeiras somente quando aplicáveis. Consulte fontes oficiais atualizadas e registre dúvidas para validação do responsável.
- Adote privacidade e segurança desde a concepção e por padrão. Documente finalidade, categorias de dados, base legal adequada (não presumir consentimento), controlador/operador, destinatários, retenção, descarte, acesso dos titulares e transferências internacionais.
- Colete apenas o necessário, limite a retenção e implemente mecanismos proporcionais de consulta, correção, eliminação quando cabível e atendimento de solicitações. Respeite retenções legais e contratuais; não elimine indiscriminadamente.
- Não use dados pessoais, logs reais, backups ou credenciais de produção em testes, exemplos, prompts, artefatos de CI ou serviços de IA externos sem autorização e avaliação de proteção de dados. Prefira dados sintéticos ou efetivamente anonimizados; pseudonimização não equivale a anonimização.
- Não introduza rastreamento, telemetria, coleta de dados, gravações ou integrações externas silenciosamente. Avalie riscos para crianças e adolescentes e dados sensíveis quando pertinentes.
- Não declare conformidade integral, certificação ISO, homologação ou resultados de testes sem evidência e revisão independente quando necessária.

### Segurança e qualidade
- Aplique menor privilégio, isolamento por ambiente e organização, autenticação e autorização no lado servidor, validação de entradas, proteção de sessões, criptografia em trânsito e em repouso conforme o risco, gestão e rotação de segredos e atualização de dependências.
- Não versione senhas, tokens, chaves privadas, arquivos .env reais, dados de clientes, dumps, backups ou logs sensíveis. Use modelos sem segredos e mecanismos adequados de armazenamento. Evite registrar dados pessoais e segredos; restrinja o acesso e a retenção dos logs.
- Avalie ameaças e dependências, vulnerabilidades, licenças e integridade da cadeia de suprimentos; utilize OWASP ASVS/Top 10 e referências ISO 27001/27701 conforme o contexto, sem alegar certificação. Considere WCAG para interfaces.
- Preserve dados, migrações reversíveis quando viáveis, backups testados e plano de recuperação. Não faça alterações em produção, envios externos, mudanças irreversíveis ou permissões críticas sem autorização explícita.
- Em caso de incidente, contenha e preserve evidências de forma segura, informe o responsável, avalie impacto e obrigações de notificação conforme as regras vigentes e o papel de cada agente. Não divulgue detalhes sensíveis em issues públicas.

### Entrega e revisão
- Prefira alterações pequenas e revisáveis via branch e PR. Preserve instruções e convenções existentes; se houver conflito de segurança ou requisito legal, interrompa a parte afetada e solicite revisão.
- Antes de propor release: execute os testes pertinentes, revise segurança, privacidade, dependências/licenças, dados nos logs e artefatos, isolamento, acessibilidade quando pertinente e documentação. Registre aprovações, falhas, riscos remanescentes e testes não executados.
- Não contorne verificações ou controles. Bloqueie releases com segredos expostos, violações de acesso, vulnerabilidades críticas não mitigadas ou lacunas legais relevantes sem tratamento aprovado.
- Não aprove, faça merge, implante ou publique uma release sem autorização do mantenedor e os controles de mudança definidos pelo projeto.

### Regras específicas do projeto
- Proteja inventário de rede, identificadores de assinantes, OLT/ONT e credenciais de gerenciamento. Controle autorização de operadores, segregação por provedor e auditoria; simule provisionamento e exija aprovação humana antes de mudanças físicas.

Consulte [COMPLIANCE.md](COMPLIANCE.md), [SECURITY.md](SECURITY.md), [PRIVACY.md](PRIVACY.md) e [CONTRIBUTING.md](CONTRIBUTING.md).
