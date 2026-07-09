Sensacional! Migrar do Scraping para a **Orquestração de Processos com IA (n8n)** é o movimento perfeito para consolidar seu perfil como *Growth Engineer*. Aqui, deixamos de apenas capturar dados e passamos a criar **sistemas autônomos de tomada de decisão**.

Para valorizar seu portfólio e usar sua experiência real em operações B2B de alto ticket e EdTech, vamos construir um ecossistema focado em triagem inteligente de leads. Se um lead for qualificado como **HOT**, o n8n vai disparar uma notificação instantânea para o mesmo bot do Telegram que configuramos antes, permitindo uma abordagem em tempo recorde.

---

### 🗺️ O Diagrama do Arquitetura (Para o seu GitHub)

Para exibir este projeto no seu portfólio, use a estrutura visual abaixo para explicar o fluxo de dados:

```text
[ Webhook Entrada ] ➔ Recebe dados brutos (Nome, Email, Empresa, Mensagem)
         │
         ▼
[ AI Node (Gemini/Claude) ] ➔ Executa Engenharia de Prompt (Analisa intenção e cargo)
         │
         ▼
[ Switch Node ] ➔ Ramifica o fluxo baseado na temperatura do Lead Score
         │
   ┌─────┼─────┐
   │     │     │
   ▼     ▼     ▼
 [HOT] [MILD] [COLD]
   │     │     │
   │     │     └─➔ [ Google Sheets ] ➔ Apenas registra para histórico log.
   │     └───────➔ [ Email/E-commerce ] ➔ Fluxo de nutrição automática (Régua).
   ▼
[ Telegram Sniper Alert ] ➔ Disparo imediato para fechamento comercial 24/7.
```

---

### 🧠 Passo 1: A Engenharia de Prompt (O Cérebro do Fluxo)

O nó de Inteligência Artificial do n8n precisa de instruções cirúrgicas para não alucinar. Como estamos tratando de leads B2B de alto ticket, o prompt abaixo avalia duas variáveis: **Cargo** (Poder de decisão) e **Mensagem** (Intenção de compra).

**Copie este prompt para usar dentro do nó da IA:**

```text
Você é um Analista de Qualificação Comercial (SDR Avançado) especializado em operações B2B e EdTech de alto ticket.
Sua missão é classificar o Lead recebido em uma das três categorias abaixo:

1. HOT: O lead tem urgência, demonstrou dor clara, é tomador de decisão (CEO, Diretor, Gerente, Growth) ou quer agendar reunião imediatamente.
2. MILD: O lead demonstrou interesse legítimo, mas quer tirar dúvidas, entender preços ou pediu materiais/propostas estruturadas.
3. COLD: Estudantes, mensagens de spam, vagas de emprego, parceiros oferecendo serviços ou mensagens sem sentido.

Dados do Lead:
- Nome: {{ $json.body.nome }}
- Cargo/Empresa: {{ $json.body.cargo }}
- Mensagem: {{ $json.body.mensagem }}

Sua resposta deve ser EXCLUSIVAMENTE um objeto JSON puro, sem formatação markdown (não use ```json), contendo duas chaves:
{
  "score": "HOT" ou "MILD" ou "COLD",
  "justificativa": "Uma frase curta explicando o motivo da decisão técnica."
}
```

---

### 💻 Passo 2: O Código do Fluxo (n8n Blueprint JSON)

O n8n permite que você copie um código JSON e cole direto na tela dele para desenhar o fluxo automaticamente. O arquivo `workflow.json` na raiz deste repositório contém o código do fluxo.

1. Abra o seu painel do n8n.
2. Crie um novo fluxo de trabalho (Workflow).
3. Abra o arquivo `workflow.json`, copie todo o conteúdo, clique no meio da tela do n8n e aperte `Ctrl + V`.

---

### 🐈 O "Pulo do Gato" para limpar seu Workflow

Como você pode ter tido dificuldades manuais para arrastar as linhas, o `workflow.json` atual contém um "limpa" na sua estrutura. Este novo código garante que todos os nós já venham previamente conectados na estrutura lógica correta.

Siga estas instruções:
1. Delete tudo o que está na tela do seu n8n.
2. Copie o código do `workflow.json` atualizado.
3. Pressione `Ctrl + V` na tela em branco.
O fluxo aparecerá magicamente com as linhas já ligadas.

---

### 🕵️ O Diagnóstico: O que estava quebrado e foi otimizado?

1. **Desconexão do Gatilho Principal:** O nó `Webhook Entrada` estava solto, sem enviar os dados recebidos.
2. **Conflito de Gatilho:** Havia um gatilho de Chat Manual que ignorava requisições automatizadas do Webhook.
3. **Cérebro Vazio:** A `Basic LLM Chain` estava ativa, mas sem nenhuma instrução técnica.
4. **Switch Sem Regras:** O nó `Switch Temperatura` estava com suas regras vazias.

**Soluções Aplicadas (Arquitetura Otimizada):**
* **Conexão Direta:** O `Webhook Entrada` agora está ligado diretamente na `Basic LLM Chain`.
* **Injeção de Prompt Avançado:** O prompt extrai os dados dinamicamente do corpo do seu Webhook (`nome`, `cargo` e `mensagem`).
* **Nó de Tratamento (Code Node):** Adicionado um nó JavaScript entre a IA e o Switch para limpar ruídos de markdown (como blocos de crase ```json) que modelos da Groq/Llama costumam inserir, garantindo que o Switch receba um JSON válido.
* **Calibração do Switch:** Primeira saída configurada estritamente para `HOT`.

---

### ⚙️ Como Ativar e Testar o seu Pipeline 100% Funcional

1. **Configuração das Credenciais:** 
* No nó do **Telegram**, o Token do `@VagasPrimeBot` já está inserido no código do fluxo. Altere apenas o campo `chatId` colocando o seu número de ID.
* **Configure a sua API da Groq (O Segredo Final):**
  * Dê um duplo-clique no nó **Groq Chat Model** (o nó com o símbolo vermelho/laranja).
  * No campo `Credential for Groq API`, clique para **Criar uma nova credencial**.
  * Cole a sua chave de API Groq (ex: `gsk_ur2pVFX...`) e salve. O modelo já está configurado para `llama3-8b-8192`.

2. **O Teste de Fogo (Simulação Prática):**
Dê um duplo clique no nó **Webhook Entrada** e clique no botão **"Listen for test event"** (ele vai ficar rodando e esperando).
Abra o seu terminal do Windows e rode o comando de teste. 

⚠️ **Atenção:** Se você estiver no **CMD** (Prompt de Comando tradicional), cole exatamente este comando abaixo (ele chamará o PowerShell internamente para evitar erros de sintaxe):

```cmd
powershell -Command "Invoke-RestMethod -Uri http://localhost:5678/webhook-test/vagas-prime-leads -Method Post -ContentType 'application/json' -Body '{\"nome\": \"Diego\", \"cargo\": \"CEO\", \"mensagem\": \"Preciso escalar minha automação hoje, qual o valor da consultoria?\"}'"
```

*(Nota: Se você já estiver usando a tela azul/preta do **PowerShell**, pode apenas digitar `Invoke-RestMethod...` direto!)*

Se você fizer exatamente isso, o Llama-3 processará a mensagem em milissegundos, o nó JavaScript limpará os metadados textuais (removendo as crases do markdown), o Switch vai notar que o Diego é um CEO querendo comprar e seu celular vai apitar com a notificação do Telegram! A luz verde de sucesso vai aparecer no n8n. O sistema está pronto para produção!
