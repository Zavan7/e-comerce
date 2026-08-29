# E-commerce de Joias e Semijoias — Documentação e Roteiro de Desenvolvimento

## 1. Visão geral

**Objetivo:** construir, em Django, um e-commerce de joias e semijoias, começando pelo básico e escalando por etapas, até um sistema funcional com autenticação, catálogo, carrinho, checkout e integração de pagamento — com segurança da informação como requisito desde a primeira linha de código, não como algo adicionado depois.

**Perfil do projeto:**

- Desenvolvedor único (você), nível júnior, com revisão futura por um dev sênior.
- Vindo de Python/RPA — ou seja, você já sabe Python, mas está entrando agora no ecossistema web (Django, ORM, HTTP, templates, deploy).
- Prioridade: não atropelar fases. Cada fase abaixo só deve começar quando a anterior estiver de pé.

**Regra de ouro do roteiro:** se você não consegue explicar em 2 frases o que uma funcionalidade faz e por que ela é segura, não passe para a próxima fase.

---

## 2. Arquitetura em alto nível (para onde estamos indo)

```
Cliente (browser)
      │
      ▼
Django (views, forms, DRF opcional depois)
      │
      ├── Apps: accounts, catalog, cart, orders, payments, core
      │
      ▼
PostgreSQL (produção) / SQLite (fase inicial de estudo)
      │
      ▼
Serviços externos: gateway de pagamento (Stripe/Mercado Pago/PagSeguro), e-mail transacional, storage de imagens (S3/Cloudinary)
```

Você não precisa entender essa arquitetura toda agora — ela é o "mapa final". Cada fase abaixo te leva um pedaço mais perto dela.

---

## 3. Roteiro por fases

### Fase 0 — Fundamentos antes do Django

**Objetivo:** não aprender Django "no escuro".

- Revisar: requisições HTTP (GET/POST/PUT/DELETE), status codes, cookies e sessões.
- Entender o padrão MVT do Django (Model-View-Template) e como ele difere do MVC clássico.
- Ambiente: `venv`, `pip`, `requirements.txt` desde o primeiro commit.

**Critério para avançar:** você consegue explicar o que acontece entre o clique num link e a resposta do servidor, em Django, em termos gerais.

---

### Fase 1 — Projeto base e primeiro app

**Objetivo:** ter um projeto Django rodando localmente, com estrutura limpa.

- `django-admin startproject core .`
- Criar o app `catalog` (será o coração do sistema: produtos).
- Configurar `settings.py` separando **desde já** configurações sensíveis:
  - Usar `python-decouple` ou `django-environ` para variáveis de ambiente.
  - `.env` no `.gitignore` **desde o commit inicial** — nunca subir secret keys ou credenciais.
- `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS` já parametrizados por ambiente (dev/prod), mesmo que só use "dev" por enquanto.

**Checkpoint de segurança:** `DEBUG=False` deve ser o valor testado pelo menos uma vez antes de avançar, para você ver como o Django se comporta sem a tela de erro detalhada.

**Critério para avançar:** `python manage.py runserver` funcionando, projeto versionado no Git, `.env` fora do repositório.

---

### Fase 2 — Modelagem de dados (catálogo)

**Objetivo:** modelar produtos, categorias e variações (ex: material, tamanho de anel) sem se preocupar ainda com loja completa.

- Models: `Category`, `Product`, `ProductImage`, `ProductVariant` (ex: joia vs semijoia, material).
- Usar `Decimal` para preços — **nunca float** (erro clássico que gera bugs de centavos).
- Migrations desde o início, entendendo o que cada uma faz antes de rodar `migrate`.
- Django Admin customizado para cadastrar produtos manualmente (antes de qualquer form público).

**Checkpoint de segurança:** nenhum dado sensível (nem preço de custo, nem margem) exposto em nenhuma view pública ainda — só o admin autenticado enxerga isso.

**Critério para avançar:** você consegue cadastrar produtos pelo Django Admin e listá-los numa página simples (`ListView`).

---

### Fase 3 — Autenticação e usuários

**Objetivo:** sistema de contas de cliente, feito com o que o Django já oferece — sem reinventar autenticação.

- Usar `django.contrib.auth`, estender com `AbstractUser` se precisar de campos extras (CPF, telefone) — decida isso **antes** de rodar a primeira migration de usuário (trocar depois é doloroso).
- Views de cadastro, login, logout, recuperação de senha (usar os fluxos prontos do Django, não escrever na mão).
- Ativar `django-axes` ou throttling básico de tentativas de login mais adiante (Fase 6), mas já deixe a política de senha forte configurada agora (`AUTH_PASSWORD_VALIDATORS`).

**Checkpoint de segurança:**

- Senhas nunca em texto puro (o Django já faz hash — não mexa nisso).
- CSRF protection ativo (vem por padrão — só não desative).
- Sessões com cookies `Secure` e `HttpOnly` já configuradas no settings, mesmo em dev.

**Critério para avançar:** um usuário consegue se cadastrar, logar, deslogar e recuperar senha sem erros.

---

### Fase 4 — Carrinho de compras

**Objetivo:** carrinho funcional, sem envolver pagamento ainda.

- Decidir: carrinho em sessão (mais simples) vs carrinho vinculado ao usuário logado no banco (mais robusto). Recomendo começar com sessão e depois migrar.
- Adicionar/remover item, atualizar quantidade, calcular total.
- Validar estoque no back-end sempre — nunca confiar em preço ou quantidade vindos do front-end.

**Checkpoint de segurança:** todo cálculo de preço final é refeito no servidor a partir do banco, nunca aceito do formulário/JS do cliente.

**Critério para avançar:** carrinho persiste durante a navegação e os totais batem certo em vários cenários (item repetido, remoção, estoque zero).

---

### Fase 5 — Pedidos (orders) e checkout sem pagamento real

**Objetivo:** fluxo de "fechar pedido" funcionando com um pagamento **simulado**.

- App `orders`: model `Order`, `OrderItem`, status do pedido (pendente, pago, enviado, cancelado).
- Formulário de endereço de entrega.
- Nessa fase, o "pagamento" pode ser um botão que só marca o pedido como pago — o objetivo é fechar o fluxo de ponta a ponta antes de trazer complexidade externa.

**Critério para avançar:** um pedido completo (produto → carrinho → checkout → pedido salvo) funciona do início ao fim.

---

### Fase 6 — Segurança "de verdade" antes de integrar pagamento

**Objetivo:** endurecer o sistema antes de conectar dinheiro real, mesmo em sandbox.

Este é o checkpoint mais importante do roteiro — **não pule para pagamento sem passar por aqui**:

- HTTPS obrigatório em produção (`SECURE_SSL_REDIRECT`, `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`).
- `django-axes` (ou similar) para limitar tentativas de login.
- Rate limiting nas views sensíveis (login, checkout).
- Revisão de permissões: um usuário não pode ver/editar pedido de outro (testar isso manualmente trocando IDs na URL).
- Logging de eventos sensíveis (login, alteração de senha, criação de pedido) sem logar dados sensíveis (nunca logar senha, número de cartão, etc.).
- Rodar `python manage.py check --deploy` e resolver os avisos.

**Critério para avançar:** você consegue listar, por escrito, quais dados sensíveis o sistema guarda e como cada um está protegido.

---

### Fase 7 — Integração de pagamento

**Objetivo:** conectar um gateway real, em modo sandbox.

- Escolher gateway (Mercado Pago e Stripe têm boas integrações e documentação em PT/EN; Mercado Pago costuma ser mais direto para o mercado brasileiro).
- **Nunca** processar número de cartão diretamente no seu servidor — use sempre o checkout/tokenização do próprio gateway (isso tira de você a responsabilidade de PCI-DSS).
- Webhooks do gateway para confirmar pagamento (não confie só no retorno síncrono do front-end).
- Guardar apenas o necessário: IDs de transação, status — nunca dados de cartão.

**Critério para avançar:** um pagamento em sandbox completa o ciclo: pedido criado → pagamento confirmado via webhook → status do pedido atualizado.

---

### Fase 8 — Polimento e escala

Só depois de tudo acima funcionar de ponta a ponta:

- Testes automatizados (comece por `orders` e `payments`, que são os pontos mais críticos).
- Cache (Redis) para catálogo.
- Tarefas assíncronas (Celery) para e-mails e webhooks.
- Deploy (Docker + serviço como Railway/Render/EC2), com variáveis de ambiente e banco gerenciado.
- Observabilidade básica: logs estruturados, monitoramento de erros (Sentry).

---

## 4. Checklist de segurança transversal (vale para todas as fases)

- [ ] Nunca commitar `.env`, chaves, tokens.
- [ ] `DEBUG=False` testado antes de cada "entrega" de fase.
- [ ] Toda validação de preço/estoque refeita no servidor.
- [ ] Senhas: só hash do Django, nunca reimplementar.
- [ ] CSRF e cookies seguros sempre ativos.
- [ ] Permissões testadas manualmente (trocar IDs na URL, tentar acessar dados de outro usuário).
- [ ] Nenhum dado de cartão passa pelo seu servidor.
- [ ] Dependências atualizadas (`pip list --outdated` periodicamente).

## 5. Como usar este documento no dia a dia

1. Trabalhe uma fase por vez. Não abra a Fase 4 com a Fase 3 pela metade.
2. Ao terminar uma fase, escreva 3-5 linhas num changelog próprio descrevendo o que foi feito e o que foi decidido (ex: "optei por carrinho em sessão porque..."). Isso vira sua documentação viva do projeto e ajuda muito na revisão do dev sênior depois.
3. Se travar numa fase por mais de alguns dias, é sinal de que faltou algo da fase anterior — volte, não force.
