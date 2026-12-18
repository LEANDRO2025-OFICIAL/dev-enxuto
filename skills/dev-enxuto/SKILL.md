---
name: "dev-enxuto"
description: "Método curto de programação: causa raiz antes de corrigir, teste antes do código, evidência antes de dizer pronto, conferir API na fonte. Use ao escrever, corrigir ou revisar código, depurar um bug ou antes de dizer que algo está pronto. English: lean dev method (root cause first, test first, evidence before claims, verify APIs at the source)."
---

# dev-enxuto

Método curto para escrever, corrigir e revisar código com o mínimo de cerimônia. São 8 regras, cada uma com passos e um critério de "feito". Funciona sozinho; se você usar também a skill `tokens-economy`, a seção 6 aponta para ela.

## Como usar (passo a passo)

1. Identifique o tipo de tarefa: bug (seção 1), funcionalidade nova (2), revisão de código de terceiros (7).
2. Siga a seção do tipo, do início ao fim, sem pular o critério de "feito".
3. Antes de dizer "pronto", passe pela seção 3 (evidência).
4. Antes de abrir PR, passe pela seção 8 (segurança mínima).

Atalho de uma linha: reproduzir, entender, testar, corrigir o mínimo, provar.

## 1. Bug: causa raiz antes de corrigir

Passos:
1. Reproduza: um comando ou teste que falha. Sem reprodução, ainda não é um diagnóstico.
2. Leia o erro inteiro (não só a primeira linha) e o código no caminho dele.
3. Formule UMA hipótese. Teste só ela (um log, um breakpoint, um teste pequeno).
4. Corrija a causa, não o sintoma. Escreva um teste que falharia sem a correção.
5. Rode de novo o comando do passo 1.

Regra das três: três tentativas sem sucesso, pare. Resuma o que sabe, o que descartou e reavalie o desenho. Não chute a quarta.

Checklist:
- [ ] Reprodução registrada (comando ou teste).
- [ ] Hipótese escrita em 1 linha, e confirmada ou descartada.
- [ ] A correção atinge a causa, e não esconde o erro (try/catch vazio, valor padrão, retry cego)?
- [ ] Teste de regressão adicionado.

Exemplo:
> Sintoma: `TypeError: cannot read 'id' of undefined` em `orders.ts:88`.
> Hipótese: `findOrder` devolve `undefined` para pedido cancelado.
> Teste: chamar `findOrder` com id cancelado → confirma.
> Correção: tratar o caso em `findOrder` (retornar erro explícito), não em `orders.ts:88`.

## 2. Funcionalidade: teste antes do código

Passos:
1. Escreva o teste que descreve o comportamento esperado.
2. Rode e veja falhar, pelo motivo certo (não por erro de digitação ou import).
3. Implemente o mínimo para passar.
4. Rode de novo e veja passar.
5. Só então refatore, com o teste verde.

Em código de dinheiro, prazo, regra legal ou permissão, o teste é obrigatório. Protótipo descartável pode pular, dizendo que pulou.

Checklist:
- [ ] O teste falhou antes da implementação.
- [ ] Cobre o caso feliz, um caso de borda e um caso de erro.
- [ ] Implementação mínima, sem recurso que ninguém pediu.

## 3. Evidência antes de dizer "pronto"

Nunca afirme que passou, funciona ou foi corrigido sem ter rodado o comando nesta sessão e lido a saída. Mostre a linha que prova (ex.: "42 passed").

- Rode primeiro só os testes dos arquivos alterados.
- Rode a suíte inteira antes de merge, ou se mais de 1/5 dos testes falhar.
- Sem comando possível (ex.: depende de ambiente que você não tem): diga "não verificável aqui" e explique o que falta.

Formato de fechamento:
> CHECK: `npm test -- orders` → 12 passed, 0 failed.

## 4. Anti-alucinação

- API de biblioteca nova ou versão incerta: conferir na documentação oficial (ou numa ferramenta de documentação, se você tiver uma ligada) antes de usar.
- Nunca inventar função, flag, rota ou variável de ambiente. Se não achou, diga que não achou.
- Lei, artigo ou valor legal no código: só com fonte oficial e vigência conferidas; senão marcar "a conferir".
- Dúvida sobre versão instalada: leia o lockfile ou rode o comando de versão, não presuma.

## 5. Plano só quando vale

- Tarefa de até 3 arquivos: executar direto.
- Maior que isso: plano de 5 a 10 linhas antes de codar (arquivos, passos, como testar).
- Sem documento de design longo.

Modelo de plano:
> Arquivos: `a.ts`, `b.ts`, `a.test.ts`. Passos: 1) teste de `a`; 2) implementar; 3) ligar em `b`. Teste: `npm test -- a`.

## 6. Diff cirúrgico

Mexa só no que a tarefa pede: sem refatoração de carona, sem renomear o que não foi pedido, sem reformatar arquivo inteiro. Termine tudo que a mudança quebra (chamadores, testes, exports). Para escrever código enxuto, sem enfeite, a skill complementar `tokens-economy` (seção 4A) traz o método; esta skill não repete.

Checklist:
- [ ] `git diff` só contém o que a tarefa exige.
- [ ] Nada de arquivo reformatado sem necessidade.
- [ ] Chamadores e testes afetados atualizados.

## 7. Código de terceiros (outra pessoa, outro agente ou outra IA)

1. Ler o diff inteiro.
2. Rodar testes e lint localmente.
3. Procurar: segredo no código, SQL sem parâmetro, rota sem autenticação, dado pessoal em log.
4. Nunca aceitar pela palavra de quem entregou: "testado" só vale com a saída do teste.

## 8. Segurança mínima em todo PR

- [ ] Sem segredo no código nem no log.
- [ ] Entrada validada na fronteira.
- [ ] Consulta parametrizada.
- [ ] Autorização checada no servidor, não só na interface.
- [ ] Sem dado pessoal em log.

Antes de publicar, rode a revisão de segurança que sua ferramenta oferecer (ex.: `/security-review` no Claude Code) e, em núcleo crítico, uma auditoria completa (a skill `auditoria-seguranca-pesada`, deste mesmo conjunto, serve).

## Limites honestos

- É um método em texto: o modelo pode se esquecer dele em sessões longas. Se notar, diga "siga o dev-enxuto".
- Não executa nada por conta própria: quem roda testes é o agente, com as permissões que você deu.
- Não substitui revisão humana em código crítico.
