# 🏗️ Technical Design Document (TDD)
### Sistema de Gestão de Vendas e Estoque (Local-First / SaaS)

---

## 1. Stack Tecnológica Definitiva


### 1.1 Aplicação Client (PDV, Tablets e Desktop)
* **Framework Multiplataforma:** **Flutter (Dart)**
* **Gerenciamento de Estado:** **Riverpod**
* **Banco de Dados Local:** **SQLite (via `drift`)**
  * *Justificativa:* Banco de dados relacional embarcado de domínio público (sem custos de licença), garantindo integridade referencial (`Foreign Keys`), transações ACID para operações de caixa/estoque e consultas tipadas em tempo de compilação.
---

### 1.2 Servidor Local / API da Intranet (Modelo Free)
* **Runtime / Framework:** **Node.js (TypeScript) com Fastify** (ou servidor HTTP embarcado em Dart/Flutter na máquina principal)
  * *Justificativa:* O Fastify possui baixíssimo consumo de memória RAM e alto throughput, ideal para rodar em segundo plano na máquina principal sem travar o computador do caixa.
* **Comunicação em Rede Local:** **HTTP/REST** + **WebSockets**
  * *Justificativa:* REST para requisições transacionais (vendas, trocas) e WebSockets para transmissão de atualizações de estoque em tempo real para todos os tablets conectados.

---


### 1.3 Backend e Nuvem (Modelo Pago / SaaS)
* **Linguagem / Framework:** **Node.js (TypeScript) com NestJS**
  * *Justificativa:* Unificação da stack de backend em TypeScript (sinergia direta com a API Fastify da Intranet) e arquitetura modular enterprise com injeção de dependência.
* **Banco de Dados Relacional:** **PostgreSQL** (com UUID v4, transações ACID e suporte a colunas JSONB para auditoria).
* **Infraestrutura / Cloud:** Docker, AWS (S3 para backups criptografados, ECS/EC2) ou plataformas gerenciadas como Supabase, Railway e Render.

#### 💰 Estimativa de Custos de Infraestrutura de Nuvem:
* **Plano Free (Local-First):** R$ 0,00/mês (roda localmente na máquina do cliente).
* **Fase Inicial / Validação (Até 50–100 lojas pagantes):** ~$14 a $25 USD / mês (aprox. R$ 75 a R$ 130/mês) utilizando Supabase, Railway ou Render.
* **Fase de Crescimento (100 a 500+ lojas pagantes):** ~$50 a $80 USD / mês (aprox. R$ 270 a R$ 430/mês) migrando para AWS (RDS + App Runner/ECS + S3).

---


## 2. Estimativa de Custos de Infraestrutura e Viabilidade Financeira (Plano Pago / SaaS)

No modelo **Local-First (Plano Free)**, o custo de servidor para a empresa é de **R$ 0,00**, pois a aplicação e o SQLite rodam localmente no hardware do próprio cliente.

Os custos de infraestrutura abaixo aplicam-se exclusivamente ao **Plano Pago (SaaS)**, onde a receita das assinaturas cobre com folga a operação na nuvem.

### 2.1 Projeção de Custos por Fase

| Fase do Projeto | Provedora Recomendada | Serviços Incluídos | Custo Estimado Mensal |
| :--- | :--- | :--- | :--- |
| **Fase Inicial / Validação**<br>*(Até 50–100 lojas pagantes)* | **Supabase / Railway / Render** | PostgreSQL Gerenciado + API NestJS + Auth + Storage de Backups | **~$14 a $25 USD / mês**<br>*(aprox. R$ 75 a R$ 130/mês)* |
| **Fase de Crescimento**<br>*(100 a 500+ lojas pagantes)* | **AWS (Amazon Web Services) / DigitalOcean** | AWS RDS (PostgreSQL) + App Runner/ECS (Docker) + S3 (Backups Criptografados) | **~$50 a $80 USD / mês**<br>*(aprox. R$ 270 a R$ 430/mês)* |

### 2.2 Análise de Viabilidade Financeira (Exemplo Prático)

> **Cenário:** Cobrança de uma mensalidade de **R$ 79,00 / mês** por loja no Plano Pago:
> * **10 clientes pagantes:** Receita Mensal = **R$ 790,00**
> * **Custo de Nuvem (Supabase/Railway):** **~R$ 130,00 / mês**
> * **Lucro Bruto Operacional:** **~R$ 660,00 / mês** *(Margem superior a 80%)*
> 
> *Nota: Conforme a base de assinantes cresce utilizando a mesma estrutura de banco na nuvem, o custo por cliente cai progressivamente, aumentando ainda mais a margem do SaaS.*

---

## 3. Arquitetura de Software (Clean Architecture / DDD)

A arquitetura do projeto adota o padrão **Clean Architecture / Domain-Driven Design (DDD)** unificado. Tanto o aplicativo client (**Flutter**) quanto os servidores backend (**Node.js com Fastify na Intranet e NestJS na Nuvem**) seguirão a mesma estrutura conceitual de 4 camadas desacopladas.

A regra de dependência é estrita e unidirecional: **as camadas externas dependem das internas, mas a camada Domain (o núcleo) é 100% isolada e nunca conhece nada do mundo externo ou de frameworks**.

---

### 3.1 Diagrama de Camadas e Fluxo de Execução

```text
┌───────────────────────────────────────────────────────────────────────────┐
│ 1. PRESENTATION (UI / Controllers / Pages / Endpoints HTTP)               │
└─────────────────────────────────────┬─────────────────────────────────────┘
                                      │
                                      ▼
┌───────────────────────────────────────────────────────────────────────────┐
│ 2. APPLICATION (Use Cases / DTOs / Riverpod Providers)                    │
└─────────────────────────────────────┬─────────────────────────────────────┘
                                      │
                                      ▼
┌───────────────────────────────────────────────────────────────────────────┐
│ 3. DOMAIN (Entities / Value Objects / Domain Services / Repositories)     │
└─────────────────────────────────────┬─────────────────────────────────────┘
                                      │
                                      ▼
┌───────────────────────────────────────────────────────────────────────────┐
│ 4. INFRASTRUCTURE (SQLite Drift / Fastify Client / PostgreSQL / Hardware) │
└───────────────────────────────────────────────────────────────────────────┘
```
Fluxo de Execução Prático (Exemplo: Realizar Venda/Caixa)
```text
[ Vendedora clica em "Finalizar Venda" / Requisição Wi-Fi ]
                         │
                         ▼
1. PRESENTATION    ──▶ Captura a ação no Widget/Page (Flutter) ou Controller HTTP (Fastify/Nest)
                         │
                         ▼
2. APPLICATION     ──▶ Executa o Caso de Uso (RealizarVendaUseCase) e gerencia o estado (Riverpod)
                         │
                         ▼
3. DOMAIN          ──▶ Valida as regras de negócio puras (Produto tem estoque? Regra de valor ok?)
                         │
                         ▼
4. INFRASTRUCTURE  ──▶ Salva no SQLite local (drift), envia via Wi-Fi/Nuvem e aciona impressora
```
### 3.2 Estrutura de Pastas do Client App (Flutter)

No aplicativo Flutter, o gerenciamento de estado e injeção de dependências fica a cargo do **Riverpod**, que reside na camada de `application`.
```text
lib/
├── domain/                  # 1. REGRAS PURAS (Entities e Contratos em Dart puro)
│   ├── entities/            # Objetos de negócio (ex: Venda, Sku, ItemCarrinho)
│   ├── value_objects/       # Objetos de valor com validação (ex: Cpf, PrecoCentavos, SkuCodigo)
│   ├── services/            # Serviços de domínio (regras complexas entre entidades)
│   └── repositories/        # Interfaces/Contratos (ex: i_venda_repository.dart)
│
├── application/             # 2. CASOS DE USO E ESTADO (Lógica da Aplicação)
│   ├── use_cases/           # Orquestração (ex: RealizarVendaUseCase, ProcessarTrocaUseCase)
│   ├── dtos/                # Data Transfer Objects (Formatos limpos de transferência)
│   └── providers/           # Riverpod Notifiers (Gerenciamento de estado da UI e Injeção)
│
├── presentation/            # 3. INTERFACE VISUAL (UI / Flutter)
│   ├── controllers/         # Lógica de formulários e estados puramente visuais
│   ├── pages/               # PdvPage, HistoricoVendasPage, TrocaPage
│   └── widgets/             # Botoes, CardsDeProduto, Modais, TabelaItens
│
├── infrastructure/          # 4. MUNDO EXTERNO DO APP (Drivers e Persistência)
│   ├── datasources/         # DriftLocalDb (SQLite), FastifyApiClient (HTTP/WebSocket)
│   ├── repositories/        # Implementação real (VendaRepositoryImpl)
│   └── drivers/             # Conexão com Impressora Térmica e Leitor de Código de Barras
│
└── shared/                  # 5. SUPORTE GLOBAL
    ├── errors/              # Erros customizados e exceções tratadas
    └── utils/               # Formatadores de moeda, data e utilitários
```
### 3.3 Estrutura de Pastas do Backend (Fastify Intranet / NestJS Nuvem)

No backend, a estrutura é perfeitamente simétrica, permitindo alternar entre o servidor local e a API na nuvem mantendo os mesmos conceitos.
```text
src/
├── domain/                  # 1. O CORAÇÃO (Regras de negócio puras, sem frameworks)
│   ├── entities/            # Entidades da loja (ex: Produto, Pedido, Usuario)
│   ├── value-objects/       # Objetos de valor com validação (ex: Cpf, Preco, Email)
│   ├── services/            # Domain Services (Regras complexas que cruzam entidades)
│   └── repositories/        # Interfaces/Contratos (Apenas diz o que o banco deve fazer)
│
├── application/             # 2. O FLUXO (Casos de uso do sistema)
│   ├── use-cases/           # Orquestração da lógica (ex: RealizarVenda, CadastrarProduto)
│   └── dtos/                # Data Transfer Objects (Formatos limpos de dados para o app)
│
├── presentation/            # 3. A ENTRADA (API / Endpoints)
│   ├── controllers/         # Recebe o JSON, valida e chama o Caso de Uso
│   ├── middlewares/         # Segurança da rede, Autenticação e logs de requisições
│   └── routes/              # Endpoints da API (ex: /produtos, /vendas)
│
├── infrastructure/          # 4. O EXTERNO (Banco de dados e Serviços)
│   ├── database/            # Conexão com o banco (SQLite/PostgreSQL)
│   ├── repositories/        # Implementação real das queries do banco de dados
│   └── providers/           # Serviços de infraestrutura (ex: Impressão, S3, Email)
│
└── shared/                  # 5. SUPORTE GLOBAL
    ├── errors/              # Tratamento padrão de erros da aplicação
    └── utils/               # Funções de ajuda comuns a todo o projeto
```
## 4. Padrão de Modelagem e Banco de Dados (Schema SQL Local)

Para garantir a integridade financeira e a consistência das sincronizações entre os tablets, o servidor da intranet e a nuvem, o banco de dados local SQLite adota convenções ricas e estritas de modelagem.

---

### 4.1 Diretrizes Obrigatórias de Modelagem

> 🛡️ **Regras Globais de Integridade Financeira & Dados:**
> * **Chaves Primárias (PKs):** Todas as tabelas usam `UUID v4` armazenado como `TEXT` (ex: `3a12b45c-091a-4281-912b-1234567890ab`). Isso permite que novos registros sejam criados offline em tablets secundários sem risco de colisão de IDs.
> * **Valores Monetários (Sem Float/Double):** Todo valor monetário é **estritamente gravado como `INTEGER` representando o valor em centavos**. Exemplo: R$ 49,90 é gravado como `4990`. Isso elimina qualquer risco de imprecisão de ponto flutuante em somatórias financeiras.
> * **Datas e Horários:** Registrados em formato `ISO-8601` em UTC como `TEXT` (ex: `2026-08-13T22:00:00Z`).
> * **Soft Delete (Exclusão Lógica):** Registros de entidades principais nunca são excluídos fisicamente com `DELETE`. Utilizam a coluna `is_deleted` (`INTEGER`: `0` para ativo, `1` para excluído) para permitir rastreabilidade e sincronização delta perfeita.

---

### 4.2 DDL do SQLite Local (Estrutura das Tabelas)

```sql
-- 1. Tabela de Produtos (Agrupador Pai)
CREATE TABLE produtos (
    id TEXT PRIMARY KEY NOT NULL,
    nome TEXT NOT NULL,
    categoria TEXT NOT NULL,
    marca TEXT,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    synced_at TEXT,
    is_deleted INTEGER NOT NULL DEFAULT 0
);

-- 2. Tabela de Variações de Estoque (SKU - Filha de Produtos)
CREATE TABLE variacoes_sku (
    id TEXT PRIMARY KEY NOT NULL,
    produto_id TEXT NOT NULL,
    sku_codigo TEXT UNIQUE NOT NULL,
    cor TEXT NOT NULL,
    tamanho TEXT NOT NULL,
    preco_venda_centavos INTEGER NOT NULL, -- R$ 49,90 = 4990
    estoque_atual INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    synced_at TEXT,
    is_deleted INTEGER NOT NULL DEFAULT 0,
    FOREIGN KEY (produto_id) REFERENCES produtos(id) ON DELETE RESTRICT
);

-- 3. Tabela de Vendas (Cabeçalho da Transação)
CREATE TABLE vendas (
    id TEXT PRIMARY KEY NOT NULL,
    vendedora_id TEXT NOT NULL,
    status TEXT NOT NULL CHECK(status IN ('CONCLUIDA', 'CANCELADA')),
    valor_total_centavos INTEGER NOT NULL,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    synced_at TEXT
);

-- 4. Tabela de Itens da Venda (Detalhes)
CREATE TABLE itens_venda (
    id TEXT PRIMARY KEY NOT NULL,
    venda_id TEXT NOT NULL,
    sku_id TEXT NOT NULL,
    quantidade INTEGER NOT NULL,
    preco_unitario_historico_centavos INTEGER NOT NULL, -- Congela o preço praticado no momento exato da venda
    created_at TEXT NOT NULL,
    FOREIGN KEY (venda_id) REFERENCES vendas(id) ON DELETE CASCADE,
    FOREIGN KEY (sku_id) REFERENCES variacoes_sku(id) ON DELETE RESTRICT
);

-- 5. Tabela de Audit Log / Movimentações de Estoque (Trilha de Auditoria)
CREATE TABLE movimentacoes_estoque (
    id TEXT PRIMARY KEY NOT NULL,
    sku_id TEXT NOT NULL,
    usuario_id TEXT NOT NULL,
    tipo_movimentacao TEXT NOT NULL CHECK(tipo_movimentacao IN ('ENTRADA', 'SAIDA', 'AJUSTE', 'TROCA')),
    quantidade INTEGER NOT NULL,
    motivo TEXT NOT NULL,
    created_at TEXT NOT NULL,
    FOREIGN KEY (sku_id) REFERENCES variacoes_sku(id) ON DELETE RESTRICT
);
```
## 5. Padrão de Gerenciamento de Estado (Riverpod)

A camada de `presentation` reage às mudanças de estado da camada de `application` através do **Riverpod (2.x/3.x)**, garantindo imutabilidade e testes desacoplados da UI.

### Diretrizes do Riverpod no App:
* **Classes Notifier:** Toda lógica de estado de tela (ex: Carrinho, Lista de Produtos) utiliza `Notifier` ou `AsyncNotifier`.
* **Estados Imutáveis:** Os estados são representados por classes com método `copyWith()`.
* **Cálculos de Tela:** Toda operação financeira na memória calcula estritamente inteiros (centavos) antes de emitir o novo estado para a UI.
---

## 6. Estratégia de Sincronização e Resolução de Conflitos

A arquitetura **Local-First** exige um mecanismo resiliente para garantir que os dados do SQLite local nos tablets/PCs sejam sincronizados com o banco central da Intranet (Fastify) e posteriormente com a Nuvem (PostgreSQL/NestJS), mesmo em cenários de oscilação de rede Wi-Fi.

---

### 6.1 Estratégia de Sincronização Delta
* **Controle por Timestamps:** Toda tabela sincronizável possui as colunas `created_at`, `updated_at` e `synced_at`.
* **Payload Enxuto:** Apenas os registros onde `updated_at > synced_at` são enviados na requisição, minimizando o uso da banda de rede local.
* **Fila Offline (Offline Queue):** Se o tablet perder a conexão Wi-Fi com o servidor local, as vendas e movimentações são salvas em uma fila de transações pendentes no SQLite e processadas automaticamente assim que o link for reestabelecido.

---

### 6.2 Política de Resolução de Conflitos

| Tipo de Dado | Estratégia de Resolução | Justificativa |
| :--- | :--- | :--- |
| **Cadastros (Produtos, SKUs, Clientes)** | *Last Write Wins* (A última escrita prevalece) | Garante que alterações cadastrais feitas pelo gerente sobrescrevam dados desatualizados. |
| **Financeiro e Estoque (Vendas, Trocas, Logs)** | *Append-Only / Fila Estrita por Timestamp* | Vendas e baixas de estoque **nunca são sobrescritas**. São registradas como eventos sequenciais para preservar o histórico e auditabilidade. |

---

## 7. Segurança e Controle de Acesso (RBAC)

Para evitar fraudes financeiras e operações não autorizadas no caixa, a aplicação implementa um modelo de **Role-Based Access Control (RBAC)** estrito.

---

### 7.1 Perfis de Acesso (Roles)

* 👤 **Vendedora / Operadora de Caixa:**
  * Permissões: Realizar vendas, consultar produtos e estoque, solicitar trocas/devoluções e consultar o próprio histórico diário.
  * Restrições: Não pode conceder descontos acima do limite pré-configurado, cancelar vendas, realizar sangria de caixa ou alterar preços de SKUs.

* 🗝️ **Gerente / Administrador:**
  * Permissões: Acesso total. Aprovação de trocas manuais, autorização de cancelamentos de venda, sangria/suprimento de caixa, ajuste manual de estoque e acesso a relatórios consolidados.

---

### 7.2 Autenticação Local Ágil
* **PIN Numérico de Troca Rápida:** Troca de operadora no tablet através de um PIN numérico individual de 4 a 6 dígitos (sem necessidade de digitar e-mail e senha complexos a cada atendimento).
* **Logs de Auditoria de Ação Sensível:** Operações que exigem liberação do gerente gravam o `usuario_id` do gerente autorizador na tabela de auditoria.

---

## 8. Estratégia de Testes e Qualidade (QA)

A garantia de qualidade é dividida em três níveis de testes automatizados para assegurar estabilidade financeira e de sincronização:

---

### 8.1 Testes Unitários (Domain & Application)
* **Foco:** Validação isolada de regras de negócio puras (sem subir telas ou banco de dados).
* **Exemplos de Cobertura:**
  * Cálculo correto de abatimentos, trocas $1 \times 1$ e saldos em centavos (`int`).
  * Regras dos Casos de Uso (`RealizarVendaUseCase`, `ProcessarTrocaUseCase`).
  * Validação das regras do `CarrinhoPdvNotifier` (impedir adição de SKU sem estoque).

### 8.2 Testes de Integração (Data & Infrastructure)
* **Foco:** Persistência no SQLite (`drift`) e comunicação de rede.
* **Exemplos de Cobertura:**
  * Execução de transações ACID atômicas no banco local (se a gravação da venda falhar, o estoque do SKU não deve ser baixado).
  * Envio e recebimento correto de payloads JSON pela API Fastify da Intranet.

### 8.3 Testes de Interface (Widget Tests - Presentation)
* **Foco:** Fluxos visuais críticos no app Flutter.
* **Exemplos de Cobertura:**
  * Comportamento do carrinho ao bipar um código de barras.
  * Abertura do modal de autorização de gerente ao tentar aplicar um desconto.
