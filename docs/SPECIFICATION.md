# ESPECIFICAÇÃO — SISTEMA DE GERENCIAMENTO DE ESTOQUE E VENDAS PARA LOJA DE ROUPAS

**Metodologia:** Spec-Driven Development (SDD)  
**Tipo de aplicação:** Sistema de gerenciamento de estoque e vendas  
**Domínio:** Comércio varejista de roupas  
**Status:** Especificação inicial  
**Versão:** 1.0

----------

# 1. VISÃO GERAL

A aplicação é um sistema de gerenciamento de estoque e vendas voltado ao comércio varejista de roupas. O sistema deve manter o controle rigoroso dos produtos e suas variações, registrando entradas, saídas, vendas, devoluções, trocas e cancelamentos.

O principal objetivo é prover rastreabilidade total das operações, permitindo consultar:
- **Estoque:** Disponibilidade por variação, produtos com estoque baixo ou esgotado e histórico de movimentações.
- **Vendas:** Histórico de transações, itens vendidos, faturamento por período, forma de pagamento e vendedora responsável.
- **Pós-venda:** Devoluções e trocas (com preços históricos, tratamento de diferenças e emissão de vouchers) e responsabilidade por autorizações.
- **Governança:** Controle de acesso por usuário e auditoria de quem realizou/autorizou cada operação.

O estoque é uma informação crítica do negócio: vendas, trocas e devoluções geram obrigatoriamente movimentações de estoque rastreáveis e vinculadas à transação original.

----------
# 2. OBJETIVOS DO SISTEMA

## 2.1 Objetivo principal
Criar uma aplicação capaz de gerenciar o estoque e o fluxo de vendas de uma loja de roupas, garantindo consistência transacional e sincronia entre o estoque físico e os registros do sistema.

## 2.2 Objetivos específicos
O sistema deverá:
1. Gerenciar catálogo de produtos estruturado por variações (grade de tamanho/cor/tipo).
2. Garantir baixa e reposição automática de estoque vinculadas a vendas, cancelamentos, devoluções e trocas.
3. Assegurar rastreabilidade de preços históricos e de responsabilidade de usuários (autenticação e autorização).
4. Suportar regras flexíveis de pós-venda (devoluções/trocas parciais, geração de vouchers e acerto de diferenças).
5. Fornecer indicadores de desempenho de vendas e alertas de estoque.
----------

# 3. ESCOPO

## 3.1 Funcionalidades incluídas (MVP / V1)

- **Acesso e Segurança:** Cadastro, autenticação, autorização por perfis (Administrador, Gerente, Vendedora) e auditoria de ações.
- **Gestão de Catálogo:** Cadastro e consulta de marcas, categorias, produtos e variações (preço, tamanho, cor, referência).
- **Gestão de Estoque:** Entrada manual, saída manual (perdas/avarias), consultas de saldo, alertas de estoque baixo/zerado e histórico de movimentações.
- **Módulo de Vendas:** Registro de vendas com múltiplos itens, associação de vendedora, formas de pagamento, baixa automática e cancelamento.
- **Módulo de Pós-Venda (Devoluções e Trocas):** 
  - Registro de devoluções parciais ou totais associadas à venda original.
  - Registro de trocas por itens de valor igual, maior ou menor (com emissão de voucher ou cobrança de diferença).
  - Retorno condicional ao estoque (somente se o item devolvido estiver apto).
  - Exigência de autorização superior (Gerente/Admin).

## 3.2 Fora do escopo inicial

Não fazem parte da primeira versão:
- Emissão de Nota Fiscal (NFC-e / NF-e) e integrações fiscais;
- Integração com e-commerce, marketplaces ou redes sociais;
- Programa de fidelidade;
- Gestão financeira completa (Contas a Pagar/Receber, Folha de Pagamento, Gestão de Fornecedores);
- Previsão de vendas por Inteligência Artificial.
----------

# 4. CONCEITO PRINCIPAL DO DOMÍNIO

A aplicação estrutura seus dados na seguinte hierarquia fundamental:

**Produto → Variação (SKU) → Estoque → Movimentação → Venda → Devolução/Troca**

- **Produto:** Modelo principal comercializado (ex: *Camiseta Básica*). Guarda informações gerais como nome, marca e categoria.
- **Variação (SKU):** A unidade comercializável concreta, definida pela combinação de características físicas (ex: *Camiseta Básica - Preto / M*). O estoque é controlado **exclusivamente no nível da Variação**.
- **Estoque:** Quantidade física disponível de uma Variação.
- **Movimentação:** Registro imutável de alteração no estoque (Entrada/Saída).
- **Venda:** Registro de saída comercial de variações.
- **Devolução / Troca:** Operações de pós-venda vinculadas obrigatoriamente a uma Venda prévia, respeitando os preços históricos praticados.
----------

# 5. CLASSIFICAÇÃO DE PRODUTOS (CATEGORIAS E MARCAS)

Os produtos devem ser agrupados por Categorias e Marcas para fins de organização, busca e relatórios.

- **Categorias:** Classificam o tipo do produto (ex: Camisetas, Calças, Vestidos). Um produto pertence a uma única categoria.
- **Marcas:** Identificam o fabricante/marca (ex: Nike, Adidas). Um produto pertence a uma única marca.

**Regras:**
1. Categorias e Marcas possuem identificadores únicos próprios.
2. O cadastro deve ser dinâmico (permitir inclusão/edição/inativação via sistema).
3. A inativação de uma Marca ou Categoria não apaga nem altera o histórico dos produtos a ela associados.
----------

# 6. PRODUTOS E VARIAÇÕES (SKU)

## 6.1 Produto (Modelo Base)
O Produto representa a linha ou modelo comercializado pela loja (ex: *Camiseta Básica*).

**Atributos do Produto:**
- Identificador Único (UUID v4)
- Nome / Título
- Descrição
- Categoria (vínculo obrigatório)
- Marca (vínculo obrigatório)
- Status (Ativo / Inativo)
- Data de Criacao e Atualização

## 6.2 Variação de Produto (SKU - Stock Keeping Unit)
A Variação representa a unidade concreta comercializável e estocável de um produto, definida pela combinação de atributos físicos (tamanho, cor, estampa, etc.).

**Atributos da Variação:**
- Identificador Único (UUID v4 - estável durante todo o ciclo de vida)
- Produto Pai (referência do produto)
- Atributos Específicos (ex: Cor: Preto, Tamanho: M)
- Preço Atual de Venda[cite: 2]
- Quantidade em Estoque[cite: 2]
- Estoque Mínimo[cite: 2]
- Status (Ativo / Inativo)[cite: 2]

**Regras de Negócio de Catálogo:**
1. O estoque é mantido e controlado **exclusivamente no nível da Variação (SKU)**, nunca no produto principal[cite: 2].
2. O sistema deve permitir busca e filtragem por qualquer atributo (Nome, Categoria, Marca, Tamanho, Cor, Status)[cite: 2].
3. Alterações no preço atual da variação **não afetam** vendas, devoluções ou trocas já realizadas (preservação do preço histórico)[cite: 2].
----------

# 7. GESTÃO DE ESTOQUE E MOVIMENTAÇÕES

O estoque representa a quantidade física real disponível de cada Variação (SKU)[cite: 2]. Ele é tratado como dado crítico de negócio[cite: 2].

## 7.1 Regras de Saldo e Alertas
1. **Não Negatividade:** O saldo de estoque nunca poderá ficar negativo ( $Quantidade \ge 0$ )[cite: 2].
2. **Estoque Mínimo e Alertas:** Cada variação pode ter um limiar de estoque mínimo cadastrado[cite: 2]. O sistema deve classificar o saldo nas seguintes visões[cite: 2]:
   - *Estoque Normal:* Saldo > Estoque Mínimo[cite: 2]
   - *Estoque Baixo:* Saldo $\le$ Estoque Mínimo[cite: 2]
   - *Sem Estoque (Zerado):* Saldo = 0[cite: 2]

## 7.2 Imutabilidade e Rastreabilidade (Movimentações)
Nenhuma quantidade de estoque é alterada diretamente sem o registro de um **Histórico de Movimentação (Audit Log)**[cite: 2].

**Tipos de Movimentação:**
- **Entrada (+):** Reposição de fornecedor, devolução de cliente, retorno por troca ou ajuste positivo de inventário[cite: 2].
- **Saída (-):** Venda ao cliente, envio em troca, avaria/perda/extravio, uso interno ou ajuste negativo de inventário[cite: 2].

**Atributos de uma Movimentação:**
- ID da Movimentação (UUID v4)[cite: 2]
- ID da Variação (SKU)[cite: 2]
- Tipo (Entrada / Saída)[cite: 2]
- Quantidade Movimentada (valor estritamente positivo)[cite: 2]
- Motivo / Justificativa (ex: Venda, Devolução, Perda)[cite: 2]
- Usuário Responsável (ID do usuário logado)[cite: 2]
- Data e Hora (Timestamp)[cite: 2]
- Vínculo (ID da Venda, Troca ou Devolução, quando aplicável)[cite: 2]
----------

# 8. AJUSTES MANUAIS DE ESTOQUE (ENTRADAS E SAÍDAS AVULSAS)

O sistema deve permitir entradas e saídas de estoque não atreladas diretamente ao PDV (vendas automáticas)[cite: 2].

1. **Entrada Manual:** Utilizada para compras/reposição de mercadorias ou acertos de balanço[cite: 2]. Exige a indicação do SKU, quantidade, motivo e usuário logado[cite: 2].
2. **Saída Manual:** Utilizada para avarias, perdas, roubos ou uso próprio da loja[cite: 2]. 
   - *Validação Obrigatória:* O sistema deve checar se a quantidade a ser retirada é menor ou igual ao saldo atual disponível. Caso contrário, a operação deve ser bloqueada[cite: 2].
----------

# 9. MÓDULO DE VENDAS (PDV)

O Módulo de Vendas é responsável por registrar a saída comercial de mercadorias, calculando o valor total, vinculando o atendimento ao usuário e atualizando automaticamente o estoque.

## 9.1 Estrutura do Registro de Venda
Uma Venda representa uma transação comercial finalizada e é composta por:

1. **Dados Gerais da Venda:**
   - ID da Venda (UUID v4)
   - Data e Hora (Timestamp)
   - Vendedora Responsável (ID do usuário logado)[cite: 2]
   - Status (Concluída ou Cancelada)[cite: 2]
   - Valor Total e Subtotais[cite: 2]
   - Forma(s) de Pagamento[cite: 2]

2. **Itens da Venda:**
   - Variação Vendida (SKU)[cite: 2]
   - Quantidade Vendida[cite: 2]
   - Preço Unitário Praticado (Preço Histórico imutável gravado no momento do checkout)[cite: 2]
   - Subtotal do Item[cite: 2]

3. **Forma de Pagamento:**
   - Identificação do método utilizado (ex: Dinheiro, Cartão de Crédito, Cartão de Débito, PIX, Voucher)[cite: 2].
   - *Nota:* O sistema deve permitir consultas e relatórios filtrados por forma de pagamento e por vendedora[cite: 2].

## 9.2 Regras do Processamento da Venda

1. **Preço Histórico Imutável:** Alterações posteriores no preço de tabela do cadastro do produto não afetam vendas já concluídas[cite: 2].
2. **Baixa Automática de Estoque:** A conclusão de uma venda dispara automaticamente a baixa de estoque dos SKUs vendidos, gerando os devidos registros de movimentação do tipo Saída[cite: 2].
3. **Atomicidade:** A venda e a baixa de estoque formam uma única operação transacional[cite: 2]. Caso o saldo de algum item seja insuficiente, a venda é bloqueada integralmente[cite: 2].

## 9.3 Cancelamento de Venda
 O cancelamento é a invalidação de uma transação e difere das operações de troca ou devolução[cite: 2].

**Regras do Cancelamento:**
1. A venda cancelada tem seu status alterado para `Cancelada`, preservando todo o seu histórico no banco de dados (nunca é apagada)[cite: 2].
2. O sistema gera automaticamente uma movimentação de estoque do tipo **Entrada (+)** para estornar os produtos ao saldo disponível[cite: 2].
3. O cancelamento exige o registro do usuário responsável e da data/hora da operação[cite: 2].
----------

# 10. MÓDULO DE PÓS-VENDA (DEVOLUÇÕES E TROCAS)

O módulo de pós-venda gerencia as operações de devolução e troca de produtos, garantindo a integridade do estoque, o respeito aos preços históricos praticados e o controle de autorizações.

## 10.1 Regras Gerais e Preço Histórico
1. **Vínculo Obrigatório:** Toda devolução ou troca deve estar obrigatoriamente vinculada a uma Venda original cadastrada[cite: 2].
2. **Preço Histórico:** A base financeira para cálculo do produto devolvido é estritamente o valor efetivamente pago pelo cliente na venda original[cite: 2]. Alterações subsequentes no preço do produto não alteram o valor a ser considerado[cite: 2].
3. **Estado do Produto e Estoque:** Itens devolvidos em estado de novo e aptos para revenda geram movimentação de **Entrada (+)** no estoque[cite: 2]. Itens avariados ou sem condições de revenda são registrados, mas não retornam ao saldo disponível de estoque[cite: 2].
4. **Devoluções Parciais:** O sistema deve permitir a devolução ou troca parcial dos itens de uma venda, assim como de frações da quantidade de um mesmo item[cite: 2].
5. **Controle de Teto Devolvível:** O sistema deve validar a quantidade já devolvida ou trocada previamente para impedir estornos em duplicidade ou acima do total comprado na venda original[cite: 2].

## 10.2 Devoluções (Sem Troca)
A devolução ocorre quando o cliente devolve um produto sem realizar a compra imediata de um novo item[cite: 2].

**Fluxo Financeiro:**
O valor apurado pode ser estornado ao cliente ou convertido em **Voucher (Cupom de Crédito)** para compras futuras[cite: 2].


## 10.3 Troca de Produtos
A troca é a operação em que o cliente devolve um ou mais itens e leva novos produtos. O sistema trata a troca como uma operação lógica atômica (a entrada do item antigo e a saída do novo ocorrem simultaneamente)[cite: 2].

### Regra Especial: Troca Direta (Mesmo Produto / Grade)
Quando a troca for do **mesmo produto**, variando apenas atributos de grade (como **tamanho ou cor**), a operação é tratada como **Troca Direta (1 por 1)**:
- O valor atual do produto no cadastro **é desconsiderado**.
- Não há cálculo de diferença financeira, cobrança nem emissão de voucher ( $Diferença = 0$ ).
- O sistema apenas realiza a equivalência das peças e executa as devidas movimentações de estoque (Entrada do SKU devolvido / Saída do novo SKU).

### Tratamento de Diferenças de Valor (Produtos Diferentes):
Para trocas entre produtos distintos, a base financeira do item devolvido é o preço histórico pago[cite: 2]:

| Cenário | Regra do Sistema |
| :--- | :--- |
| **Troca de Grade (Mesmo Produto)** | Troca direta ($1 \times 1$). Valor atual ignorado ($Diferença = 0$). |
| **Novo item tem valor MAIOR** | O cliente paga a diferença. O sistema registra o valor adicional e a forma de pagamento[cite: 2]. |
| **Novo item tem valor MENOR** | O saldo restante a favor do cliente é convertido em **Voucher (Cupom de Crédito)** ou utilizado para abatimento na operação[cite: 2]. |
| **Novo item tem valor IGUAL** | Operação zerada ($Diferença = 0$). Não há cobrança nem emissão de crédito[cite: 2]. |

## 10.4 Governança e Controle de Acesso
1. **Autorização Superior:** A realização de trocas e devoluções exige obrigatoriamente a validação/autorização de um usuário com perfil **Gerente** ou **Administrador**[cite: 2].
2. **Restrição do Perfil Vendedora:** O perfil **Vendedora** não possui permissão para aprovar ou efetivar operações de pós-venda isoladamente[cite: 2].
3. **Auditoria Dupla:** O registro de pós-venda deve armazenar tanto o ID da vendedora que operou o caixa quanto o ID do responsável (Gerente/Admin) que autorizou a transação[cite: 2].
----------

# 11. CONTROLE DE ACESSO E SEGURANÇA (RBAC)

O sistema adota o modelo de Controle de Acesso Baseado em Perfis (RBAC - *Role-Based Access Control*), onde cada ação no sistema depende do nível do usuário logado.


# 11. CONTROLE DE ACESSO E SEGURANÇA (RBAC)

## 11.1 Perfis de Usuário e Permissões

| Perfil | Descrição e Escopo de Acesso |
| :--- | :--- |
| **Vendedora** | Acesso operacional básico de PDV: consulta de catálogo/estoque e registro de vendas simples. **Bloqueada** para cadastros, alterações de preço, entradas/saídas manuais de estoque, cancelamento de vendas e aprovação de trocas/devoluções[cite: 2]. |
| **Gerente** | Acesso operacional e de gestão local: tudo o que a Vendedora faz, **além de cadastrar novos produtos/variações**, autorizar trocas/devoluções, realizar ajustes manuais de estoque, efetuar cancelamentos e visualizar relatórios operacionais do dia a dia[cite: 2]. |
| **Administrador** | Acesso total e estratégico ao sistema: gestão de usuários/senhas, parametrização global do sistema, alteração/exclusão de regras do negócio e visualização de relatórios gerenciais, financeiros e de auditoria completos[cite: 2]. |

## 11.2 Regras de Autenticação e Sessão
1. **Identificação Obrigatória:** Todas as operações (vendas, movimentações, trocas, cancelamentos) são vinculadas imutavelmente ao ID do usuário logado[cite: 2].
2. **Autorização Pontual (Elevação de Privilégio):** Quando uma Vendedora tenta realizar uma operação restrita (ex: troca de produto), o sistema deve solicitar as credenciais (senha/PIN) de um Gerente ou Administrador para autorizar a ação sem deslogar a Vendedora[cite: 2].
----------

# 12. REGRAS DE INTEGRIDADE, VALIDAÇÕES E AUDITORIA

## 12.1 Validações Obrigatórias do Sistema (Integridade)
O sistema deve implementar bloqueios rígidos em nível de aplicação e banco de dados:

1. **Bloqueio de Estoque Negativo:** Nenhuma operação (venda ou saída manual) pode ser concluída se a quantidade solicitada for maior que o saldo disponível ($Saldo \ge 0$)[cite: 2].
2. **Validação de Preços e Valores:** Preços de venda e quantidades devem ser estritamente maiores que zero ($> 0$)[cite: 2].
3. **Inviolabilidade de Histórico:** Registros de Vendas, Cancelamentos, Trocas e Movimentações de Estoque **nunca são excluídos (`DELETE`)** do banco de dados[cite: 2]. Operações de anulação usam estornos e alteração de status (`Cancelado`)[cite: 2].
4. **Validação de Duplicidade no Pós-Venda:** O sistema deve verificar a quantidade total já devolvida de uma venda para impedir devolução/troca em duplicidade[cite: 2].

## 12.2 Registro de Auditoria (Audit Log Global)
Qualquer alteração relevante no estado do sistema gera um registro de auditoria imutável[cite: 2].

**Eventos Auditados Obrigatórios:**
- Login/Logout e tentativas de acesso negadas;
- Alterações no cadastro de produtos e preços;
- Entradas e saídas manuais de estoque (com justificativa)[cite: 2];
- Conclusão e cancelamento de vendas[cite: 2];
- Aprovação de trocas e devoluções (gravando operador e autorizador)[cite: 2].

## 12.3 Tratamento de Erros e Feedback ao Usuário
1. **Mensagens Claras:** Falhas no sistema ou bloqueios de regra de negócio devem exibir mensagens amigáveis e explicativas ao usuário (ex: *"Saldo insuficiente em estoque. Disponível: 2 unidades"* em vez de códigos de erro de banco de dados)[cite: 2].
2. **Atomicidade e Rollback:** Se uma operação composta falhar em qualquer etapa (ex: erro ao gravar forma de pagamento após baixar o estoque), toda a transação deve ser revertida (*rollback*) para manter os dados consistentes[cite: 2].

----------

# 13. REGRAS DE NEGÓCIO

### RN01 — Estoque não pode ser negativo
Nenhuma operação poderá resultar em quantidade negativa.

### RN02 — Venda exige estoque
Uma venda somente poderá ser concluída quando houver estoque suficiente para todos os itens.

### RN03 — Cada variação possui estoque independente
A quantidade de uma variação não poderá alterar diretamente a quantidade de outra variação.

### RN04 — Venda reduz estoque
A conclusão de uma venda deverá gerar uma saída das respectivas quantidades.

### RN05 — Cancelamento devolve estoque
O cancelamento deverá devolver ao estoque as quantidades correspondentes.

### RN06 — Histórico não deve ser perdido
Vendas e movimentações relevantes não deverão ser apagadas simplesmente para remover informações da interface.

### RN07 — Preço histórico
O preço registrado no item da venda deverá permanecer mesmo após alterações futuras no preço do produto.

### RN08 — Produto inativo não pode ser vendido
Produtos ou variações inativos não poderão participar de novas vendas.

### RN09 — Quantidade deve ser válida
Quantidades de estoque e venda deverão ser valores válidos e não negativos.

### RN10 — Venda deve possuir pelo menos um item
Não deverá existir venda sem produtos.

### RN11 — Venda deve possuir responsável
Toda venda deverá estar associada ao usuário que realizou a operação.

### RN12 — Venda deve possuir forma de pagamento
Toda venda deverá registrar a forma de pagamento utilizada.

### RN13 — Operações de estoque devem possuir responsável
Operações manuais de entrada ou saída deverão registrar o usuário responsável.

### RN14 — Usuário inativo não pode realizar operações
Usuários inativos não poderão realizar operações protegidas.

### RN15 — Devolução parcial é permitida
Uma devolução poderá abranger somente parte dos itens de uma venda.

### RN16 — Devolução parcial de quantidade é permitida
Uma devolução poderá abranger somente parte da quantidade de um determinado item.

### RN17 — Devolução sem troca é permitida
O cliente poderá devolver uma mercadoria sem receber outro produto, desde que esteja dentro do prazo definido pela loja.

### RN18 — Troca por produto de maior valor é permitida
O cliente poderá escolher produto de maior valor e deverá pagar a diferença.

### RN19 — Troca por produto de menor valor é permitida
O cliente poderá escolher produto de menor valor.
O valor restante poderá ser utilizado em outro produto ou convertido em voucher da loja, conforme as opções disponíveis.

### RN20 — Troca por produto diferente é permitida
O produto recebido na troca não precisa ser da mesma categoria, modelo, marca, tamanho ou cor do produto originalmente comprado.

### RN21 — Preço histórico da compra deve ser preservado
O valor utilizado como referência para a mercadoria originalmente adquirida deverá ser o preço praticado na compra.

### RN22 — Produto devolvido deve estar em condição de novo
Para retornar ao estoque disponível, a mercadoria devolvida ou recebida em troca deverá estar em estado de novo e apta para nova comercialização.

### RN23 — Prazo de troca e devolução é definido pela loja
O sistema deverá respeitar o prazo configurado pela loja.

### RN24 — Troca exige autorização
Somente gerente ou administrador poderá realizar ou autorizar uma troca.

### RN25 — Vendedora não pode realizar troca
A vendedora não poderá realizar ou autorizar trocas.

### RN26 — Uma venda pode possuir múltiplas operações
Uma mesma venda poderá possuir mais de uma devolução ou troca.

### RN27 — A mesma quantidade não pode ser utilizada duas vezes
Uma quantidade de produto que já tenha sido devolvida ou trocada não poderá ser utilizada novamente em outra operação.

### RN28 — Troca gera entrada e saída
Uma troca deverá gerar entrada do produto devolvido e saída do produto entregue, quando aplicável.

### RN29 — Diferença de valor deve ser registrada
Toda diferença de valor decorrente de troca deverá ser registrada.

### RN30 — Pagamento da diferença é escolhido pelo cliente
Quando houver diferença a pagar, o cliente poderá escolher a forma de pagamento disponibilizada pela loja.

### RN31 — Voucher deve possuir rastreabilidade
Vouchers gerados em decorrência de trocas deverão possuir identificação e valor rastreável.

----------

# 14. RELATÓRIOS E INDICADORES DE DESEMPENHO

O sistema deve fornecer relatórios filtráveis por período (dia, semana, mês, intervalo customizado) com opção de exportação/visualização simples.

## 14.1 Módulos de Relatórios
1. **Relatório de Vendas:** Faturamento total, quantidade de itens vendidos, ticket médio e vendas discriminadas por vendedora e por forma de pagamento (Pix, Cartão, Dinheiro).
2. **Relatório de Estoque:** Posição atual do estoque por SKU, listagem de produtos com estoque baixo/zerado (para reposição) e histórico de movimentações.
3. **Relatório de Pós-Venda:** Histórico de devoluções e trocas realizadas, motivos registrados, valores de vouchers emitidos e lista de autorizadores (Gerentes/Admins).
4. **Relatório de Auditoria (Admin):** Log de alterações de cadastros, preços, exclusões lógicas e acessos ao sistema.
---

# 15. ARQUITETURA DE DADOS: LOCAL-FIRST E NUVEM (PLANO FREE VS. PAGO)

Para viabilizar a estratégia comercial do software (versão gratuita de entrada e plano pago escalável), a aplicação é projetada sob o paradigma **Local-First**.

## 15.1 Modelo Free (Local-First / Rede Local)
- **Armazenamento:** O banco de dados (ex: SQLite / Isar) reside **100% localmente** no dispositivo principal/servidor da loja (PC ou Tablet Principal).
- **Independência de Internet:** O sistema funciona de forma totalmente autônoma e offline. NENHUM dado depende de conexão com servidor externo/nuvem para funcionar.
- **Identificadores:** Todos os registros utilizam **UUID v4** como Chave Primária, garantindo a unicidade dos dados.
- **Multi-dispositivo Local (Opcional):** Permite a conexão de 2 ou mais tablets/caixas operando simultaneamente, desde que estejam conectados à **mesma rede Wi-Fi local** da loja, comunicando-se diretamente com o dispositivo principal.

## 15.2 Modelo Pago / SaaS (Nuvem / Multi-dispositivo)
- **Sincronização Assíncrona:** Os dados locais são sincronizados em segundo plano com um banco de dados central na nuvem quando houver conexão com a internet[cite: 2].
- **Multi-dispositivo:** Permite que múltiplos caixas/tablets na mesma loja operem simultaneamente sem conflito de IDs (graças ao UUID v4)[cite: 2].
- **Backup Automático:** Redundância e segurança dos dados gravados na nuvem[cite: 2].

## 15.3 Regra de Transição Sem Atrito (Upgrade Free → Pago)
A migração do plano Gratuito para o Pago deve ocorrer de forma **transparente para o usuário**, sem perda de histórico[cite: 2]:

1. Quando a loja assina o plano Pago, a aplicação envia todo o banco de dados local existente (Produtos, Vendas, Clientes, Log) para a nuvem de uma só vez[cite: 2].
2. Como os dados locais já usam **UUID v4** e estrutura de **Audit Log imutável**, não ocorre choque de dados nem necessidade de reestruturação de banco[cite: 2].
3. A partir desse momento, a loja ativa os recursos de backup na nuvem, multi-dispositivos e relatórios remotos[cite: 2].

----------

# 16. REQUISITOS NÃO-FUNCIONAIS (DESEMPENHO, USABILIDADE E IMPRESSÃO)

## 16.1 Desempenho e Disponibilidade
1. **Tempo de Resposta no PDV:** O registro de itens e a consulta de estoque local devem responder em tempo sub-segundo ($< 500\text{ms}$).
2. **Operação Offline Total:** Nenhuma falha de conexão de internet pode travar a navegação local do caixa ou o fechamento de vendas no modelo Intranet/Local.

## 16.2 Interface (UI/UX) e Usabilidade
1. **Design Responsivo:** A interface deve ser otimizada para uso em telas sensíveis ao toque (Tablets) e monitores padrão de computador (Desktop).
2. **Eficiência no PDV:** O fluxo de fechamento de venda deve exigir o mínimo de cliques/toques possíveis, permitindo atalhos de teclado para navegação rápida.

## 16.3 Impressão de Comprovantes
1. **Recibo Não-Fiscal:** O sistema deve suportar a emissão/impressão de comprovantes de venda, troca e vouchers de crédito em impressoras térmicas (ex: ESC/POS de 58mm ou 80mm).
2. **Segurança do Comprovante:** O recibo deve conter o ID único da Venda (UUID v4), itens, vendedora e valor total para conferência na devolução.

---

# 17. SEGURANÇA DE DADOS, BACKUP E EXPORTAÇÃO

## 17.1 Backup e Restauração
1. **Backup Local (Plano Free):** Permite a geração manual e automática de cópias de segurança do banco de dados local (arquivo comprimido `.db`/`.sqlite`).
2. **Backup na Nuvem (Plano Pago):** Rotina automática diária de backup criptografado com histórico de restauração (*Point-in-Time Recovery*).

## 17.2 Exportação de Dados
1. **Relatórios e Dados de Vendas:** O sistema deve permitir a exportação de listagens e relatórios nos formatos CSV, PDF e JSON para contabilidade ou conferência externa.

---

# 18. MANUTENÇÃO, LOGS DE SISTEMA E TOLERÂNCIA A FALHAS

1. **Logs de Erro (App Logs):** Erros de execução, exceções não tratadas ou falhas de comunicação via Intranet devem ser salvos em um arquivo de log local (giratório) para diagnóstico técnico sem expor dados sensíveis.
2. **Recuperação de Falhas:** Em caso de queda brusca de energia ou fechamento repentino durante uma venda, o sistema deve descartar a transação incompleta no momento da reinicialização, mantendo o banco de dados íntegro.

---

# 19. GLOSSÁRIO DE TERMOS TÉCNICOS

- **SKU (Stock Keeping Unit):** Código único que identifica exatamente uma variação específica de produto (Cor + Tamanho).
- **UUID v4:** Identificador Único Universal gerado aleatoriamente, garantindo unicidade sem dependência de internet.
- **PDV (Ponto de Venda):** Módulo e interface de caixa onde ocorrem as transações de venda.
- **Audit Log:** Trilha imutável de registros que armazena quem fez, o que fez e quando fez no sistema.
- **RBAC (Role-Based Access Control):** Modelo de controle de acesso baseado nas funções/perfis do usuário (Vendedora, Gerente, Admin).
- **Local-First / Intranet:** Arquitetura onde os dados pertencem e são gravados no dispositivo local, funcionando sem internet e comunicando-se por Wi-Fi interno.
- **Voucher:** Cupom/crédito financeiro emitido no pós-venda para uso em compras futuras.


