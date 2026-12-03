# PedeAi
Aplicativo de delivery de comida

[README.md](https://github.com/user-attachments/files/35819526/README.md)

 🍽️ PedeAí

> Aplicativo de delivery de comida que conecta restaurantes locais a clientes e entregadores.

Aluno(a): João Augusto David Carvalho
Curso:** Fatec — Disciplina de Engenharia de Software
Semestre: Segundo semestre de 2026

---

## Sumário

1. [Sobre o Projeto](#1-sobre-o-projeto)
2. [Tecnologias, Ferramentas e Infraestrutura](#2-tecnologias-ferramentas-e-infraestrutura)
3. [Metodologias Utilizadas](#3-metodologias-utilizadas)
4. [Projeto de Interface](#4-projeto-de-interface)

---

## 1. Sobre o Projeto

O **PedeAí** é um clone simplificado do iFood, pensado para **restaurantes e lanchonetes de bairro** que não conseguem pagar as altas taxas dos grandes aplicativos.

Com ele, o cliente escolhe um restaurante, monta o pedido, paga pelo app e acompanha a entrega em tempo real. O restaurante recebe e gerencia os pedidos em um painel, e o entregador aceita corridas próximas a ele.

### Problema que resolve

- Pequenos restaurantes pagam comissões altas em apps grandes.
- Clientes têm pouca visibilidade dos estabelecimentos do próprio bairro.
- Entregadores perdem tempo com rotas ruins e pedidos distantes.

### Perfis de usuário

| Perfil | O que faz |
|---|---|
| **Cliente** | Busca restaurantes, faz pedidos, paga e acompanha a entrega |
| **Restaurante** | Cadastra cardápio, recebe e atualiza o status dos pedidos |
| **Entregador** | Aceita entregas, vê a rota e confirma a entrega |

### Requisitos funcionais (principais)

- [ ] RF01 — Cadastro e login de usuários (cliente, restaurante, entregador)
- [ ] RF02 — Listar e buscar restaurantes por nome, categoria e distância
- [ ] RF03 — Visualizar cardápio e adicionar itens ao carrinho
- [ ] RF04 — Finalizar pedido com pagamento (cartão, Pix ou dinheiro)
- [ ] RF05 — Acompanhar o status do pedido em tempo real
- [ ] RF06 — Restaurante gerenciar cardápio e pedidos
- [ ] RF07 — Entregador aceitar entregas e ver a rota no mapa
- [ ] RF08 — Avaliar restaurante e entregador após a entrega

### Requisitos não funcionais

- **Desempenho:** telas principais carregam em até 3 segundos.
- **Segurança:** senhas criptografadas e comunicação via HTTPS (LGPD).
- **Disponibilidade:** meta de 99% de disponibilidade.
- **Usabilidade:** interface simples, usável com uma mão no celular.
- **Escalabilidade:** suportar crescimento de usuários sem reescrever o sistema.

---

## 2. Tecnologias, Ferramentas e Infraestrutura

### Linguagens e frameworks

| Camada | Tecnologia | Por quê |
|---|---|---|
| App mobile (cliente e entregador) | **React Native** | Um código só para Android e iOS |
| Painel web do restaurante | **React + TypeScript** | Reaproveita conhecimento do mobile |
| Back-end (API) | **Node.js + NestJS** | Organizado, escalável e com TypeScript |
| Tempo real | **WebSocket (Socket.IO)** | Atualização do status e da posição do entregador |

### Banco de dados

| Banco | Uso |
|---|---|
| **PostgreSQL** | Dados principais: usuários, restaurantes, pedidos, pagamentos |
| **Redis** | Cache de cardápios e sessões |

### APIs e serviços externos

- **Google Maps API** — mapa, rotas e cálculo de distância
- **Mercado Pago API** — pagamentos (cartão e Pix)
- **Firebase Cloud Messaging** — notificações push

### Infraestrutura e nuvem

- **AWS** (EC2 para a API, RDS para o PostgreSQL, S3 para fotos dos pratos)
- **Docker** para empacotar a aplicação
- **GitHub Actions** para CI/CD (testes automáticos e deploy)

### Ferramentas de apoio

| Ferramenta | Uso |
|---|---|
| **Git e GitHub** | Controle de versão e colaboração |
| **VS Code** | Editor de código |
| **Figma** | Protótipo das telas |
| **Postman** | Teste da API |
| **Jira / Trello** | Organização das tarefas |
| **Jest** | Testes automatizados |

### Arquitetura (visão geral)

```mermaid
flowchart LR
    A[App Cliente] --> API
    B[App Entregador] --> API
    C[Painel Restaurante] --> API
    API[API NestJS] --> DB[(PostgreSQL)]
    API --> R[(Redis)]
    API --> MP[Mercado Pago]
    API --> GM[Google Maps]
    API --> FCM[Notificações Push]
```

---

## 3. Metodologias Utilizadas

### 3.1 Modelo de processo: Espiral

Escolhi o **modelo Espiral** em vez do Cascata.

**Por que Espiral?**

1. **Há riscos importantes:** pagamento online, geolocalização e tempo real são partes complicadas. No Espiral, os riscos são analisados a cada volta, antes de seguir adiante.
2. **Os requisitos vão mudar:** restaurantes e clientes só dão feedback real quando veem o app funcionando. No Cascata, descobrir um erro de requisito no fim sairia muito caro.
3. **Entregas parciais:** cada volta termina com um protótipo funcional que pode ser testado.

**Por que não Cascata?** O Cascata exige requisitos fechados no início e só entrega o software no final. Para um app de delivery, com integrações externas e usuários de três perfis, isso seria arriscado.

### Voltas planejadas

| Volta | Objetivo | Entrega |
|---|---|---|
| 1 | Cadastro, login e listagem de restaurantes | Protótipo navegável |
| 2 | Cardápio, carrinho e pedido | Fluxo de pedido sem pagamento |
| 3 | Pagamento e painel do restaurante | Pagamento de teste (sandbox) |
| 4 | Entregador, mapa e tempo real | Acompanhamento do pedido |
| 5 | Avaliações, testes finais e publicação | Versão 1.0 |

Em cada volta repetem-se **4 quadrantes**:

1. **Planejamento** — definir objetivos e requisitos da volta
2. **Análise de riscos** — identificar e reduzir os principais riscos
3. **Engenharia** — desenvolver e testar
4. **Avaliação** — o cliente avalia e define a próxima volta

### 3.2 Como vou usar o Git

#### Estratégia de branches

| Branch | Função |
|---|---|
| `main` | Versão estável, pronta para produção |
| `develop` | Integração do que está em desenvolvimento |
| `feature/nome-da-funcionalidade` | Uma funcionalidade nova (ex.: `feature/carrinho`) |
| `fix/nome-do-erro` | Correção de erros |

#### Fluxo de trabalho

```text
main ─────────────●─────────────────●──── (versões estáveis: v1.0, v2.0)
                   \               /
develop ────●───●───●─────●───●───●────
             \     /       \     /
feature/login ●───●         ●───● feature/carrinho
```

1. Criar uma branch a partir da `develop`.
2. Fazer commits pequenos e frequentes.
3. Abrir um **Pull Request** para a `develop`.
4. Outra pessoa revisa o código (**code review**).
5. Após aprovado, faz o **merge**.
6. Ao fim de cada volta do Espiral, a `develop` vai para a `main` e recebe uma **tag** de versão.

#### Padrão de mensagens de commit

```text
feat: adiciona tela de login
fix: corrige cálculo do valor total do carrinho
docs: atualiza o README
test: adiciona testes do cadastro de usuário
refactor: reorganiza o módulo de pedidos
```

#### Comandos mais usados

```bash
git clone <url-do-repositorio>
git checkout -b feature/carrinho
git add .
git commit -m "feat: adiciona carrinho de compras"
git push origin feature/carrinho
git pull
git tag v1.0
```

### 3.3 Boas práticas adotadas

- Código revisado por Pull Request antes de entrar na `develop`
- Testes automáticos rodando no GitHub Actions a cada push
- Tarefas organizadas em quadro Kanban (A fazer, Fazendo, Feito)
- Documentação atualizada a cada volta

---

## 4. Projeto de Interface

As telas foram desenhadas como **wireframes** (esboços de baixa fidelidade). O protótipo visual completo pode ser feito no Figma.

> 🔗 Protótipo no Figma: *(cole aqui o link, se fizer)*

### Paleta de cores sugerida

| Cor | Código | Uso |
|---|---|---|
| Vermelho | `#E63946` | Botões principais e destaques |
| Laranja | `#F4A261` | Alertas e promoções |
| Cinza escuro | `#2B2D42` | Textos |
| Branco | `#FFFFFF` | Fundo |

### Mapa de telas

```mermaid
flowchart TD
    A[Login] --> B[Home]
    A --> N[Cadastro]
    B --> C[Cardápio do restaurante]
    C --> D[Carrinho]
    D --> E[Pagamento]
    E --> F[Acompanhar pedido]
    F --> G[Avaliação]
    B --> H[Meus pedidos]
    B --> I[Perfil]
```

### Tela 1 — Login

```text
┌─────────────────────────┐
│                         │
│        🍽️ PedeAí        │
│                         │
│  ┌───────────────────┐  │
│  │ E-mail            │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ Senha             │  │
│  └───────────────────┘  │
│                         │
│  ┌───────────────────┐  │
│  │      ENTRAR       │  │
│  └───────────────────┘  │
│                         │
│  Esqueci minha senha    │
│  Não tem conta? Criar   │
└─────────────────────────┘
```

### Tela 2 — Home (lista de restaurantes)

```text
┌─────────────────────────┐
│ 📍 Rua das Flores, 120  │
│ ┌─────────────────────┐ │
│ │ 🔍 Buscar restaurante│ │
│ └─────────────────────┘ │
│ [Lanches][Pizza][Japa]  │
│ [Doces][Saudável][Mais] │
│                         │
│ ┌─────────────────────┐ │
│ │ [foto]  Burger Bom  │ │
│ │ ⭐ 4,8  30-40 min   │ │
│ │ Entrega R$ 5,00     │ │
│ └─────────────────────┘ │
│ ┌─────────────────────┐ │
│ │ [foto]  Pizza Nona  │ │
│ │ ⭐ 4,6  40-50 min   │ │
│ │ Entrega grátis      │ │
│ └─────────────────────┘ │
│                         │
│ 🏠 Início  📋 Pedidos 👤│
└─────────────────────────┘
```

### Tela 3 — Cardápio do restaurante

```text
┌─────────────────────────┐
│ ←  Burger Bom           │
│ ⭐ 4,8 · Lanches        │
│ Aberto até 23h          │
│─────────────────────────│
│ Mais pedidos            │
│ ┌─────────────────────┐ │
│ │ X-Burger     [foto] │ │
│ │ Pão, carne, queijo  │ │
│ │ R$ 22,00        [+] │ │
│ └─────────────────────┘ │
│ ┌─────────────────────┐ │
│ │ X-Bacon      [foto] │ │
│ │ Pão, carne, bacon   │ │
│ │ R$ 26,00        [+] │ │
│ └─────────────────────┘ │
│                         │
│ ┌─────────────────────┐ │
│ │ 🛒 Ver carrinho (2) │ │
│ └─────────────────────┘ │
└─────────────────────────┘
```

### Tela 4 — Carrinho e pagamento

```text
┌─────────────────────────┐
│ ←  Meu pedido           │
│─────────────────────────│
│ 1x X-Burger    R$ 22,00 │
│ 1x X-Bacon     R$ 26,00 │
│                         │
│ Subtotal       R$ 48,00 │
│ Entrega        R$  5,00 │
│ Total          R$ 53,00 │
│─────────────────────────│
│ Endereço de entrega     │
│ Rua das Flores, 120  ✏️ │
│                         │
│ Pagamento               │
│ (•) Pix                 │
│ ( ) Cartão de crédito   │
│ ( ) Dinheiro            │
│                         │
│ ┌─────────────────────┐ │
│ │   FINALIZAR PEDIDO  │ │
│ └─────────────────────┘ │
└─────────────────────────┘
```

### Tela 5 — Acompanhar pedido

```text
┌─────────────────────────┐
│ ←  Pedido #1042         │
│─────────────────────────│
│ ┌─────────────────────┐ │
│ │                     │ │
│ │   [ MAPA com a rota │ │
│ │     do entregador ] │ │
│ │                     │ │
│ └─────────────────────┘ │
│ Chegada em ~15 min      │
│                         │
│ ✅ Pedido confirmado    │
│ ✅ Em preparo           │
│ 🛵 Saiu para entrega    │
│ ⚪ Entregue             │
│                         │
│ Entregador: Carlos      │
│ ┌─────────────────────┐ │
│ │ 💬 Falar com entreg.│ │
│ └─────────────────────┘ │
└─────────────────────────┘
```

### Tela 6 — Painel do restaurante (web)

```text
┌──────────────────────────────────────────────────┐
│ PedeAí | Burger Bom                    👤 Sair   │
├────────────┬─────────────────────────────────────┤
│ 📋 Pedidos │  NOVOS        EM PREPARO    PRONTOS │
│ 🍔 Cardápio│ ┌─────────┐  ┌─────────┐ ┌────────┐ │
│ 📊 Vendas  │ │ #1042   │  │ #1040   │ │ #1038  │ │
│ ⚙️ Config. │ │ 2 itens │  │ 1 item  │ │ 3 itens│ │
│            │ │R$ 53,00 │  │R$ 22,00 │ │R$ 78,00│ │
│            │ │[Aceitar]│  │[Pronto] │ │[Entreg]│ │
│            │ └─────────┘  └─────────┘ └────────┘ │
└────────────┴─────────────────────────────────────┘
```

### Prompt para gerar as telas em IA (Gemini, ChatGPT etc.)

Se quiser imagens mais bonitas para anexar, use este prompt:

```text
Crie o design de uma tela de aplicativo mobile de delivery de comida chamado
"PedeAí". Estilo moderno e limpo, cores vermelho (#E63946), laranja (#F4A261)
e branco. Tela: [nome da tela, ex.: lista de restaurantes com busca,
categorias e cards com foto, nota e tempo de entrega]. Formato vertical de celular.
```

---

## Como rodar o projeto (futuro)

```bash
git clone https://github.com/SEU-USUARIO/pedeai.git
cd pedeai
docker compose up
```

## Licença

Projeto acadêmico, sem fins comerciais.
