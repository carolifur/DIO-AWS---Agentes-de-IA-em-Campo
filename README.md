# DIO-AWS---Agentes-de-IA-em-Campo
Assistente de delivery serverless criado com AWS Step Functions e Amazon Bedrock para a trilha AWS Agentes de IA em Campo da DIO. Utiliza orquestração de estados e expressões JSONata para encadear prompts inteligentes de atendimento, do cardápio à confirmação do pedido.

---

## 🎯 Sobre o Projeto

No contexto de agentes inteligentes, a orquestração do fluxo de conversa é fundamental para garantir respostas coerentes e no tempo certo. 

Este projeto utiliza uma máquina de estados serverless que recebe uma sequência encadeada de prompts simulando a jornada de um cliente no delivery (da escolha do cardápio à confirmação do pedido) e processa cada etapa usando IA Generativa via Amazon Bedrock.

---

## 🛠️ Arquitetura e Componentes

- **AWS Step Functions:** Gerencia o fluxo de execução, decisões condicionais e iterações.
- **Amazon Bedrock:** Responsável pelo raciocínio da IA Generativa (LLM) que responde às interações do usuário.
- **JSONata:** Linguagem de consulta e transformação de dados embutida no Step Functions, utilizada para manipular listas de prompts e histórico da conversa.
- **AWS IAM (Identity and Access Management):** Regras de segurança (Role) para permitir que o Step Functions invoque o modelo do Bedrock com total segurança.

---

## 🔄 Fluxo de Trabalho (State Machine)

A máquina de estados foi modelada usando os seguintes nós:

              ┌──────────┐
              │  Start   │
              └────┬─────┘
                   │
                   ▼
         ┌──────────────────┐
         │    Initialize    │ ◄── (Pass State + Variáveis JSONata)
         └─────────┬────────┘
                   │
                   ▼
         ┌──────────────────┐
         │   Has Prompt?    │ ◄── (Choice State)
         └───────┬───┬──────┘
                 │   │
    [Sim / Prompts > 0]  [Não / Vazio]
                 │   │
                 │   └────────────────┐
                 ▼                    ▼

1. **`Initialize` (`Pass State`):** Inicializa a lista de mensagens utilizando expressões JSONata como `$reverse($states.input.prompts)`.
2. **`Has Prompt?` (`Choice State`):** Checa se ainda há prompts na fila para serem respondidos.
3. **`Invoke Model with Prompt` (`Task State`):** Envia a mensagem atual da fila para a LLM no Amazon Bedrock e atualiza o histórico.

---

## 🍕 Cenário Prático: Atendimento de Delivery

Para transformar o fluxo genérico em um **Assistente de Delivery**, é utilizado um payload de entrada interativo simulando 3 etapas de atendimento:

### Payload de Entrada (`JSON`)

```json
{
  "prompts": [
    "Atue como um assistente de delivery do restaurante 'Sabor & Cia'. Dê as boas-vindas e sugira 3 opções de hambúrgueres artesanais populares para o almoço.",
    "Com base nas opções sugeridas, o cliente escolheu o 'Burger Bacon Supreme'. Sugira 2 opções de acompanhamentos (bebidas ou sobremesas) para combinar.",
    "O cliente confirmou o pedido do Burger Bacon Supreme + Sucos Naturais para entrega na Rua das Flores, nº 123. Calcule uma taxa fictícia de entrega de R$ 7,00 e monte o resumo final do pedido de forma bem organizada."
  ]
}
