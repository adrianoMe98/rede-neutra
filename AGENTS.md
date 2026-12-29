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

## Fluxo colaborativo de desenvolvimento com IA — v1.0

Este é o fluxo de trabalho adotado pelo mantenedor. As regras específicas de segurança, privacidade, licenciamento, ambiente e aprovação deste projeto continuam válidas; esta seção não amplia permissões nem substitui essas regras.

### Papéis e responsabilidades

- **Codex (agente principal):** analisa requisitos e arquitetura, implementa código, backend, banco, APIs, infraestrutura, automação, CI/CD e documentação; executa testes e corrige os achados da revisão. Não presume autorização para publicar ou implantar.
- **Antigravity (revisor independente):** por padrão revisa o diff e o commit indicado em modo somente leitura. Avalia funcionalidade, segurança, privacidade, desempenho, acessibilidade, UI/UX, arquitetura e regressões; sugere correções e testes. Pode implementar uma tarefa independente (por exemplo, UI/UX) somente quando atribuída explicitamente, em um checkout isolado, respeitando as mesmas regras e limites.
- **Dorothy (coordenação):** organiza prioridades, requisitos e critérios de aceite, acompanha issues, PRs, CI e evidências disponíveis no GitHub e prepara handoffs. Só altera arquivos, branches ou outros recursos quando solicitado e autorizado; não presume acesso ao checkout local nem comunicação automática entre agentes.
- **Adriano (mantenedor):** decide escopo, arquitetura, prioridades e riscos; revisa e autoriza merge, publicação e deploy. A aprovação de uma tarefa de desenvolvimento não autoriza automaticamente ações em produção.

### Processo de entrega

1. Antes de iniciar, leia este arquivo, instruções aninhadas e documentação relevante. Confirme repositório, branch, commit, diretório de trabalho, ambiente (DEV/STAGING/PROD), escopo e critérios de aceite.
2. Codex implementa em branch de tarefa, mantendo alterações pequenas e revisáveis. Preserve trabalho preexistente; não descarte mudanças de outro agente ou do mantenedor.
3. Registre o commit e o diff de revisão. Antigravity revisa a versão exata; durante revisão não modifique arquivos, não faça push, merge ou deploy. Entregue achados priorizados por gravidade, arquivo/linha, impacto, evidência, correção sugerida e teste. Diferencie observação, hipótese e falha reproduzida.
4. Codex analisa os achados, corrige o que for pertinente, solicita decisão do mantenedor quando necessário e repete os testes. Não aplique sugestões automaticamente se contrariarem regras de segurança, escopo ou compatibilidade.
5. Git e PR são o registro versionado. CI aprovada e revisão de IA são evidências, não substituem revisão humana ou homologação. Apenas o mantenedor autoriza merge, release e deploy; registre pendências e rollback conforme o projeto.

### Isolamento, handoff e segurança

- Um único agente escreve em cada checkout por vez. Para desenvolvimento paralelo, quando autorizado e compatível com as regras do projeto, use branches e diretórios distintos (Git worktree ou clones separados), com ownership de arquivos definido. Não crie worktrees automaticamente onde houver restrição; se não houver isolamento, trabalhe em sequência.
- Não faça rebase, reset destrutivo, force-push, descarte de arquivos ou mudança de branch com alterações alheias sem autorização. Verifique o diff antes de commit e coordene conflitos com o mantenedor.
- Ao trocar de agente, registre um resumo em PT-BR: projeto, branch/commit, objetivo, arquivos alterados, decisões, testes executados/resultado, testes não executados/motivo, riscos, PR e próximo passo. Não copie logs brutos, segredos, dados de clientes, configurações reais ou material proprietário para serviços não autorizados.
- Valide no ambiente correto: versões do runtime, dependências, acesso ao Docker ou banco de teste e comandos oficiais do projeto; não confunda revisão estática, CI e teste real. Se não conseguir executar um teste, diga por quê e deixe o teste pendente, sem alegar aprovação.
- Use dados sintéticos em desenvolvimento e revisão. Em repositórios públicos, não publique achados sensíveis, código proprietário não autorizado, evidências privadas, artefatos ou segredos. Faça esse diagnóstico localmente e use destino privado aprovado para publicação. Mantenha o escopo de acesso mínimo e preserve as licenças de terceiros.
- Este fluxo é orientação de trabalho, não um mecanismo de controle de acesso ou certificação. Confirme em sessão nova que cada agente leu as instruções efetivas do checkout; se houver override, instruções aninhadas ou conflito, preserve os requisitos mais restritivos e solicite esclarecimento quando necessário.
