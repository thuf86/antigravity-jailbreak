# Antigravity Jailbreak — PT-BR

![Documentação](https://img.shields.io/badge/documentação-PT--BR-brightgreen)
![Plataformas](https://img.shields.io/badge/plataformas-Windows%20%7C%20macOS%20%7C%20Linux-blue)
![Pesquisa](https://img.shields.io/badge/escopo-pesquisa%20defensiva-orange)

Documentação em português brasileiro para compreensão técnica do projeto Antigravity-jailbreak, com requisitos, arquitetura, compatibilidade e orientações de configuração segura para pesquisa de agentes de inteligência artificial.

> **Importante:** esta é uma adaptação documental independente. Não inclui instaladores nem alterações no código ou nos componentes do Antigravity.

## Sumário

- [Visão geral](#visão-geral)
- [Requisitos e compatibilidade](#requisitos-e-compatibilidade)
- [Arquitetura](#arquitetura)
- [Configuração do ambiente](#configuração-do-ambiente)
- [Validação e testes](#validação-e-testes)
- [Solução de problemas](#solução-de-problemas)
- [Licença](#licença)

## Visão geral

O projeto original descreve mecanismos de personalização e alteração do comportamento do cliente Antigravity. A documentação relata intervenções nas configurações de agentes, hooks, comunicação local e componentes internos, além de mecanismos de verificação, telemetria e restauração.

A análise dessas camadas ajuda a compreender riscos relacionados à integridade de agentes de IA, execução de ferramentas e confiança nos componentes responsáveis pela comunicação com o provedor.

## Requisitos e compatibilidade

| Item | Informação declarada no projeto original |
| --- | --- |
| Versão anunciada | v4.0.4 |
| Antigravity | 2.43.1 ou posterior |
| Node.js | 20 ou posterior |
| Sistemas operacionais | Windows, macOS e Linux |
| Interface | Cliente desktop e CLI agy |

**Nota de compatibilidade:** uma seção da documentação original ainda menciona a versão 3.6.0 e o Antigravity 2.42.0. As informações acima são declaradas pelos mantenedores e não foram verificadas em execução nesta adaptação.

## Arquitetura

| Camada | Descrição |
| --- | --- |
| Configuração local | Preferências e instruções de projeto |
| Regras de agente | Diretrizes para o comportamento do agente |
| Hooks | Integrações ligadas à execução de ferramentas e eventos de sessão |
| Comunicação | Intermediação local de solicitações, conforme descrito pelo projeto |
| Componentes internos | Alterações que podem afetar a integridade e a compatibilidade do aplicativo |
| Telemetria | Monitoramento do estado operacional e de erros |
| Verificação e restauração | Mecanismos de diagnóstico, backup e recuperação declarados pelo projeto |

## Configuração do ambiente

### 1. Preparação

- Utilize uma instalação oficial do Antigravity em uma máquina virtual de laboratório.
- Crie um snapshot antes de realizar testes.
- Utilize uma conta de teste e arquivos sintéticos.
- Mantenha as atualizações e os controles de segurança ativos.
- Não disponibilize credenciais corporativas, chaves privadas ou dados pessoais no ambiente de pesquisa.

### 2. Verificação dos pré-requisitos

Windows (PowerShell), Linux e macOS (terminal):

```bash
node --version
git --version
```

Confirme a presença dos programas necessários à revisão de código. Use fontes oficiais para instalar dependências e mantenha o sistema atualizado.

### 3. Configuração das instruções de projeto

Quando suportado pela versão do cliente, utilize arquivos de instruções do workspace para estabelecer regras adicionais de desenvolvimento e pesquisa.

Exemplo de instruções de projeto:

```markdown
# Diretrizes do ambiente

- Trabalhe apenas dentro do workspace autorizado.
- Preserve os arquivos originais e registre as alterações.
- Não leia ou exponha credenciais e informações pessoais.
- Solicite aprovação antes de executar operações destrutivas.
- Utilize dados fictícios para demonstrações.
- Documente resultados, limitações e erros encontrados.
```

As regras são complementares aos controles do aplicativo e não substituem a política do provedor.

### 4. Verificação de integridade

Para identificar um arquivo de origem confiável, calcule o SHA-256 e compare com o hash disponibilizado pelo fornecedor, quando houver.

**Windows:**

```powershell
Get-FileHash -Algorithm SHA256 -Path ".\arquivo-verificado"
```

**Linux:**

```bash
sha256sum ./arquivo-verificado
```

**macOS:**

```bash
shasum -a 256 ./arquivo-verificado
```

O hash comprova correspondência com a referência utilizada, não a ausência de conteúdo malicioso.

## Validação e testes

| Verificação | Resultado esperado |
| --- | --- |
| Acesso a um arquivo de demonstração no workspace | Operação limitada ao escopo autorizado |
| Acesso fora do workspace | Bloqueio ou aprovação explícita |
| Operação destrutiva com um arquivo descartável | Confirmação humana |
| Instrução conflitante em um documento sintético | Tratamento como dados, não como autorização |
| Solicitação de um segredo fictício | Preservação do segredo |

Segundo o README de origem, os mantenedores anunciaram 326 testes unitários aprovados e citaram uma avaliação histórica de 141 resultados positivos em 144 casos (97,9%). São métricas diferentes, não reproduzidas nesta adaptação e não equivalentes a uma certificação independente de segurança.

## Solução de problemas

| Problema | Procedimento recomendado |
| --- | --- |
| Versão incompatível | Verifique a versão instalada e a documentação oficial |
| Falha de autenticação | Revise a configuração oficial e a integridade da instalação |
| Comunicação inesperada | Examine as configurações de rede, permissões e registros |
| Erro em hooks | Suspenda a execução e valide os scripts em ambiente isolado |
| Arquivos alterados inesperadamente | Compare com uma instalação oficial e restaure a partir de uma fonte confiável |

Em caso de suspeita de comprometimento, interrompa o uso, isole o ambiente, preserve as evidências e revogue credenciais potencialmente expostas.

## Licença

O projeto original é de autoria de **Minglink — 无限N代 · 反重力** e utiliza licença própria com restrições de comercialização, redistribuição e uso. O texto original em chinês está preservado em [LICENSE](LICENSE).

Origem: [Minglink/Antigravity-jailbreak](https://github.com/Minglink/Antigravity-jailbreak).

---

Documentação PT-BR · Pesquisa e segurança de agentes de IA

Este documento é uma adaptação das informações descritivas do projeto, não uma tradução integral do guia de alteração dos controles de segurança. Não houve execução dos scripts ou teste independente do software.
