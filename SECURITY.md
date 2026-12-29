# Política de segurança do desenvolvimento

## Comunicação de vulnerabilidades
Não publique credenciais, dados de clientes, exploits ou detalhes de incidentes em issues públicas. Informe o mantenedor por um canal privado previamente verificado, com descrição mínima, versão, impacto e passos de reprodução em ambiente de teste. Não existe canal público dedicado ou prazo de resposta prometido por este documento; o mantenedor deverá defini-los antes de divulgação de produto.

## Controles mínimos a verificar
- Menor privilégio, autenticação/autorização, segregação, TLS e gestão segura de segredos.
- Dependências e imagens verificadas, atualização, análise de vulnerabilidades, licenças e revisão de código.
- Logs minimizados, backups protegidos, restauração validada e procedimento de incidentes.
- Testes autorizados em ambiente isolado; nenhuma ação em produção sem aprovação.

## Prioridade deste projeto
- Proteja inventário de rede, identificadores de assinantes, OLT/ONT e credenciais de gerenciamento. Controle autorização de operadores, segregação por provedor e auditoria; simule provisionamento e exija aprovação humana antes de mudanças físicas.

O documento estabelece expectativas, não confirma implementação nem versões suportadas. Registre o estado real dos controles em cada release.
