# RepassesJá — Mapa de Telas dos Painéis (briefing para redesign)

> **Objetivo deste documento:** descrever **todas as telas, menus, campos, ações e estados** dos dois painéis do sistema para que um agente de design crie um **novo layout**. Ele descreve *o que existe e como se comporta* — não como deve ficar visualmente. Toda a funcionalidade descrita aqui deve continuar existindo no novo layout.

---

## 1. Contexto do produto

**RepassesJá** é um SaaS para **donos de mercadinhos autônomos instalados em condomínios**. O dono do mercado vende dentro do condomínio e precisa repassar uma porcentagem das vendas (e, em alguns casos, o valor da conta de luz) ao **síndico**.

O sistema:
1. Busca os condomínios e as vendas na API da VM-PAY (sistema de pagamento das máquinas).
2. Calcula: **Vendas brutas → − taxa da máquina (%) → − impostos (%) = vendas líquidas → × percentual do síndico = valor do repasse** (+ conta de luz, se aplicável).
3. Registra o repasse com comprovantes, e o síndico acompanha tudo no painel dele.

### Dois públicos, dois painéis

| | **Painel do Mercado** | **Painel do Síndico** |
|---|---|---|
| URL | `/painel` | `/sindico` |
| Quem usa | Dono do mercado (modelo `User`) — cliente pagante do SaaS | Síndico do condomínio (modelo `Client`) — convidado pelo dono |
| Natureza | Operacional: cadastra síndicos, cria/edita repasses, configura taxas, gerencia assinatura | **Somente leitura**: consulta repasses recebidos |
| Perfil técnico | Comerciante, uso semanal/mensal, desktop e celular | Síndico, uso esporádico, provavelmente mais celular |

### Identidade atual (referência, pode ser repensada)
- Nome/marca: **RepassesJá** — logo = ícone de duas setas em loop (repeat) + texto, na cor primária.
- Cor primária: `#FC6E20` (laranja). Success `#10b981`, Warning `#fbbf24`, Danger vermelho, neutros Stone.
- Ícones: Heroicons.
- Idioma: **pt-BR** em toda a interface. Moeda: `R$ 1.234,56`. Datas: `dd/mm/aaaa`.
- Hoje usa Filament 5 com sidebar recolhível no desktop, sem busca global, com modo claro/escuro do Filament.

---

## 2. Painel do Mercado (`/painel`)

### 2.1 Estrutura de navegação

**Menu lateral (sidebar):**
| Ordem | Item | Ícone atual | Destino |
|---|---|---|---|
| 0 | Dashboard / Painel | home | `/painel` |
| 1 | **Síndicos** | users | `/painel/sindicos` |
| 1 | **Repasses** | banknotes | `/painel/repasses` |
| 99 | **Minha Assinatura** | credit-card | `/painel/assinatura` |

**Menu do usuário (avatar no topo, dropdown):**
- Nome do usuário
- **Perfil** (página padrão de perfil — `/painel/profile`)
- **Configurações de Taxas** (cog) → `/painel/configuracoes`
- **Minha Assinatura** (credit-card) → `/painel/assinatura`
- Alternar tema claro/escuro
- **Sair**

### 2.2 Regras de acesso que afetam o fluxo (importante para o layout)
1. **Assinatura inativa** → qualquer página redireciona para fora do painel (`/assinatura-inativa` ou checkout `/registrar/pagamento`). Exceções que continuam acessíveis: Configurações, Minha Assinatura, Logout.
2. **Conta não configurada** (sem taxa de máquina, taxa de impostos ou token da API) → qualquer página redireciona para **Configurações** em modo "primeiro acesso" (ver 2.6), que é uma tela **sem menu lateral nem topbar**.
3. Login com **2FA opcional** (app autenticador, com códigos de recuperação), configurado no Perfil.

---

### 2.3 Dashboard (`/painel`)

Grid de 2 colunas (md+). Widgets na ordem:

1. **Boas-vindas / Conta** (largura total) — avatar, "Bem-vindo(a), {nome}", botão Sair.
2. **Cards de estatísticas** (largura total, 2 cards lado a lado):
   - **Valor total de repasses** — soma de todos os repasses (R$), ícone tendência-alta, cor success, legenda "{N} repasses".
   - **Gasto total com energia** — soma da conta de luz repassada (R$), ícone raio, cor info, com mini-gráfico (sparkline).
3. **Gráfico "Repasses"** (1 coluna) — barras mensais Jan–Dez do ano corrente, valores em R$. Filtros no cabeçalho do gráfico: **Condomínio** (Todos / lista) e **Cliente** (Todos / lista de síndicos).
4. **Gráfico "Energia"** (1 coluna) — mesmo formato, soma da conta de luz por mês, mesmos filtros.

Tooltips e eixo Y formatados em `R$ 0,00`.

> Oportunidades de melhoria (sugestão, não obrigatório): atalho "Novo repasse" no dashboard, últimos repasses, estado vazio para usuário novo sem repasses.

---

### 2.4 Síndicos (`/painel/sindicos`)

#### 2.4.1 Listagem
- Título "Síndicos". Botão de cabeçalho: **"Criar síndico"** (Novo).
- Tabela com busca e ordenação:

| Coluna | Formato |
|---|---|
| ID | `#12` |
| Nome | texto |
| Telefone | `(11) 99999-9999` |
| E-mail | texto |
| Percentual (%) | `10.00%` |
| Recebe luz? | **toggle editável direto na linha** |

- **Filtro:** "Recebe luz?" (Sim / Não / Todos).
- **Ações por linha:**
  - **Editar** (botão cinza com texto)
  - **Copiar link de cadastro de senha** (ícone de clipboard, só ícone, com tooltip; desabilitado se o síndico não tem token) → copia URL e mostra toast "Link copiado com sucesso!"
  - **Excluir** (ícone, com modal de confirmação)
- **Ação em massa:** excluir selecionados.
- Estado vazio padrão ("Nenhum síndico").

#### 2.4.2 Criar síndico (`/painel/sindicos/create`)
Formulário em um card, grid de 2 colunas:

| Campo | Tipo | Regras |
|---|---|---|
| Nome | texto | obrigatório |
| Condomínios | **multi-select pesquisável** | obrigatório; opções vêm da API VM-PAY; **condomínios já vinculados a outro síndico não aparecem** |
| Telefone | texto com máscara `(99) 99999-9999` | opcional |
| E-mail | e-mail | obrigatório, único ("Este e-mail já está em uso por outro síndico.") |
| Percentual (%) | número 0–100, passo 0,01 | obrigatório |
| Cliente recebe valor da conta de luz? | toggle | padrão desligado |

Botões: **Criar**, **Criar e criar outro**, **Cancelar**.

**Após criar** → abre **modal de sucesso** (não pode fechar clicando fora):
- Ícone check verde, título "Síndico criado com sucesso!"
- Texto: "Copie o link abaixo e envie para o seu síndico cadastrar a senha de acesso ao painel."
- Campo somente leitura com a URL `/registrar-senha/{token}` + botão-ícone **copiar** (toast "Link copiado!").
- Ajuda: "Clique no ícone ao lado para copiar o link."
- Botão **Fechar** → volta para a listagem.
- O link expira em 72h.

> Esse momento é chave no fluxo (é como o síndico ganha acesso). Vale destaque visual, e talvez opções como "Enviar por WhatsApp".

#### 2.4.3 Editar síndico (`/painel/sindicos/{id}/edit`)
- Mesmo formulário da criação, pré-preenchido.
- Ação de cabeçalho: **Excluir** (com confirmação).
- Botões: **Salvar alterações**, **Cancelar**.

---

### 2.5 Repasses (`/painel/repasses`)

#### 2.5.1 Listagem
- Título "Repasses". Botão de cabeçalho: **"Criar repasse"**.
- **Filtros acima da tabela** (sempre visíveis, não em dropdown):
  - **Cliente** (select de síndicos)
  - **Condomínio** (select)
  - **Data inicial** / **Data final** (date pickers) — mostra chips "Repasses de dd/mm/aaaa", "Até dd/mm/aaaa".
- Tabela (ordenação padrão: data do repasse, mais recente primeiro):

| Coluna | Formato |
|---|---|
| ID | `#45` |
| Data do repasse | `dd/mm/aaaa` |
| Período | `01/10/2026 - 31/10/2026` |
| Cliente | nome do síndico |
| Condomínio | nome |
| Valor do repasse | `R$ 1.234,56` (peso médio — é o dado principal) |

- **Ações por linha (só ícones):** **Ver** (olho), **Editar** (lápis, cor primária), **Excluir** (com confirmação).
- **Ação em massa:** excluir selecionados.

#### 2.5.2 Criar repasse (`/painel/repasses/create`) — **Wizard de 2 passos** ⭐ tela mais importante

**Passo 1 — "Informações Básicas"**

| Campo | Tipo | Comportamento |
|---|---|---|
| Síndico | select pesquisável (nome/e-mail) | obrigatório; ao trocar, limpa o condomínio |
| Condomínio | select pesquisável | desabilitado até escolher síndico (placeholder "Selecione um cliente primeiro"); lista só os condomínios desse síndico |
| Início das vendas | date picker | obrigatório |
| Fim das vendas | date picker | obrigatório, depois do início; **período máximo 90 dias** (toast de erro "Período muito longo") |

Botão **Próximo** → dispara a sincronização de vendas na API em segundo plano (um job por dia do período). Toast amarelo "Processando vendas...".

**Passo 2 — "Resumo Financeiro"** — tem **3 estados**:

**(a) Carregando** (atualiza a cada 2s):
- Spinner grande
- Título dinâmico: "Iniciando sincronização..." → "Buscando vendas na API..." (<25%) → "Processando vendas..." (<75%) → "Finalizando cálculos..."
- Texto: "Aguarde enquanto buscamos e calculamos as vendas do período."
- **Barra de progresso** com label "Progresso" e "{x}%"
- "{n} de {total} dias processados"

**(b) Erro:**
- Ícone de alerta, título "Falha ao sincronizar vendas"
- Texto "Ocorreu um erro ao buscar os dados. Volte ao passo anterior e tente novamente."
- Botão **Tentar novamente**

**(c) Concluído** — aparecem 4 seções:

1. **Dados do Síndico** (ícone loja; "Dados do síndico selecionado") — tudo somente leitura:
   Nome · Email · Período · Condomínio · Porcentagem (%)
2. **Resumo Financeiro** (ícone notas; "Visão geral dos valores"):
   - Linha de 4 valores somente leitura: **Total Bruto** (R$) · **Taxa da Máquina** (−, com badge "{x}%") · **Impostos** (−, com badge "{x}%") · **Total Líquido** (R$)
   - Linha de 2 campos editáveis (máscara monetária BR):
     - **Valor do Repasse ({p}%)** — pré-calculado, mas editável; badge "Calculado sobre o total líquido."; ícone tendência-alta
     - **Valor da Conta de Luz** — ícone raio; **só aparece se o síndico "recebe luz"**
   - **Destaque central "Total do Repasse"** (ou "Total do Repasse (Repasse + Luz)") em verde, fonte grande, recalculado ao vivo.
3. **Observações** (ícone info; "Caso queira colocar alguma observação para seu síndico ver.") — textarea.
4. **Comprovantes** (ícone foto; "Anexe até 5 comprovantes relacionados a este repasse.") — upload múltiplo, até 5 arquivos, PDF/JPG/PNG, reordenável.

Botões finais: **Voltar** (passo anterior), **Criar**, **Cancelar**.

> A cascata de cálculo (Bruto → −Máquina → −Impostos → Líquido → ×% → Repasse → +Luz → Total) é o coração do produto. O novo layout deveria deixar essa "conta" visualmente óbvia (ex.: extrato/recibo em cascata).

#### 2.5.3 Ver repasse (`/painel/repasses/{id}`)
Layout em 3 colunas (1 + 2):

**Coluna esquerda — "Informações do Condomínio":**
- Repasse `#45` (cinza, negrito)
- Condomínio (grande, cor primária, ícone prédio)
- Registrado em `dd/mm/aaaa hh:mm`
- Período `dd/mm/aaaa até dd/mm/aaaa` (ícone calendário)

**Coluna direita (2/3):**
- **Resumo Financeiro**: Vendas Brutas · Vendas Líquidas · Repasse sobre as vendas (info) · Repasse energia (warning, só se houver luz) → abaixo, card destacado verde **Total do Repasse** (grande, centralizado).
- **Observações**: texto ou "Sem observações cadastradas."
- **Comprovantes** (só se houver): botões laranja "Comprovante 1", "Comprovante 2"… que abrem o arquivo em nova aba.

Sem ações no cabeçalho hoje (sugestão: adicionar Editar / Excluir / Imprimir/Compartilhar).

#### 2.5.4 Editar repasse (`/painel/repasses/{id}/edit`)
Formulário de página única (não é wizard; não recalcula vendas):
- Ação de cabeçalho: **Excluir**.
1. **Dados do Síndico** (somente leitura; "Dados de referência do repasse (somente leitura)"): Nome, Email, Condomínio, Porcentagem.
2. **Resumo Financeiro** ("Edite os valores do repasse"):
   - Período (texto)
   - Total Bruto (leitura) · Total Líquido (leitura) · **Data do Repasse** (date picker, obrigatório)
   - **Valor do Repasse** (editável) · **Valor da Conta de Luz** (editável, só se recebe luz)
   - Destaque **Total do Repasse** ao vivo
3. **Observações** — textarea
4. **Comprovantes** — upload até 5 (PDF/JPG/PNG)

Botões: **Salvar alterações**, **Cancelar**.

---

### 2.6 Configurações de Taxas (`/painel/configuracoes`)
Não aparece no menu lateral; acessada pelo menu do usuário. Tem **dois modos**:

**Modo "primeiro acesso"** (usuário ainda não configurou) — tela cheia sem sidebar/topbar, centralizada, largura ~4xl:
- Ícone de engrenagem, título **"Bem-vindo ao sistema!"**
- Texto: "Configure suas taxas e o token da API para começar a gerenciar seus repasses."
- Card com o formulário + botão grande **"Começar"**.

**Modo normal** — dentro do painel:
- Card "Configurações de Taxas e API" / "Configure a taxa de máquina, impostos e o token da API." + botão **Salvar**.

**Campos:**
| Campo | Tipo |
|---|---|
| Taxa de Máquina (%) | número, sufixo % , obrigatório |
| Taxa de Impostos (%) | número, sufixo %, obrigatório |
| Token da API | texto, obrigatório (token da VM-PAY) |

**Estados após enviar** (substituem o formulário):
- **Validando:** spinner + "Validando Token..." / "Aguarde enquanto validamos o seu token."
- **Erro:** ícone alerta + "Falha ao validar seu token" / "...verifique o token e tente novamente." + botão **Tentar novamente**
- **Sucesso:** ícone check + "Token validado com sucesso!" / "Suas configurações foram salvas. (Você já pode acessar o sistema.)" + botão **Acessar o sistema** (primeiro acesso) ou **Voltar**.

> Sugestão: explicar ao usuário onde encontrar o token da VM-PAY (hoje não há ajuda).

---

### 2.7 Minha Assinatura (`/painel/assinatura`)
Dados vindos do Stripe.

1. **Alerta** (se houver erro): "Não foi possível carregar os detalhes da assinatura do Stripe." (amarelo)
2. **Card do plano:** ícone sparkles, **"Plano Mensal"**, "Acesso completo ao nosso sistema", preço **R$ XX,XX /mês**; à direita **badge de status**:

| Status | Rótulo | Cor |
|---|---|---|
| active | Ativa | verde |
| active + cancelamento agendado | Cancelamento Agendado | amarelo |
| past_due | Pagamento Pendente | amarelo |
| trialing | Em Teste | azul |
| canceled / incomplete_expired / unpaid | Cancelada / Expirada / Não Paga | vermelho |
| incomplete / paused / pending | Incompleta / Pausada / Aguardando Pagamento | cinza |

3. **3 mini-cards** (se houver período): **Início do Período** (data) · **Próxima Cobrança** ou **Acesso Até** (vermelho se cancelando) · **Renovação**: "Automática" (verde) ou "Não renovará" (amarelo).
4. **Card de ação** conforme estado:
   - Ativa: "Cancelar Assinatura" / "Ao cancelar, você manterá o acesso até o final do período atual." + botão vermelho contornado **Cancelar Assinatura** → modal de confirmação ("Tem certeza...?", botões "Sim, cancelar assinatura" / "Voltar").
   - Cancelamento agendado: alerta "Cancelamento Agendado — Sua assinatura será encerrada em **dd/mm/aaaa**. Reverta o cancelamento para manter seu acesso." + botão verde **Manter Assinatura**.
   - Cancelada: "Assinatura Cancelada — Reative para continuar usando o sistema." + botão **Reativar Assinatura**.

---

### 2.8 Perfil (`/painel/profile`)
Página padrão do Filament:
- Nome, E-mail
- Nova senha / Confirmar senha (exige senha atual)
- **Autenticação em dois fatores** (app autenticador): ativar/desativar, QR code, códigos de recuperação.

---

## 3. Painel do Síndico (`/sindico`)

### 3.1 Estrutura de navegação
**Menu lateral:**
| Item | Ícone | Destino |
|---|---|---|
| Dashboard / Painel | home | `/sindico` |
| **Repasses** | banknotes | `/sindico/transfers` |

**Menu do usuário:** Perfil (`/sindico/profile`), tema claro/escuro, Sair.

Sem configurações, sem assinatura, sem criação/edição. **Tudo é leitura** (exceto o próprio perfil).

Regra condicional global: se o síndico **não recebe luz** (`receives_light = false`), **tudo relacionado a energia some** (card, gráfico, coluna de energia na visualização) e o dashboard vira 1 coluna.

### 3.2 Dashboard (`/sindico`)
1. **Boas-vindas / Conta** (largura total).
2. **Cards:** **Valor total de repasses** (R$, "{N} repasses") e — se recebe luz — **Valor total com energia** (R$, sparkline).
3. **Gráfico "Repasses"** — barras mensais Jan–Dez do ano atual; filtro: **Condomínio** (só os condomínios dele).
4. **Gráfico "Energia"** — só se recebe luz; mesmo filtro.

### 3.3 Repasses — Listagem (`/sindico/transfers`)
- Sem botão de criar.
- Filtros acima da tabela: **Condomínio**, **Data inicial**, **Data final**.
- Colunas: ID · Data do repasse · Período · Condomínio · Valor do repasse. (Sem coluna "Cliente".)
- Ordenação padrão: data mais recente.
- Ação por linha: **Ver** (botão).

### 3.4 Repasses — Visualizar (`/sindico/transfers/{id}`)
Igual ao "Ver repasse" do mercado (2.5.3), com uma diferença: o Resumo Financeiro mostra **Vendas Líquidas · Repasse sobre as vendas · Repasse energia** (o síndico **não vê Vendas Brutas**). Inclui Observações e botões de Comprovantes.

> Sugestão: para o síndico, a tela de repasse funciona como um "recibo/extrato". Pensar em mobile-first e opção de baixar/imprimir.

### 3.5 Perfil (`/sindico/profile`)
- **Informações Pessoais:** Nome, E-mail (único), Telefone.
- **Alterar Senha:** Nova senha, Confirmar nova senha, Senha atual (obrigatória se trocar a senha). Campos com botão de mostrar senha.

---

## 4. Telas públicas relacionadas (fora dos painéis, em Blade puro)

Não são o foco, mas fazem parte da jornada e podem seguir o mesmo novo visual:

| Rota | Tela |
|---|---|
| `/` | Home / landing |
| `/login` | Escolha: entrar como Mercado ou como Síndico |
| `/login/mercado` | Login do dono do mercado |
| `/login/mercado/2fa` | Código do autenticador (2FA) |
| `/login/sindico` | Login do síndico |
| `/registrar` | Cadastro do dono do mercado |
| `/registrar/pagamento` | Checkout da assinatura (Stripe) |
| `/assinatura-inativa` | Aviso de assinatura inativa + reativar |
| `/registrar-senha/{token}` | Síndico define a senha pelo link de convite |
| `/registrar-senha/sucesso` | Confirmação, já logado → ir ao painel |

Arquivos em `resources/views/auth/*`, `resources/views/home.blade.php`, `resources/views/client-password-*.blade.php`.

---

## 5. Componentes recorrentes (inventário para o design system)

- **Sidebar** recolhível + **topbar** com menu do usuário (avatar).
- **Tabela** com busca, ordenação, filtros acima do conteúdo com chips de filtro ativo, ações por linha (ícone e botão), seleção + ações em massa, paginação, estado vazio.
- **Formulário em card/seção** com título, descrição e ícone; grids de 2/3/4 colunas.
- **Campos:** texto, e-mail, telefone com máscara, número com sufixo %, **moeda BR com máscara (R$)**, select pesquisável, multi-select, date picker (dd/mm/aaaa), toggle, textarea, upload múltiplo de arquivos.
- **Campos somente leitura** (exibição de dados calculados).
- **Badges** (status, percentuais).
- **Wizard** de passos.
- **Tela de progresso** (spinner + barra + contagem de dias) com estados carregando/erro.
- **Card de destaque de valor** (Total do Repasse, verde, grande).
- **Stat cards** com ícone, descrição e sparkline.
- **Gráficos de barras** mensais com filtros no cabeçalho.
- **Modais**: confirmação de exclusão/cancelamento; modal de sucesso com campo copiável.
- **Toasts/notificações** (sucesso, aviso, erro).
- **Telas de estado** (carregando / erro / sucesso) com ícone, título, texto e CTA.
- **Layout "simples"** (sem sidebar) para primeiro acesso.
- Modo claro e escuro.

---

## 6. Requisitos para o novo layout

1. Manter **todas** as telas, campos, ações, estados e regras condicionais listados acima.
2. Interface 100% em **português (pt-BR)**, valores em `R$ 0.000,00`, datas `dd/mm/aaaa`.
3. **Responsivo** — o painel do síndico em especial deve funcionar bem no celular.
4. Os dois painéis podem ter identidade compartilhada, mas o do síndico deve parecer mais simples/consumo, e o do mercado mais operacional.
5. A implementação continuará em **Laravel 12 + Filament 5** (temas/CSS customizados, views Blade customizadas e componentes Filament). O design deve ser viável nesse stack: preferir customizar tema, cores, tipografia, espaçamentos, cards e páginas customizadas, em vez de reescrever o painel numa SPA.
6. Entregáveis esperados do agente de design: identidade visual (cores, tipografia, raios, sombras), layout de navegação e mockups de cada tela listada nas seções 2 e 3, incluindo os estados (vazio, carregando, erro, sucesso).
