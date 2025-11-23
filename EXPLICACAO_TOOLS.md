# Explicação: Criação de Tools com LangChain4j

Este documento explica o processo de criação de ferramentas (Tools), a lógica de serviço e a implementação prática presentes neste projeto.

## 1. Como ocorre a criação de uma Tool via LangChain4j

No ecossistema LangChain4j (especialmente com a integração Spring Boot), a criação de uma "Tool" (ferramenta) que permite ao Modelo de Linguagem (LLM) executar código Java segue um fluxo simples e declarativo:

### O Conceito
Uma **Tool** é, essencialmente, um método Java que o LLM pode "chamar". O LLM não executa o Java diretamente; ele reconhece a assinatura do método (nome e parâmetros) e sua descrição, decide chamá-lo se necessário, e o framework LangChain4j intercepta essa decisão, executa o código Java real e devolve o resultado para o LLM formular a resposta final.

### O Passo a Passo no Código
1. **Anotação `@Tool`**: A peça fundamental é a anotação `@Tool` colocada sobre um método público.
   - O valor da anotação (ex: `@Tool("Descrição...")`) é crucial. É essa descrição que é enviada ao LLM para que ele entenda *o que* a ferramenta faz e *quando* deve usá-la.
2. **Gerenciamento pelo Spring (`@Component`)**: A classe que contém a ferramenta deve ser um Bean do Spring (anotada com `@Component` ou similar).
   - A biblioteca `langchain4j-spring-boot-starter` escaneia automaticamente os beans do contexto da aplicação em busca de métodos anotados com `@Tool`.
3. **Associação ao AiService**: Quando um `@AiService` é criado, o LangChain4j injeta automaticamente as ferramentas disponíveis no contexto para que aquele serviço de IA possa utilizá-las.

---

## 2. Lógica do `AssistantAiService`

O arquivo `AssistantAiService.java` define a interface de comunicação entre a aplicação e o modelo de IA.

### Componentes Principais:
*   **`@AiService`**: Esta anotação transforma a interface em um componente funcional injetável. O LangChain4j gera um proxy dinâmico que conecta as chamadas de método desta interface ao modelo de linguagem configurado (ex: OpenAI, Gemini, Ollama).
*   **`@SystemMessage`**: Define a "Persona" e as regras de negócio do assistente.
    *   **Definição de Papel**: "Você é um assistente de uma LOCADORA CORPORATIVA".
    *   **Detecção de Intenção (Roteamento Lógico)**: O prompt instrui explicitamente o modelo a decidir entre dois caminhos:
        1.  **Uso de Ferramenta**: Se o usuário perguntar sobre VALOR/PREÇO com dados suficientes (categoria e dias), o modelo deve acionar a ferramenta de cálculo.
        2.  **Resposta Conversacional**: Se for apenas informativo, ele responde sem invocar métodos Java.
    *   **Guardrails (Segurança)**: Instruções para não inventar categorias e recusar assuntos fora do escopo.

---

## 3. Lógica do `AssistantTools`

O arquivo `AssistantTools.java` contém a implementação concreta da lógica de negócios ("o braço mecânico" do assistente).

### Estrutura e Funcionamento:
1.  **Base de Dados Simulada**:
    *   Utiliza `Map<String, Double>` estáticos (`DAILY_BASE_PRICE` e `INSURANCE_RATE`) para simular um banco de dados de preços e taxas de seguro. Isso torna a execução rápida e determinística.
    
2.  **O Método `@Tool` (`calculateQuotation`)**:
    *   **Entrada**: Recebe `category` (String) e `days` (int). O LLM é responsável por extrair esses valores do texto natural do usuário (ex: "quero um SUV por 3 dias" -> `category="suv", days=3`).
    *   **Processamento**:
        1.  Busca o preço base e a taxa de seguro nos mapas.
        2.  **Validação**: Verifica se a categoria existe (`if (base == null...)`). Se não existir, retorna uma mensagem de erro que o próprio LLM receberá e poderá explicar ao usuário.
        3.  **Cálculo**: Aplica a fórmula: `(Preço Base * Dias) * (1 + Taxa de Seguro)`.
    *   **Saída**: Retorna uma String formatada com o valor final. O LLM recebe essa String não como a resposta final para o usuário, mas como "informação de contexto" para gerar a resposta final em linguagem natural (ex: "O valor ficou R$ 500,00...").

### Resumo do Fluxo de Execução:
1. **Usuário**: "Quanto custa um SUV por 5 dias?"
2. **AiService**: Recebe a mensagem.
3. **LLM (Cérebro)**: Analisa o SystemMessage + Tool Definitions. Decide: "Preciso chamar `calculateQuotation('suv', 5)`".
4. **LangChain4j**: Intercepta, executa `AssistantTools.calculateQuotation`, pega o resultado "R$ 1512.00".
5. **LLM**: Recebe o resultado e formula a resposta: "A cotação para um SUV por 5 dias fica R$ 1.512,00 já com seguro."