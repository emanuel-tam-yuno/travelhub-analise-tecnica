# Pacote de Análise Técnica e Plano de Ação — TravelHub Brasil

**Preparado por:** Gerente de Contas Técnicas, Yuno
**Data:** 25 de novembro de 2024
**Para:** Laura Mendes (Chefe de Pagamentos), Carlos Ribeiro (CTO)

---

## Seção 1: Análise da Causa Raiz

### Diagnóstico: A queda não foi causada pelo frontend — foi causada pela mudança de política 3DS da Ebanx, amplificada por uma lacuna de configuração na integração da TravelHub.

**O que os dados mostram:**

A taxa de aprovação no Brasil caiu de 76,2% (1–5 nov) para 67,8% (16–21 nov), uma queda de 8,4 pontos percentuais. Em volume financeiro, isso representa aproximadamente **US$ 720 mil em transações que deixaram de ser aprovadas por semana** — ou cerca de US$ 2,9 milhões projetados mensalmente em receita em risco se a situação não for corrigida.

A queda é inteiramente concentrada em cartões de crédito via Ebanx. Cartões de débito caíram marginalmente (de ~73% para ~71%), PIX e Boleto mantiveram performance excelente (94,1% e 98,7%). Isso exclui causas sistêmicas como instabilidade de rede ou problemas gerais de autorização.

**A causa raiz tem dois componentes encadeados:**

**Componente 1 — Mudança de política da Ebanx (6 de novembro):** A Ebanx habilitou autenticação 3DS2 obrigatória para BINs de emissores classificados como "alto risco". O e-mail comunicando isso foi enviado em 7 de novembro, mas não gerou ação imediata da TravelHub. A lista inclui os maiores emissores brasileiros: Itaú e Bradesco respondem pelas maiores quedas observadas.

**Componente 2 — Configuração `challenge_indicator=no_preference` na integração Yuno/Ebanx:** Com esse valor, a TravelHub não sinaliza ao 3DS2 que prefere o fluxo sem atrito. Resultado: para BINs na lista de alto risco da Ebanx, o sistema está disparando **fluxos de desafio** (código SMS, biometria) em vez do fluxo silencioso. O problema é que o checkout da TravelHub não está preparado para tratar adequadamente esses redirecionamentos de desafio — o cliente recebe o prompt de autenticação, não consegue concluir, e a transação falha com código 82.

**Evidência no nível de BIN:**

| Emissor | Queda na Aprovação | Transações Afetadas (11–21 nov) | Impacto Estimado |
|---|---|---|---|
| Itaú (516353–516359) | 74,1% → 59,2% **(-14,9 pp)** | 1.840 | ~US$ 625K/mês |
| Bradesco (435926–435932) | 76,5% → 61,8% **(-14,7 pp)** | 1.620 | ~US$ 550K/mês |
| Banco do Brasil (552344) | 77,2% → 68,3% **(-8,9 pp)** | 1.210 | ~US$ 165K/mês |
| Santander (473465) | 78,0% → 69,1% **(-8,9 pp)** | 980 | ~US$ 133K/mês |
| Nubank (527892) | 74,8% → 72,4% **(-2,4 pp)** | 1.450 | ~US$ 52K/mês |
| Caixa (450822) | 76,9% → 70,5% **(-6,4 pp)** | 740 | ~US$ 71K/mês |

O Nubank é um dado revelador: queda de apenas 2,4 pp, contra 14–15 pp do Itaú e Bradesco. Isso é consistente com Nubank não estar na lista de BINs de alto risco da Ebanx — sua autenticação digital nativa provavelmente passa pelo fluxo sem atrito mesmo sem configuração explícita. Esse padrão confirma que o problema é específico da política de BINs da Ebanx, não uma degradação geral.

**Evidência nos códigos de recusa:**

O código 82 (falha na autenticação 3DS) é o sinal mais claro:

| Adquirente | Ocorrências Código 82 | Volume Processado |
|---|---|---|
| Ebanx | 1.680 | 52% |
| dLocal | 180 | 31% |
| Adyen | 85 | 17% |

Ebanx tem 20x mais falhas de autenticação 3DS que a Adyen, apesar de processar apenas 3x mais volume. Isso não é ruído — é a assinatura digital da nova política de desafio 3DS aplicada pela Ebanx, combinada com o fluxo de checkout da TravelHub que não trata adequadamente o redirecionamento de autenticação.

Os demais códigos de recusa (05, 51, 91) estão distribuídos proporcionalmente entre adquirentes — são recusas suaves normais de emissores, sem padrão anômalo.

**Sobre a implementação de frontend de 3 de novembro:**

Carlos está correto em sua defesa principal: a implementação de 3 de novembro não causou a queda. Os dados mostram que em 3 de novembro a taxa era 75,8%, alinhada com a média de outubro (76,1%). A queda começou entre 6 e 10 de novembro, coincidindo exatamente com a ativação da política Ebanx em 6 de novembro. No entanto, há uma nuance relevante: as reclamações de Carlos sobre "demora no checkout" em 10 de novembro (antes de a taxa cair drasticamente) sugerem que o fluxo de desafio 3DS estava gerando fricção visível na UX — e é possível que a nova estrutura de layout do checkout tenha dificultado a visibilidade ou usabilidade do prompt de autenticação para alguns usuários. Isso é secundário, mas vale investigar.

**Sobre o tempo de resposta da Ebanx (1.840ms):** O tempo elevado em comparação com dLocal (1.620ms) e Adyen (1.150ms) é provavelmente um sintoma do processamento 3DS adicional, não uma causa independente. Não há evidência de instabilidade de infraestrutura da Ebanx nos dados disponíveis.

---

## Seção 2: Plano de Ação Técnica

### Prioridade P0 — Correção imediata (prazo: 27 de novembro)

**Ação 1: Alterar `challenge_indicator` para `no_challenge_requested` nas transações Ebanx**

- **O que fazer:** Atualizar a configuração 3DS2 da integração TravelHub–Ebanx via painel Yuno ou API para sinalizar preferência por fluxo sem atrito sempre que possível.
- **Responsável:** Yuno (configuração no orquestrador) + TravelHub (validar e aprovar mudança)
- **Prazo:** 24–48 horas após alinhamento
- **Impacto esperado:** Redução imediata do código 82. Estimativa de recuperação de 6–9 pp na taxa de aprovação da Ebanx, de 63,2% para aproximadamente 69–72%. Isso representa recuperação de **US$ 600–900K em volume mensal aprovado** nos BINs de Itaú e Bradesco.
- **Risco:** Para BINs que a Ebanx classifica como alto risco, o emissor pode ainda exigir desafio independentemente da preferência do comerciante. Monitorar taxa de aceitação do fluxo sem atrito pós-configuração.

**Ação 2: Implementar tratamento adequado de redirecionamento de desafio 3DS no checkout**

- **O que fazer:** Garantir que o fluxo de checkout da TravelHub consiga receber, exibir e concluir o fluxo de desafio 3DS2 quando acionado (janela modal, iframe ou redirecionamento com retorno correto). Testar especificamente com cartões Itaú e Bradesco.
- **Responsável:** TravelHub (desenvolvimento frontend/backend)
- **Prazo:** 3–5 dias úteis (até 2 de dezembro)
- **Impacto esperado:** Elimina as 12 reclamações documentadas de "código SMS que nunca chegou / abandono de checkout". Para os casos em que o desafio for inevitável (alto risco real), a transação poderá ser concluída em vez de falhar. Recuperação adicional estimada de 2–3 pp.

### Prioridade P1 — Otimização de roteamento (prazo: 1–5 de dezembro)

**Ação 3: Ajustar regras de roteamento para BINs afetados**

- **O que fazer:** Para os BINs de Itaú (516353–516359) e Bradesco (435926–435932), redirecionar uma parcela do volume atualmente na Ebanx para dLocal ou Adyen, que apresentam taxas 3DS82 significativamente menores. Adyen tem melhor performance geral (71,5%) e menor latência (1.150ms).
- **Responsável:** Yuno (configuração de roteamento via painel)
- **Prazo:** 2–3 dias úteis após análise de contratos e tarifas
- **Impacto esperado:** Para as ~3.460 transações afetadas de Itaú e Bradesco, migrar 30% para Adyen/dLocal pode recuperar aproximadamente 5–8 pp de aprovação nesses segmentos, equivalente a US$ 180–300K mensais.
- **Dependência:** Verificar se dLocal e Adyen têm capacidade contratual para absorver volume adicional de cartões Brasil.

**Ação 4: Solicitar à Ebanx a lista exata de BINs no programa de monitoramento de alto risco**

- **O que fazer:** Contatar o gestor de conta da Ebanx para obter a lista de BINs afetados pela política 3DS2 obrigatória. Cruzar com o mix de BINs da TravelHub para quantificar exposição total.
- **Responsável:** TravelHub (conta Ebanx) + Yuno (apoio técnico)
- **Prazo:** 24–48 horas (solicitação imediata)

### Prioridade P2 — Monitoramento e prevenção (prazo: contínuo)

**Ação 5: Configurar alertas automáticos de taxa de aprovação no Yuno**

- Alerta quando taxa de aprovação cair >2 pp em qualquer adquirente ou segmento de BIN em janela de 24h
- Responsável: Yuno | Prazo: 5 dias úteis

**Ação 6: Criar processo interno de triagem de comunicações de adquirentes**

- O e-mail da Ebanx de 7 de novembro não foi tratado como ação necessária. Criar protocolo: comunicações de mudança de adquirente vão automaticamente para Laura + TAM Yuno com SLA de resposta de 48h.
- Responsável: TravelHub | Prazo: Imediato

**Impacto consolidado estimado das ações P0+P1:**

| Período | Taxa Aprovação Estimada | Volume Aprovado Adicional/mês |
|---|---|---|
| Atual (16–21 nov) | 67,8% | — |
| Pós P0 (ações 1+2) | ~73–75% | +US$ 800K–1,1M |
| Pós P0+P1 (ação 3) | ~75–77% | +US$ 200–300K adicionais |
| **Meta 30 dias** | **~76–78%** | **+US$ 1,0–1,4M/mês** |

---

## Seção 3: Comunicação com o Comerciante

**De:** Gerente de Contas Técnicas, Yuno
**Para:** Laura Mendes; Carlos Ribeiro
**Assunto:** TravelHub Brasil — Diagnóstico da queda de aprovação e plano de correção

Laura, Carlos,

Concluímos a investigação da queda nas aprovações no Brasil. Abaixo está o diagnóstico e o plano de ação.

**O que aconteceu**

Em 6 de novembro, nosso adquirente Ebanx ativou uma nova política de segurança: para cartões de determinados bancos brasileiros (em especial Itaú e Bradesco), passou a exigir autenticação adicional do portador antes de aprovar a transação — o chamado fluxo de desafio 3DS (o SMS de confirmação que alguns clientes relataram não receber). Essa mudança afeta diretamente os BINs desses emissores, e é por isso que a queda é concentrada em cartões de crédito: PIX e Boleto estão em 94% e 98% de aprovação, respectivamente, sem nenhum impacto.

O problema se agravou por uma lacuna de configuração: a nossa integração com a Ebanx não estava sinalizando preferência pelo fluxo silencioso (sem interrupção para o cliente). Com isso, a Ebanx está acionando a etapa de autenticação para um volume maior de transações do que o necessário — e quando o cliente não consegue completar essa etapa, a transação é recusada.

**O impacto financeiro**

A taxa de aprovação caiu de 76,2% (início de novembro) para 67,8% (semana passada), uma queda de 8,4 pontos. No contexto do volume do Brasil (US$ 8,6M/mês), isso representa aproximadamente US$ 720 mil em transações semanais que estão sendo recusadas desnecessariamente. As mais afetadas são transações acima de US$ 300 roteadas para a Ebanx — exatamente o segmento de maior ticket médio da TravelHub.

**Sobre a implementação de frontend de 3 de novembro**

Carlos, os dados confirmam que a atualização de interface não causou a queda. A taxa em 3 de novembro (75,8%) estava alinhada com a média de outubro (76,1%) — a queda começou exatamente em 6 de novembro, data de ativação da política da Ebanx. As reclamações de lentidão que você observou em 10 de novembro são consistentes com o fluxo de autenticação sendo inserido no checkout, não com a interface em si.

**O que estamos fazendo — próximos 5 dias**

Nas próximas 48 horas, a Yuno ajustará a configuração 3DS na integração com a Ebanx para solicitar o fluxo silencioso sempre que possível. Essa é a correção de maior impacto e pode ser feita sem qualquer mudança no código da TravelHub. Em paralelo, precisamos que a equipe de Carlos garanta que o fluxo de checkout consiga tratar corretamente os casos em que a autenticação adicional for inevitável — isso resolve as reclamações de clientes que relataram "código SMS que nunca chegou".

**Projeção**

Com as correções P0 implementadas esta semana, estimamos recuperar 5–7 pontos percentuais de aprovação, equivalente a US$ 800K–1,1M em volume mensal recuperado. A meta é retornar ao patamar de 76–78% em 30 dias.

Podemos agendar uma call de 30 minutos ainda hoje ou amanhã para alinhar os próximos passos operacionais? Precisamos de acesso à conta Ebanx da TravelHub para solicitar a lista de BINs afetados o quanto antes.

Atenciosamente,
Gerente de Contas Técnicas — Yuno

---

## Seção 4: Recomendações de Otimização Proativa

### 1. Tokenização para clientes recorrentes — impacto direto na aprovação

Atualmente, cada reserva é tratada como nova transação. A TravelHub tem uma base de clientes que retornam (viagens de negócios, clientes fidelizados). Transações tokenizadas historicamente têm taxas de aprovação 3–7 pp maiores que transações com cartão digitado, porque os emissores reconhecem o padrão de uso e reduzem fricção de autenticação. Para uma OTA com ticket médio de US$ 340–355, implementar tokenização via Yuno pode gerar ganho de ~US$ 300–500K mensais em aprovações adicionais sem custo de adquirência adicional.

- **Responsável:** TravelHub + Yuno
- **Prazo estimado:** 3–4 semanas

### 2. Expansão de PIX — potencial subestimado com ROI imediato

PIX tem 94,1% de aprovação e custo de processamento significativamente menor que cartão de crédito (tipicamente 0,5–1% vs. 2–3% em MDR). Hoje representa apenas 6% das tentativas. Recomendamos:

- Apresentar PIX como opção preferencial no checkout para transações acima de US$ 200, com destaque visual
- Oferecer incentivo modesto (ex.: cashback de R$ 20 em reservas futuras) para conversão de cartão para PIX

Um aumento de 6% para 12–15% de participação do PIX no mix pode gerar economia de US$ 100–180K/mês em custos de processamento e reduzir exposição a recusas de emissor.

### 3. Ajuste de roteamento permanente baseado em BIN e valor

A regra atual (transações >US$ 300 → Ebanx; <US$ 300 → dLocal/Adyen em rodízio) é simplista e gerou concentração de risco. Recomendamos migrar para roteamento baseado em BIN + histórico de aprovação:

- BINs de Itaú/Bradesco acima de US$ 300 → testar divisão 60% Ebanx / 40% Adyen e medir aprovação comparativa
- Adyen, com 71,5% de aprovação e latência de 1.150ms, está subutilizada no Brasil (apenas 17% do volume)
- Reduz dependência excessiva da Ebanx (52% do volume de crédito) — concentração que aumenta vulnerabilidade a futuras mudanças de política unilaterais

### 4. Preparação para lançamento no Peru — evitar repetir o incidente

O Peru tem características similares ao Brasil em termos de 3DS. Antes do lançamento, recomendamos:

- Auditar configuração `challenge_indicator` para cada adquirente planejado no Peru antes do go-live
- Solicitar aos adquirentes parceiros a lista de BINs em programas de monitoramento
- Configurar alertas de aprovação desde o primeiro dia, com baseline mínimo de 70%
- Avaliar incluir PagoEfectivo como método alternativo para reduzir dependência de cartão no início da operação

### 5. Processo de gestão de mudanças de adquirentes

Este incidente custou aproximadamente US$ 2M em volume não aprovado durante os 10 dias até a identificação da causa raiz. A raiz operacional foi a ausência de processo para triar e agir sobre comunicações de adquirentes. Recomendamos um SLA interno: toda comunicação de adquirente sobre mudança de política deve ser escalada para Laura + TAM Yuno em até 24h, com avaliação de impacto em 48h. O custo de implementar esse processo é zero; o custo de não implementar já foi demonstrado.

---

*Documento preparado em 25 de novembro de 2024. Dados de referência: período 1–21 de novembro de 2024, sistema Yuno + registros Ebanx/dLocal/Adyen.*
