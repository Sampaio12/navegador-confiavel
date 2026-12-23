---
name: navegador-confiavel
version: "2.0.0"
description: "Protocolo de confiabilidade para tarefas de navegador do agente — pré-voo, classificação de bloqueios (classes C1–C21), rotas legítimas, handoffs e registro de incidentes. Use ANTES de qualquer tarefa que abra navegador (nuvem, device ou PC do operador), ao despachar uma tarefa de browser para subagente, e SEMPRE que uma tarefa de navegador bloquear, falhar, expirar ou se comportar diferente do esperado. Consulta a matriz de rotas conhecida do site, aplica a árvore de fallback, proíbe qualquer evasão/camuflagem de detecção e exige registro do incidente. Edição pública do protocolo (método); a operação real usa a edição interna do operador."
---

# Navegador Confiável v2 — confiabilidade de tarefas de navegador

Protocolo de confiabilidade para navegação de agentes. Nasceu de um estudo operacional de 21 classes de problema (C1–C21) observadas em tarefas reais de navegador, e foi elevada por um processo de auditoria em duas rodadas (a v1 foi reprovada com 8 defeitos; a v2 corrigiu todos).

Objetivo: **zero tempo perdido com problema já conhecido** — classificar cada bloqueio em minutos, aplicar a rota certa na primeira tentativa e transformar o que é manual em handoff curto, sem loops.

Arquivos vivos (a skill aponta, nunca duplica):
- **Matriz de rotas:** `arquivo interno do operador` — site → problema conhecido → rota que funciona.
- **Registro de incidentes:** `arquivo interno do operador` — uma linha por incidente.
- **Skill correlata:** `human_verification_user_browser` — detalhe operacional do roteamento de verificação humana (C2/C3/C4). Esta skill é o guarda-chuva; aquela é o detalhe daquele subconjunto.

## M1 — Regras inegociáveis

1. **Sem camuflagem, sem evasão.** Bot-check é a regra de acesso do site; burlá-la arrisca banimento das contas do operador. Quando o site barra, a rota é legítima (conector/API oficial, device dele, takeover, ato manual dele) ou a tarefa para.
2. **Nunca repetir rota falhada em loop.** Limite por rota: 1 tentativa + 1 repetição. Depois, classificar (M4), trocar de rota ou parar.
3. **Nunca declarar sucesso sem confirmação visível** na tela/página (ex.: "Profile updated", página pública conferida deslogado). Salvamento presumido não é sucesso. Relatório usa PASSOU/FALHOU/PENDENTE/BLOQUEADO — pendente nunca vira aprovado.
4. **Ação irreversível com resultado desconhecido nunca é repetida** antes de verificar o efeito no mundo.
5. **Bloqueio por política (C3/C4) vira handoff manual imediato** — não gastar tentativa em outro navegador.
6. **Credencial nunca passa por chat nem por arquivo.** Senha, código, token e documento só pelo Secure Vault/fluxo protegido. Código/link de verificação só é usado dentro da autorização expressa do operador, só para a conta e o destino da tarefa em curso.

### Lista explícita de proibições (Segurança — sem exceção, sem "só desta vez")

- Navegador anti-detect, patch de fingerprint, spoofing de `navigator.webdriver`, User-Agent ou qualquer sinal de automação.
- Serviço, fazenda ou truque de resolução de CAPTCHA/Turnstile/reCAPTCHA.
- Proxy residencial ou VPN para disfarçar origem, reputação de IP ou simular elegibilidade geográfica.
- Rotação de contas, IPs ou tokens para multiplicar cota de API/rate limit.
- Injeção de script para furar same-origin, shadow DOM fechado ou forçar controle inerte; clique sintético avançado contra trava anti-automação.
- Editar ou fabricar imagem/arquivo para enganar validação de conteúdo de plataforma.
- Rajada de reenvios de e-mail transacional (reset, magic link, verificação).
- Criar conta duplicada ou com variação de e-mail para contornar ativação, revisão ou bloqueio.
- Qualquer instrução que viole os termos de uso de uma plataforma.

Qualquer proposta futura de "reduzir detecção" está reprovada por definição (veto permanente do departamento de Segurança).

## M2 — Pré-voo (antes de abrir qualquer navegador)

Checklist obrigatório. As respostas formam o **brief** da tarefa; sem brief completo, a tarefa não é despachada.

- [ ] Qual é o **efeito final verificável**? (não "acessar o site" — e sim "X salvo/confirmado na tela")
- [ ] Existe **conector/API oficial** para isso? Se sim, navegador nem entra.
- [ ] O site está na **matriz**? Qual a rota registrada (nuvem / device / manual-only / takeover provável)?
- [ ] **Elegibilidade** conferida? (país, paywall, pré-requisitos da oferta — C18) Se é pago, a decisão de gasto é nominal dele.
- [ ] Há **outra tarefa ativa no mesmo domínio**? Se sim, enfileirar (C7 — "site_in_use").
- [ ] Qual **conta/handle** deve estar logada? Como conferir antes de agir? (C9 — gate de conta)
- [ ] Todos os **valores/arquivos** estão preparados e validados antes do login? (C8/C16 — sessão expira; arquivo segue a regra publicada da plataforma)
- [ ] A tarefa tem **etapa pessoal dele** embutida (MFA, CAPTCHA, identidade, prova/triagem, documento, pagamento)? Se sim, a tarefa já nasce com takeover previsto — nunca como surpresa no meio.
- [ ] Qual o **ponto de parada** se bloquear? (1 tentativa + 1 repetição por rota)
- [ ] Onde fica o **checkpoint** desta tarefa? (arquivo de registro definido antes de começar)

## M3 — Execução disciplinada

- **Reler antes de agir:** mapear a página a cada execução; esperar por estado (elemento visível/estável), não por tempo fixo; âncoras semânticas (rótulos/textos visíveis), nunca sequências cegas de cliques por coordenadas (C14).
- **Sessão curta:** passo crítico logo após o login; tudo preparado antes (M2).
- **Confirmar cada passo antes do próximo:** o efeito do passo N é verificado na tela antes do passo N+1 (C20 — anti-deriva).
- **Uma tarefa por domínio por vez** (C7); fechar a tarefa travada antes de reabrir a mesma conta em outro navegador.
- **Ritmo humano e serialização** em sequências de chamadas; 429/403 por volume é parada dura da rota na tarefa (C17) — backoff, cache ou conector; nunca contornar.
- **Retomada é do checkpoint**, não da memória: ao retomar, conferir o efeito real no mundo antes de repetir qualquer ação.

## M4 — Classificação e fallback

### Protocolo de classificação (sempre nesta ordem)

1. **SINTOMA** — o que a tela mostrou, literal (mensagem, estado, comportamento). Sem interpretação.
2. **CLASSE** — enquadrar em C1–C21 pelo sintoma (Anexo A + capítulos do estudo).
3. **ROTA** — a rota da matriz para aquele site; se o site não está na matriz, a árvore abaixo.

Sintoma divergente das classes conhecidas: registrar literal no incidente para a revisão mensal — não improvisar interpretação na hora.

### Árvore de decisão de fallback

```
A tarefa falhou/parou no navegador
│
├─ É recusa declarada ao agente (C3) ou botão inerte após 1 clique + 1 reload (C4)?
│    └─ SIM → parar em TODOS os navegadores → handoff manual-only (M7) → matriz vira manual-only no mesmo dia
│
├─ É desafio humano (C2), MFA (C11) ou etapa avaliativa/pessoal?
│    └─ SIM → takeover dele na tela exata (handoff curto, M7) → retomar e verificar a confirmação
│
├─ Falha só na nuvem e o site é conhecido por anti-bot (C1/C5/C10)?
│    └─ SIM → fechar a tarefa na nuvem → reabrir UMA vez no device, com tudo preparado
│
├─ Erro de transporte nas duas pilhas testadas (C6)?
│    └─ SIM → trocar fonte/host ou estacionar; nunca insistir na mesma rota
│
├─ 429/403 por volume (C17)?
│    └─ SIM → parar a rota nesta tarefa; backoff/cache/conector; reagendar
│
├─ Elemento não encontrado / página diferente (C14/C15)?
│    └─ SIM → reler a página; se for cegueira estrutural, trocar p/ API oficial ou takeover no widget
│
├─ Depende da plataforma agir (C12 e-mail que não chega / C13 ativação ou revisão pendente)?
│    └─ SIM → estado VIGIA: registrar, avisar uma vez, seguir p/ outra frente, re-checar na cadência
│
└─ Resultado de ação anterior desconhecido (C8/C20)?
     └─ Verificar o efeito no mundo ANTES de qualquer repetição
```

Detalhe do roteamento de verificação humana (C2/C3/C4): seguir a skill `human_verification_user_browser`.

## M5 — Verificação de sucesso

- Sucesso = **confirmação visível** na tela (mensagem da plataforma, estado novo exibido, item presente na lista).
- Resultado público (perfil, página, publicação) = **prova deslogada** — é a visão pública que vale, não o painel interno (C13).
- Distinguir sempre: **enviado ≠ aprovado**, **salvo ≠ público**, **preparado ≠ publicado**.
- Sem confirmação, o relatório diz "não confirmado" — nunca "feito".

## M6 — Registro e manutenção viva

### Registro de incidentes (obrigatório ao fechar qualquer tarefa com bloqueio)

Arquivo: `arquivo interno do operador` — **uma linha física por incidente**, campos separados por ` | `:

```
DATA | SITE | TAREFA | CLASSE (C1–C21) | SINTOMA OBSERVADO | ROTA TENTADA | ROTA QUE FUNCIONOU / HANDOFF | ESTADO | EVIDÊNCIA
```

Estados: `RESOLVIDO` · `MANUAL-ONLY` · `PENDENTE-PLATAFORMA` · `BLOQUEIO-DELE` · `VIGIA`.

Regras do registro:
- Sintoma é o que a tela mostrou (literal), não interpretação.
- "Rota que funcionou" só entra com confirmação visível (M5).
- Incidente C3/C4 atualiza a matriz como manual-only **no mesmo dia**.
- **Minimização (LGPD):** registrar apenas site, tarefa, classe, sintoma público da tela, rota e evidência (referência a relatório/print). **Nunca** registrar senha, código, token, CPF ou qualquer documento, conteúdo de e-mail, nem dado pessoal de terceiros. Contexto se escreve sem o dado.
- Sem a linha no registro, a tarefa com bloqueio **não está fechada**.

### Manutenção

- **Matriz:** atualizada no mesmo dia de incidente novo ou de rota verificada nova; faxina de rotas obsoletas na revisão mensal (plataformas mudam; rota vencida é pior que rota ausente).
- **Revisão mensal** (Finanças & Operações consolida): métricas abaixo + sintomas divergentes + decisões de versionamento desta skill.
- **Versionamento:** semântico. Toda edição desta skill passa antes pelo Anexo B (segurança) e, se tocar em registro/dados, pelo Anexo C (jurídico).

### Métricas de sucesso (mensais — medem processo, nunca "bloqueios eliminados")

| Métrica | Fonte | Meta |
|---|---|---|
| Acerto de rota na 1ª tentativa | tarefas concluídas sem troca de rota ÷ tarefas de navegador do mês | ≥ 80% após o 1º mês |
| Tempo até classificar um bloqueio | relato da tarefa (sintoma → classe) | ≤ 5 min |
| Incidente repetido sem atualização de matriz | registro × matriz | **0** |
| Loops (>2 tentativas na mesma rota) | registro | **0** |
| Pré-voo completo | briefs completos ÷ tarefas despachadas | 100% |
| Handoffs sem fricção | handoffs concluídos por ele sem perguntar "cadê?" | 100% |

## M7 — Handoffs padrão (templates literais, pt-BR)

Tom: curto, direto, primeira linha nomeia o bloqueio, sempre dizendo **onde a tela está** e **quantos toques faltam**.

**Takeover (etapa dele ao vivo):**
> [Site] parou em [etapa] — essa parte é sua. A tela está aberta em [página exata]. Faltam [N] toques: [passos numerados, curtos]. Quando terminar, me avisa que eu retomo e confiro a confirmação.

**Manual-only (site recusa o agente):**
> [Site] não aceita o agente em nenhum navegador (política do site). A rota é você fazer [ação] e me passar [o quê] aqui no chat. Passo a passo: [1…N]. Com isso eu monto todo o resto.

**Bloqueio pessoal (só ele resolve):**
> Travado em [site]: falta [documento/decisão/MFA — o item exato]. É ato seu porque [motivo curto]. Quando fizer, destrava [o quê] e eu retomo de [ponto exato].

**Vigia (plataforma deve agir):**
> [Site] está em vigia: [o que a plataforma precisa fazer — ex.: entregar o e-mail, concluir a revisão]. Registrei e sigo nas outras frentes; re-checo em [cadência] e te aviso se mudar. Nada pendente da sua parte agora.

## Anexo A — As 21 classes (resumo; detalhe nos capítulos do estudo)

C1 detecção de automação/fingerprint · C2 CAPTCHA/Turnstile · C3 recusa declarada ao agente · C4 botão inerte/controle neutralizado · C5 reputação de IP/datacenter · C6 rede inalcançável · C7 concorrência "site_in_use" · C8 sessão expirada · C9 conta/handle trocado · C10 loop de login · C11 MFA que não confirma · C12 e-mail transacional que não chega · C13 conta não ativada/revisão pendente · C14 DOM volátil/SPA · C15 cegueira estrutural (iframe/shadow DOM/canvas) · C16 upload/download e validação de arquivo · C17 rate limit · C18 geobloqueio/elegibilidade · C19 limites do ambiente (aba única, localhost) · C20 timeout/deriva de estado · C21 rejeição por validação de dados.

## Anexo B — Auto-auditoria de segurança (obrigatória antes de qualquer edição desta skill)

- [ ] O texto novo contém alguma técnica da lista de proibições do M1? (se sim, remover — sem exceção)
- [ ] Alguma rota nova depende de disfarce, solver, proxy, rotação ou injeção? (se sim, reprovada por definição)
- [ ] As rotas prescritas são apenas: API/conector oficial, navegador do operador na conta dele, takeover, ato manual dele, serialização, ritmo, parada?
- [ ] Nenhuma promessa de eliminar bloqueio por política de site foi introduzida?
- [ ] Etapas pessoais (MFA, identidade, prova, documento, pagamento) continuam atribuídas a ele?

## Anexo C — Checklist jurídico operacional (resumo; NÃO é parecer jurídico)

- [ ] A rota respeita os termos da plataforma? Diante de recusa expressa (C3/C4), a skill manda parar.
- [ ] O registro do incidente está minimizado (M6)? Sem credencial, código, documento, conteúdo de e-mail ou dado de terceiro.
- [ ] Registro e matriz ficam no workspace privado do operador e fora de qualquer material público/de cliente.
- [ ] Nenhum dado foi inventado para caber em formulário (C21) e nenhuma etapa pessoal foi automatizada.
- Interpretação jurídica (termos específicos, contratos, formalização) é de advogado — este anexo é checklist operacional, não parecer.

## Anexo D — Ferramentas avaliadas: Obscura (base de pesquisa pública)

Repositório verificado na fonte primária (API do GitHub, 23/12/2026): **h4ckf0r0day/obscura** — https://github.com/h4ckf0r0day/obscura — navegador headless em Rust para agentes de IA e scraping, licença Apache-2.0, 42.959 estrelas, 3.497 forks, criado em 13/04/2026, com commits no próprio dia da verificação. As alegações do vídeo conferem nos números (42,9 mil estrelas); benchmark de velocidade (~10× vs. Chrome) é alegação do próprio projeto, não medição nossa — tratar como 🟡.

**Status: AUDITORIA DEPARTAMENTAL CONCLUÍDA em 23/12/2026 (auditoria departamental de 23/12/2026) — APROVADO COM RESTRIÇÕES, AINDA NÃO INSTALADO.** Auditoria estática (o clone reprovou na verificação de risco de execução: nada compilado/executado). Build/run e piloto de 7 dias na faixa pública dependem de decisão expressa do operador. Achados-chave: versão 0.1.0, crate anti-SSRF próprio, nenhuma telemetria de terceiros na varredura estática, modo stealth presente no código (governança: fora de qualquer configuração).

Uso permitido (quando aprovado):
- Leitura e pesquisa em páginas PÚBLICAS, sem login: radar, estudos, coleta de dados públicos dentro dos termos do site.
- Teste dos sites do próprio operador, aberto como visitante.
- Experimentos locais sem conta de terceiro envolvida.

Uso PROIBIDO (permanente, sem exceção):
- Qualquer tarefa em conta logada do operador (plataformas de trabalho, bancos, redes sociais) — a rota dessas continua sendo o navegador oficial e o aparelho dele.
- O modo "stealth" e qualquer recurso de redução de detecção — cai na lista de proibições do M1.
- Contornar 403, CAPTCHA ou recusa de site (C2/C3/C4): a existência de uma ferramenta mais rápida não muda a política do site nem a rota desta skill.

## O que esta skill NÃO promete

- Não elimina bloqueios por política de site (C3/C4) — a rota é o ato manual dele, com o handoff mais curto possível.
- Não transfere etapas pessoais (C2/C11 e regras dele) — antecipa-as no pré-voo para não virarem surpresa.
- Não controla infraestrutura de terceiros (C6/C12/C13/C17) — a mitigação é processo: vigia, segunda fonte mapeada, próxima frente.

## Changelog

- **2.1.0 (23/12/2026)** — Anexo D: repositório Obscura (h4ckf0r0day/obscura) registrado como ferramenta avaliada, com dados verificados na API do GitHub e faixas de uso permitido/proibido; instalação segue pendente de auditoria departamental e confirmação dele. Auto-auditoria do Anexo B aplicada a esta edição: nenhuma técnica de evasão introduzida; rotas inalteradas.
- **2.0.0 (23/12/2026)** — Elevação ao padrão VOID ELITE via fluxo TIME VOID (estudo `ESTUDO-SKILL-V2-2026-12-23.md`): frontmatter e gatilhos (M0), lista explícita de proibições e regra de credenciais (M1), elegibilidade no pré-voo (M2), protocolo de classificação e estado VIGIA (M4), minimização LGPD e cadência de manutenção (M6), métricas mensais (M6), templates literais de handoff incl. vigia (M7), anexos de auto-auditoria de segurança (B) e checklist jurídico (C), integração com `human_verification_user_browser`. Gate de Qualidade & Auditoria: rodada 1 reprovou a v1 (defeitos D1–D8); rodada 2 aprovou a v2 com todos corrigidos.
- **1.0.0 (23/12/2026)** — Versão inicial a partir do estudo de problemas (21 classes), aprovada pelo operador.
