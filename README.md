# ⌨️ Keylogger Simulation Lab

> 🛡️ Laboratório educacional em Python para estudar o registro de entradas e entender como identificar e reduzir riscos associados a keyloggers.

⚠️ **Uso responsável:** projeto exclusivamente para estudo em ambiente autorizado. A demonstração será visível e registrará apenas texto fornecido voluntariamente dentro da própria aplicação. Não haverá captura oculta de teclas globais, persistência, ocultação de processos ou envio automático/clandestino de dados.

## 🎯 Objetivos

- 🐍 Entender o fluxo de entrada de dados em uma aplicação Python.
- 📝 Criar um simulador que registre somente texto digitado dentro do próprio programa.
- 🔐 Aprender a armazenar dados de teste com segurança.
- 🔎 Reconhecer indicadores e comportamentos associados a keyloggers.
- 🛡️ Documentar medidas de prevenção, detecção e resposta.

## 📁 Estrutura do projeto

```text
keylogger-simulation/
├── README.md
├── .gitignore
├── SECURITY_ANALYSIS.md
├── src/
└── screenshots/
```

| Arquivo/pasta | Finalidade |
|---|---|
| `src/` | Código-fonte do simulador. |
| `screenshots/` | Capturas de tela que documentam a evolução do projeto. |
| `SECURITY_ANALYSIS.md` | Análise dos riscos e das medidas defensivas. |

## ⚙️ Requisitos

- Python 3.10 ou superior.
- Git.
- Bibliotecas adicionais serão documentadas quando forem necessárias.

## 🧭 Etapas de desenvolvimento

1. **Fundamentos:** compreender o escopo, o fluxo de entrada e os riscos.
2. **Simulador local:** receber texto voluntariamente dentro da aplicação.
3. **Armazenamento:** implementar gravação controlada e tratamento de erros.
4. **Testes:** validar o comportamento com dados fictícios.
5. **Análise defensiva:** registrar sinais de alerta, prevenção e resposta a incidentes.

## 🔒 Segurança

- Execute somente em dispositivos e ambientes sob sua autorização.
- Não digite senhas, dados pessoais ou informações reais durante os testes.
- Nunca publique logs, credenciais, tokens ou chaves.
- O simulador não deve operar em segundo plano nem monitorar outros aplicativos.
- Qualquer compartilhamento de relatório deve ser manual e conter somente dados fictícios.

## 📸 Evidências do projeto

As capturas de tela da criação, desenvolvimento e testes ficam reunidas em `screenshots/`. Use nomes claros e em ordem cronológica.

## 🚧 Status

**Em desenvolvimento.** A estrutura foi simplificada para manter o projeto direto e fácil de acompanhar. Os módulos serão adicionados e testados gradualmente.

## 🧠 Aprendizado esperado

Ao final, a meta é explicar como funciona o registro de entradas em um contexto controlado, reconhecer seus riscos e apresentar medidas defensivas — não criar uma ferramenta de vigilância.
