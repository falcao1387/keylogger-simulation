# Análise defensiva: keyloggers

## O que é

Um keylogger é um mecanismo que registra entradas de teclado. Dependendo da implementação, pode ser usado para diagnóstico autorizado ou abuso, como captura de credenciais e informações privadas.

## Riscos

- Exposição de senhas, mensagens e dados pessoais.
- Comprometimento de contas quando credenciais são reutilizadas.
- Coleta de informações sem conhecimento ou consentimento do usuário.

## Sinais que merecem investigação

- Processos desconhecidos com comportamento incomum.
- Aplicativos solicitando permissões de acessibilidade ou entrada sem justificativa.
- Conexões de rede inesperadas associadas a programas desconhecidos.
- Alertas do antivírus/EDR e alterações não autorizadas no sistema.

Um sinal isolado não comprova a presença de um keylogger; investigue contexto, origem e evidências.

## Medidas de prevenção

- Manter sistema e aplicativos atualizados.
- Instalar software somente de fontes confiáveis.
- Usar antivírus/EDR e firewall.
- Aplicar menor privilégio e revisar permissões.
- Ativar autenticação multifator e evitar reutilização de senhas.

## Resposta inicial

1. Desconectar o dispositivo da rede se houver suspeita concreta de comprometimento.
2. Evitar digitar novas credenciais no dispositivo suspeito.
3. Executar uma verificação com ferramenta de segurança confiável.
4. A partir de um dispositivo limpo, trocar credenciais potencialmente expostas e revogar sessões.
5. Preservar evidências e procurar suporte técnico quando necessário.

## Escopo deste laboratório

A demonstração será limitada a texto digitado voluntariamente dentro da própria aplicação. Não será implementada captura global/oculta, persistência, evasão, ocultação ou exfiltração automática.
