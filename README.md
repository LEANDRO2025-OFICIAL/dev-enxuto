<div align="center">

# dev-enxuto

**Método curto de programação para Claude Code: causa raiz antes de corrigir, teste antes do código e evidência antes de dizer "pronto".**

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](CHANGELOG.md)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-orange.svg)](https://code.claude.com/docs/en/skills)
[![No network](https://img.shields.io/badge/network-none-lightgrey.svg)](SECURITY.md)
[![Validar](https://github.com/LEANDRO2025-OFICIAL/dev-enxuto/actions/workflows/validar.yml/badge.svg)](https://github.com/LEANDRO2025-OFICIAL/dev-enxuto/actions/workflows/validar.yml)

[English](README.en.md) · [Instalar / Install](#instalação-em-um-comando) · [SKILL.md](skills/dev-enxuto/SKILL.md)

</div>

---

## O que resolve

- O agente "corrige" sem reproduzir o bug e troca um sintoma por outro.
- Código novo sem teste que falhe primeiro.
- "Pronto, funciona" dito sem rodar nada.
- APIs e flags inventadas por falta de conferir a documentação.
- Diffs com refatoração de carona que ninguém pediu.

## Antes e depois

Pedido: "o endpoint /orders quebra para pedido cancelado".

**Antes**:
> Adicionei um try/catch em volta da linha e um valor padrão. Deve funcionar agora.

**Depois** (com a skill):
> Reproduzido: `npm test -- orders` falha com `TypeError` em `orders.ts:88`.
> Causa: `findOrder` devolve `undefined` para pedido cancelado.
> Teste de regressão adicionado; correção em `findOrder`.
> CHECK: `npm test -- orders` → 13 passed.

*Exemplo ilustrativo de formato.*

## Instalação em um comando

Escolha uma opção. Nenhuma baixa nada além deste repositório.

**Opção A: plugin do Claude Code (marketplace)**

```
/plugin marketplace add LEANDRO2025-OFICIAL/dev-enxuto
/plugin install dev-enxuto@ls-agi-dev-enxuto
```

Pela linha de comando: `claude plugin marketplace add LEANDRO2025-OFICIAL/dev-enxuto` e `claude plugin install dev-enxuto@ls-agi-dev-enxuto`. Como plugin, a skill aparece com o prefixo do plugin (`/dev-enxuto:dev-enxuto`), e o Claude também a aciona pelo gatilho da descrição.

**Opção B: script (Linux e macOS)**

```bash
git clone https://github.com/LEANDRO2025-OFICIAL/dev-enxuto.git && cd dev-enxuto && ./install.sh
```

**Opção B: script (Windows, PowerShell)**

```powershell
git clone https://github.com/LEANDRO2025-OFICIAL/dev-enxuto.git; cd dev-enxuto; powershell -ExecutionPolicy Bypass -File .\install.ps1
```

O script copia `skills/dev-enxuto` para `~/.claude/skills/dev-enxuto`. É idempotente (pode rodar várias vezes), não usa sudo, não usa rede e faz backup de uma cópia anterior que não seja dele.

Opções: `--dry-run` (só mostra), `--dir DIR` (outra pasta de skills), `--uninstall` (desinstala). Windows: `-DryRun`, `-Dir`, `-Uninstall`.

**Opção C: instalação manual (sem rodar script)**

```bash
mkdir -p ~/.claude/skills/dev-enxuto
cp -R skills/dev-enxuto/. ~/.claude/skills/dev-enxuto/
```

Windows (PowerShell): `New-Item -ItemType Directory -Force $HOME\.claude\skills\dev-enxuto; Copy-Item -Recurse -Force skills\dev-enxuto\* $HOME\.claude\skills\dev-enxuto`

Para desinstalar manualmente, apague a pasta `~/.claude/skills/dev-enxuto`. Reinicie o Claude Code ou abra uma nova sessão para carregar a skill.

## Uso passo a passo

1. Instale (acima) e abra o Claude Code.
2. Confira que a skill carregou: ela deve aparecer na lista de skills do Claude Code.
3. Use um destes comandos ou prompts:

1. **`corrija este bug seguindo o dev-enxuto: o login retorna 500 com e-mail em maiúsculas`**
   Reproduz, formula uma hipótese, corrige a causa, adiciona o teste e fecha com a linha CHECK.
2. **`implemente a exportação em CSV seguindo o dev-enxuto`**
   Escreve o teste primeiro, vê falhar, implementa o mínimo e prova que passa.
3. **`revise este diff seguindo o dev-enxuto, seção 7 e 8`**
   Lê o diff inteiro, roda testes e lint e procura segredo, SQL sem parâmetro, rota sem autenticação e dado pessoal em log.

4. Leia o checklist no fim da tarefa e, se preferir, ajuste o `SKILL.md` ao seu fluxo (é um arquivo de texto).

## Perguntas frequentes

**Precisa de TDD rígido sempre?**
Não. Protótipo descartável pode pular o teste, desde que o agente diga que pulou. Em código de dinheiro, prazo, regra legal ou permissão, o teste é obrigatório.

**Por que "três tentativas"?**
Depois de três correções sem sucesso, a skill manda parar e reavaliar o desenho em vez de chutar a quarta.

**Funciona com qualquer linguagem?**
Sim, o método é agnóstico. Os comandos de exemplo (npm test) são só ilustração.

**Substitui outras skills de método?**
É uma alternativa mais curta. Você pode usar junto ou no lugar; veja os créditos.

**Como desativo?**
`./install.sh --uninstall`, ou diga ao agente para ignorar a skill na sessão.

## Segurança

- **O que faz:** a skill é só texto (`SKILL.md`) que instrui o agente. Os instaladores só copiam arquivos deste repositório para `~/.claude/skills/`.
- **O que não faz:** não faz chamada de rede, não tem telemetria, não pede nem envia segredos, não usa sudo, não instala pacotes.
- **Boa prática:** leia o `SKILL.md` e o `install.sh` antes de rodar. Uma skill é instrução para o agente, e por isso pode carregar prompt injection se vier de fonte não confiável.
- Vulnerabilidades: veja [SECURITY.md](SECURITY.md).

## Créditos e licenças

O método condensa ideias de práticas conhecidas (depuração sistemática, TDD, verificação antes de afirmar conclusão). A regra das três correções falhas, o teste primeiro e "evidência antes de afirmações" correspondem a conceitos das skills do projeto **Superpowers** (https://github.com/obra/superpowers), licença MIT, Copyright (c) 2025 Jesse Vincent. O texto aqui é redação própria, sem cópia literal, mas por cortesia e prudência a atribuição e a licença MIT constam em [NOTICE.md](NOTICE.md).

Licença do repositório: MIT, Copyright (c) 2026 LS AGI Brasil. Veja [LICENSE](LICENSE).

## Como contribuir

Issues e pull requests são bem-vindos. Veja [CONTRIBUTING.md](CONTRIBUTING.md) e os modelos de issue. O histórico de versões está no [CHANGELOG.md](CHANGELOG.md).

## Gostou? Dê uma estrela

Se a skill economizou seu tempo, uma estrela no repositório ajuda outras pessoas a encontrá-la. Conte nos issues como você a usa.

⭐ **[Dar uma estrela](https://github.com/LEANDRO2025-OFICIAL/dev-enxuto)**

<sub>Mantido pela LS AGI Brasil.</sub>
