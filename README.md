# Keylogger Simulation Lab

Laboratório educacional em Python para estudar, de forma controlada, como funciona o registro de entradas e como ferramentas defensivas podem identificar e reduzir riscos associados a keyloggers.

> **Aviso:** este projeto é exclusivamente para estudo em ambiente autorizado. A implementação será visível e baseada em entradas fornecidas voluntariamente pelo usuário. Não haverá captura oculta de teclas globais, persistência, ocultação de processos ou envio automático/clandestino de dados.

## Objetivos

- Entender o fluxo de entrada de dados em uma aplicação Python.
- Construir um monitor demonstrativo que registre somente texto digitado dentro do próprio programa.
- Aprender a armazenar logs de teste com segurança.
- Identificar indicadores e comportamentos associados a keyloggers.
- Documentar medidas de prevenção, detecção e resposta.

## Estrutura do projeto

```text
keylogger-simulation/
├── README.md
├── .gitignore
├── src/
│   └── keylogger/
│       └── .gitkeep
├── docs/
│   ├── SECURITY_ANALYSIS.md
│   └── .gitkeep
├── tests/
│   └── .gitkeep
├── samples/
│   └── .gitkeep
└── logs/
    └── .gitkeep
```

| Diretório | Finalidade |
|---|---|
| `src/keylogger/` | Código-fonte do simulador visível. |
| `docs/` | Análises técnicas, limitações e documentação defensiva. |
| `tests/` | Testes automatizados. |
| `samples/` | Dados fictícios e não sensíveis para demonstração. |
| `logs/` | Saídas locais de testes; arquivos reais de log não devem ser publicados. |

## Requisitos

- Python 3.10 ou superior (a versão exata será validada durante a implementação).
- Git.
- Bibliotecas adicionais serão listadas em `requirements.txt`, caso sejam necessárias.

## Como o laboratório será desenvolvido

1. **Fundamentos:** compreender o escopo, o fluxo de entrada e os riscos.
2. **Simulador local:** criar uma aplicação que recebe texto voluntariamente e registra eventos apenas dentro dela.
3. **Armazenamento:** implementar gravação controlada, encerramento e tratamento de erros.
4. **Testes:** validar o comportamento com dados fictícios.
5. **Análise defensiva:** documentar sinais de alerta, prevenção e resposta a incidentes.

## Segurança e uso responsável

- Execute somente em dispositivos e ambientes sob sua autorização.
- Não digite senhas, dados pessoais ou informações reais durante os testes.
- Não inclua logs, credenciais, tokens ou chaves no Git.
- O simulador não deve operar em segundo plano nem monitorar outros aplicativos.
- Qualquer compartilhamento de relatório deve ser iniciado manualmente e conter apenas dados fictícios.

## Status

<badge>Em desenvolvimento</badge>

Neste primeiro commit, o repositório contém a estrutura inicial e a documentação do projeto. Os módulos serão adicionados e testados gradualmente.

## Aprendizados esperados

Ao final, o objetivo é conseguir explicar o funcionamento de um registrador de entradas em contexto controlado, reconhecer seus riscos e apresentar medidas defensivas — não criar uma ferramenta de vigilância.
