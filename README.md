# Assistente de Planejamento com IA — Estudo de Caso: Certificação AZ-104

Este repositório documenta um assistente de planejamento construído para estruturar, adaptar e acompanhar qualquer objetivo de estudo, carreira ou negócio. O projeto combina um **Planner relacional no Notion** com **Habilidades reutilizáveis de IA (ChatGPT / Notion AI)**.

Como estudo de caso prático, o método foi validado com o objetivo de **obter a certificação Microsoft Certified: Azure Administrator Associate (AZ-104) em 8 semanas**.

---

## 1. Problema Resolvido e Diferencial

### O Problema
Objetivos complexos — como certificações técnicas ou transições de carreira — costumam falhar por três motivos recorrentes:
1. **Escopo genérico:** Metas vagas ("estudar nuvem") sem critério mensurável de conclusão.
2. **Desconexão com a rotina:** Cronogramas idealizados que ignoram a carga real de trabalho, energia e horários disponíveis na semana.
3. **Abandono diante de imprevistos:** Quando ocorre um atraso ou bloqueio técnico, o plano quebra por ausência de planos de contingência e revisões periódicas.

### O Diferencial
A arquitetura separa **armazenamento e acompanhamento (Planner no Notion)** da **lógica de raciocínio e tomada de decisão (Habilidades na IA)**. Em vez de escrever prompts improvisados a cada conversa, o assistente opera por meio de **5 instruções padronizadas** que guiam todo o ciclo de planejamento e servem para qualquer objetivo futuro.

---

## 2. Ferramentas e Recursos Utilizados

| Ferramenta | Recursos Utilizados | Por que foi escolhido |
| :--- | :--- | :--- |
| **Notion (Plano Gratuito)** | Bases de dados relacionais, propriedades (`Status`, `Select`, `Date`, `Number`, `Checkbox`) e filtros semanais | Centraliza o estado atual do objetivo, conecta tarefas à rotina e registra obstáculos e revisões em um único ambiente estruturado. |
| **ChatGPT / Notion AI** | Instruções reutilizáveis (Habilidades) | Padroniza o comportamento da IA em cada etapa do planejamento, transformando entradas simples em tabelas e planos prontos para uso no Planner, otimizando o uso de mensagens no plano gratuito. |

---

## 3. Estrutura do Planner (Notion)

O Planner foi modelado em **4 bases de dados interligadas**, cobrindo desde a definição da meta até o acompanhamento semanal:

### 3.1. `Objetivos` (Visão Macro)
Armazena a definição clara do alvo e o critério de sucesso.
* **Propriedades:** `Nome do Objetivo` (Title), `Categoria` (Select: `Estudo`, `Carreira`, `Negócio`), `Prazo Final` (Date), `Critério de Sucesso` (Text), `Status` (Status: `Não iniciado`, `Em andamento`, `Concluído`).

### 3.2. `Plano de Ação` (Execução Tática)
Decompõe o objetivo em fases e tarefas concretas com estimativa de esforço.
* **Propriedades:** `Tarefa` (Title), `Objetivo` (Relation → `Objetivos`), `Fase / Domínio` (Select), `Horas Estimadas` (Number), `Semana Alvo` (Select), `Concluído` (Checkbox).

### 3.3. `Rotina Semanal` (Alocação de Tempo)
Conecta as tarefas do plano às janelas reais disponíveis na agenda, respeitando o nível de energia de cada horário.
* **Propriedades:** `Bloco de Foco` (Title), `Dia da Semana` (Select), `Horário` (Text), `Energia Exigida` (Select: `Alta`, `Média`, `Baixa`), `Tarefa Vinculada` (Relation → `Plano de Ação`).

### 3.4. `Obstáculos e Acompanhamento` (Gestão de Riscos e Check-ins)
Registra gargalos previstos, ações alternativas (Plano B) e revisões semanais de progresso.
* **Propriedades:** `Registro` (Title), `Tipo` (Select: `Obstáculo Previsto`, `Revisão Semanal`), `Objetivo` (Relation → `Objetivos`), `Gatilho de Alerta` (Text), `Plano B / Ajuste` (Text), `Data` (Date).

---

## 4. Habilidades Criadas (Instruções Reutilizáveis)

As 5 habilidades abaixo foram estruturadas para funcionar com qualquer objetivo, mantendo entradas simples e saídas padronizadas para alimentar o Planner.

### Habilidade 1: Esclarecer e Registrar Objetivo
* **Descrição:** Transforma uma intenção inicial vaga em um objetivo claro, mensurável e com prazo definido.
* **O que faz:** Faz perguntas objetivas de diagnóstico (prazo, nível atual, horas disponíveis e critério de conclusão) e gera a ficha pronta para a base `Objetivos`.
* **Instrução aplicada:**
  Atue como especialista em planejamento estratégico para transformar uma ideia inicial vaga em um objetivo claro, mensurável e realista. Se faltarem prazo, nível atual, horas semanais disponíveis ou critério de conclusão, faça no máximo 4 perguntas curtas e diretas antes de estruturar. Com os dados reunidos, entregue apenas a ficha inicial com Título do Objetivo, Categoria (`Estudo`, `Carreira` ou `Negócio`), Prazo Final, Critério de Sucesso e Premissas/Restrições, sem gerar ainda o cronograma detalhado.

---

### Habilidade 2: Transformar Objetivo em Plano de Ação
* **Descrição:** Quebra um objetivo validado em fases lógicas e tarefas práticas com estimativa de esforço.
* **O que faz:** Organiza o escopo em etapas progressivas e entrega uma tabela pronta para preencher a base `Plano de Ação`.
* **Instrução aplicada:**
  Atue como arquiteto de execução para dividir um objetivo já definido em um plano de ação prático e sequencial. Organize o trabalho em 3 a 4 fases lógicas e liste tarefas concretas e verificáveis, evitando verbos vagos como "estudar" ou "ver" e priorizando ações como "configurar", "implementar", "testar" e "revisar". Apresente o resultado em tabela Markdown contendo Fase, Tarefa Concreta, Horas Estimadas e Semana Alvo.

---

### Habilidade 3: Adaptar o Plano à Rotina
* **Descrição:** Distribui as tarefas da semana nos horários reais disponíveis do usuário, considerando o nível de energia.
* **O que faz:** Aloca atividades densas ou práticas em horários de alta energia e revisões leves em períodos de menor energia, alimentando a base `Rotina Semanal`.
* **Instrução aplicada:**
  Atue como estrategista de gestão de tempo para encaixar as tarefas da semana na rotina real sem gerar sobrecarga. Caso dias, horários disponíveis ou níveis de energia (`Alta`, `Média`, `Baixa`) não tenham sido informados, solicite esses dados antes de fechar a grade. Respeite o total de horas disponíveis com margem de segurança de 15%, alocando tarefas práticas ou complexas em blocos de Alta Energia e leituras ou revisões curtas em blocos de Média ou Baixa Energia. Entregue uma tabela pronta para a base `Rotina Semanal`.

---

### Habilidade 4: Antecipar Obstáculos e Definir Alternativas
* **Descrição:** Realiza uma análise preventiva de riscos e define planos de contingência acionáveis.
* **O que faz:** Identifica os principais gargalos prováveis para o objetivo, define um sinal de alerta precoce e cria um Plano B imediato para a base `Obstáculos e Acompanhamento`.
* **Instrução aplicada:**
  Atue como gestor de riscos focado na continuidade da execução. Analise o objetivo e a rotina para listar os 3 obstáculos mais prováveis (técnicos, de agenda ou de ritmo). Para cada item, defina obrigatoriamente o Obstáculo, o Gatilho de Alerta (sinal precoce de desvio) e o Plano B (ação alternativa rápida para manter o avanço sem travar a semana). Formate a resposta em tabela para registro direto na base `Obstáculos e Acompanhamento`.

---

### Habilidade 5: Revisar o Progresso
* **Descrição:** Avalia o que foi executado na semana, identifica desvios e recalibra a semana seguinte.
* **O que faz:** Calcula o avanço real sem comprometer o prazo final e gera o registro de check-in para a base `Obstáculos e Acompanhamento`.
* **Instrução aplicada:**
  Atue como mentor de acompanhamento semanal para conduzir uma revisão objetiva do progresso e ajustar a próxima semana. Levante o que foi concluído, o que ficou pendente e o principal fator de atraso, se houver. Calcule a taxa de conclusão da semana, avalie o impacto no prazo final e proponha ajustes práticos para a semana seguinte (repriorizar, dividir tarefas grandes ou acionar um Plano B), sem acumular pendências sem critério. Finalize com um resumo curto de check-in para o Notion.

---

## 5. Demonstração Prática — Estudo de Caso: Certificação AZ-104

### Contexto Fictício Utilizado no Teste
* **Objetivo:** Aprovação no exame **Microsoft Azure Administrator Associate (AZ-104)**.
* **Prazo:** 8 semanas.
* **Disponibilidade:** 8 horas por semana (1h de segunda a quinta à noite; 4h no sábado pela manhã).
* **Ponto de partida:** Conhecimento básico em redes e administração de servidores locais, iniciando a preparação estruturada nos domínios do Azure.

### 5.1. Resultado da Habilidade 1 (Registro do Objetivo)
* **Título do Objetivo:** Conquistar a certificação Microsoft AZ-104 em 8 semanas.
* **Categoria:** Estudo.
* **Prazo Final:** 8 semanas a partir do início do ciclo.
* **Critério de Sucesso:** Concluir os laboratórios práticos dos 5 domínios do exame e atingir pontuação igual ou superior a 80% em 2 simulados completos cronometrados.
* **Premissas e Restrições:** Limite de 8h/semana, priorizando prática em laboratório e revisão direcionada dos pontos fracos.

### 5.2. Resultado da Habilidade 2 (Plano de Ação)

| Fase / Domínio | Tarefa Concreta | Horas Estimadas | Semana Alvo |
| :--- | :--- | :---: | :---: |
| **Identidade e Governança** | Configurar usuários, grupos, RBAC customizado, Azure Policy e Management Groups em laboratório | 8h | Semana 1 |
| **Armazenamento** | Implementar Storage Accounts, regras de lifecycle, Azure Files, replicação e tokens SAS | 8h | Semana 2 |
| **Computação** | Provisionar VMs Linux/Windows, Availability Sets, VM Scale Sets e Azure App Service | 8h | Semana 3 |
| **Redes Virtuais** | Configurar VNets, subnets, NSGs, VNet Peering, Azure Bastion e Load Balancer Standard | 8h | Semana 4 |
| **Monitoramento e Backup** | Configurar Azure Monitor, Log Analytics, regras de alerta e Recovery Services Vault | 8h | Semana 5 |
| **Consolidação Prática** | Resolver cenários integrados de troubleshooting de rede, storage e permissões | 8h | Semana 6 |
| **Validação e Simulados** | Realizar 2 simulados cronometrados e revisar domínios com acerto abaixo de 75% | 16h | Semanas 7–8 |

### 5.3. Resultado da Habilidade 3 (Rotina Semanal — Exemplo da Semana 1)

| Bloco de Foco | Dia da Semana | Horário | Energia Exigida | Tarefa Vinculada |
| :--- | :--- | :--- | :---: | :--- |
| Leitura dirigida: Microsoft Entra ID e RBAC | Segunda e Terça | 19h30 – 20h30 | Média | Resumir hierarquia de escopos e permissões |
| Leitura dirigida: Azure Policy e Locks | Quarta e Quinta | 19h30 – 20h30 | Média | Mapear casos de uso de políticas e bloqueios |
| Laboratório prático: Governança e Identidade | Sábado | 08h00 – 12h00 | Alta | Criar usuários, grupos, roles customizadas e políticas |

### 5.4. Resultado da Habilidade 4 (Obstáculos e Contingências)

| Obstáculo Previsto | Gatilho de Alerta | Plano B (Ação Alternativa) |
| :--- | :--- | :--- |
| **Cansaço mental após o expediente nos dias úteis** | Falhar em cumprir o bloco noturno por 2 dias seguidos | Reduzir os blocos de segunda a quinta para revisões curtas de 25 minutos (flashcards/questões) e concentrar os laboratórios no sábado de manhã. |
| **Esgotamento rápido dos créditos gratuitos do Azure** | Consumo superior a 60% do saldo antes da Semana 4 | Utilizar os ambientes Sandbox gratuitos do Microsoft Learn e remover os Resource Groups via CLI ao final de cada sessão prática. |
| **Dificuldade técnica em Redes Virtuais (VNet/NSG)** | Acerto inferior a 65% nos exercícios práticos da Semana 4 | Dedicar o bloco de consolidação da Semana 6 para desenhar o fluxo de tráfego e refazer os laboratórios de NSG e Peering passo a passo. |

### 5.5. Resultado da Habilidade 5 (Revisão de Progresso — Check-in da Semana 1)
* **Taxa de conclusão:** 87,5% (7h concluídas de 8h planejadas).
* **Status:** Os laboratórios de usuários, grupos e RBAC foram concluídos; ficou pendente apenas o teste prático de herança de Azure Policy.
* **Ajuste para a Semana 2:** Alocar 1h na segunda-feira para finalizar o laboratório pendente de Azure Policy e iniciar Armazenamento na terça-feira, mantendo o prazo final de 8 semanas sem alterações.
