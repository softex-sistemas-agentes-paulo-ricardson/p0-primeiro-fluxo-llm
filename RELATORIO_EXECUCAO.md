# Relatório de Execução — P0 Primeiro Fluxo com LLM

## 1. Evolução por nível

### Básico (`p0-basico`)
- Fluxo: mensagem informal digitada no terminal → LLM → versão em tom formal exibida (`python -m src.app`).
- `src/client.py`: carregamento da configuração do `.env`, instrução de sistema de reescrita em tom formal, `POST` na API compatível com OpenAI e leitura de `choices[0].message.content`.
- URL base e caminho separados (`LLM_API_PATH`), chave opcional e timeout configurável (`LLM_TIMEOUT`).
- Testes offline com `requests-mock`, `.env.example` e README.

### Intermediário (`p0-intermediario`)
- Configuração robusta (issue #7): `ler_variavel`, `ler_numero`, `validar_configuracoes` e a exceção `ErroConfiguracao`.
- Erros da chamada (issue #8): exceção `ErroLLM`, mensagens por status HTTP, tratamento de timeout, SSL e conexão, e de resposta vazia, cortada ou inesperada. A CLI mostra a mensagem e volta ao prompt.
- Organização (issue #9): montagem, envio e leitura da resposta em funções separadas; CLI dividida em funções; teste de entrada vazia; PEP 8.
- Instruções da `.venv` no Ubuntu/Debian (issue #11).

### Avançado (`p0-avancado`)
- Comportamento configurável (issue #16): `LLM_INSTRUCAO` opcional, com a instrução original como padrão.
- Registro de execução (issue #18): `logs/app.log`, sem chave, mensagem ou resposta.
- Reprodutibilidade (issue #20): versões das dependências fixadas, Python 3.14.8 documentado e instruções do Gemini no README.
- Testes offline: `python -m pytest`, 42 testes.
- Validação em ambiente limpo da versão final (2026-11-28, Linux, Python 3.14.8): clone da branch em uma pasta nova, `.venv` nova e apenas o README. `pip install -r requirements.txt` instalou as versões fixadas; `python -m pytest`: 42 passaram; a listagem de modelos do Gemini funcionou e inclui `gemini-3.5-flash`; a CLI respondeu a uma mensagem real e encerrou com `sair`.
  - **O que a validação revelou:** os comandos de ativação da `.venv` ficavam juntos em um mesmo bloco, e copiar o bloco inteiro pode causar erro. **Correção:** o README passou a ter um comando por bloco.

### Como o trabalho foi organizado
Issue → branch → commits pequenos com prefixos semânticos → pull request para a `dev` (merge commit) → ao fim de cada nível, pull request da `dev` para a `main` e tag. Assim a `main` só recebe níveis concluídos e os commits pequenos ficam como evidência da construção.

## 2. Decisões principais

### Decisão 1 — Problema escolhido e uso de um LLM
- **Decisão:** reescrever um texto informal em tom formal.
- **Formulação do problema:** uma pessoa que escreve mensagens do dia a dia (e-mails, avisos, pedidos) precisa transformar um texto informal em uma versão em tom formal e profissional, porque atualmente tem dificuldade de ajustar o tom sem mudar o sentido.
- **Quem tem a necessidade:** estudantes e profissionais que escrevem e-mails, avisos e pedidos a pessoas de outros níveis hierárquicos, em especial em ambiente de escritório.
- **Entrada:** mensagem em texto informal, digitada no terminal.
- **Saída:** a mesma mensagem reescrita em tom formal, mantendo o sentido original.
- **Por que um LLM é adequado:** trocar palavras por uma tabela de substituição não resolve, porque a formalidade depende do contexto, da gíria, da construção da frase e do sentido; o LLM reescreve a frase inteira preservando o significado.
- **Relação com a pergunta motriz:** o problema foi escolhido e delimitado por mim a partir de uma necessidade real (ajustar o tom de mensagens do dia a dia); a implementação teve apoio de IA, descrito na seção 5.
- **Teste contra regra fixa:** frases informais como "vc pode me mandar o relatório pra hj?" exigem mudar o vocabulário, a estrutura e o tom ao mesmo tempo. Uma tabela de substituições (ex.: "vc" → "você") troca palavras isoladas, mas não reescreve a frase com o sentido preservado; por isso o LLM é adequado.
- **Alternativa considerada:** regras fixas (dicionário de substituições, como "vc" → "você"). Resolve só casos isolados e não ajusta estrutura nem tom.
- **Limite do projeto:** não corrige fatos nem traduz; só ajusta o tom do texto recebido.

### Decisão 2 — Configuração fora do código, no `.env`, e validada antes da chamada
- **Decisão:** URL base, caminho, chave, modelo, temperatura, `max_tokens` e timeout vêm do `.env` (`override=True`). URL base e caminho ficam separados (ideia minha, inspirada em IDEs de agentes de IA, porque o final da URL varia entre provedores); a chave é opcional, para servidores sem autenticação. Variável vazia conta como ausente, e valores inválidos geram `ErroConfiguracao` com o nome da variável.
- **Alternativas consideradas:** valores fixos no código; URL completa em uma variável; deixar o `requests` falhar sem validar.
- **Justificativa:** o modelo mudou durante o desenvolvimento e a troca não exigiu alterar o código. A validação acontece perto da causa e a mensagem diz o que corrigir (Falhas 9 e 10).
- **Provedor usado:** Gemini, `gemini-3.5-flash`, pela API compatível com OpenAI. Antes, `gemini-2.5-flash` retornou 404 e `gemini-3.8-flash` retornava 503 com frequência. Escolhi o Gemini porque ele oferece modelos de uso gratuito e a chave da API é fácil de obter: basta ter uma conta Google.
- **Limitação:** o formato do pedido e da resposta precisa ser o compatível com OpenAI.

### Decisão 3 — Instrução de sistema fixa, com substituição opcional
- **Decisão:** a regra da tarefa vai em uma mensagem `system`, separada do texto do usuário. `LLM_INSTRUCAO` no `.env` pode substituí-la; vazia, vale a instrução original.
- **Alternativas consideradas:** colar a instrução no texto do usuário; editar a constante no código para mudar o comportamento.
- **Justificativa:** separa a regra do conteúdo e permite testar que ela é enviada. A aplicação cumpre o objetivo central definido pelos enunciados da atividade, mas considerei permitir alterar a instrução original do sistema caso outra pessoa queira testar outras possibilidades. Essa constante `LLM_INSTRUCAO` é opcional e tem objetivo de trazer outras possibilidades, deixá-la vazia não resultará em erros na aplicação, pois ela passará a usar a CONSTANTE padrão já presente no código.

### Decisão 4 — Erros com exceções próprias, mensagem pronta e volta ao prompt
- **Decisão:** o cliente traduz as falhas em `ErroConfiguracao` ou `ErroLLM`, com mensagem pronta; a CLI exibe e volta ao prompt. Resposta cortada (`finish_reason: length`) é tratada como erro.
- **Alternativas consideradas:** uma exceção por categoria; mostrar o texto parcial; encerrar o programa após o erro.
- **Justificativa:** a CLI trata todos os casos do mesmo jeito e não precisa conhecer códigos HTTP. Meia reescrita parece resposta e engana. Erros inesperados continuam com traceback, para não esconder defeitos.

### Decisão 5 — Registrar apenas o necessário
- **Decisão:** o log guarda horário, modelo, duração e a falha; não guarda chave, mensagem do usuário nem resposta do modelo. O arquivo `logs/app.log` não é versionado.
- **Alternativa considerada:** gravar o pedido e a resposta completos.
- **Justificativa:** as mensagens podem ter dados pessoais. O custo é não conseguir reproduzir um problema que dependa do texto enviado.

### Quadro das decisões que cabem ao aluno (enunciado, seção 3.3)

| Decisão | O que foi escolhido | Justificativa |
|---|---|---|
| Qual problema será resolvido | Reescrever uma mensagem informal em tom formal | Problema pequeno, real e explicável em uma frase (Decisão 4) |
| Quem possui a necessidade | Pessoas que trabalham em escritório | É importante o uso de formalidade em ambiente corporativo, sendo indispensável a escrita formal |
| Qual será a entrada | Mensagem informal em texto, digitada no terminal | Entrada textual simples, dentro do escopo do P0 |
| Qual será a saída | A mesma mensagem em tom formal, com o sentido preservado | Resultado útil e fácil de verificar |
| Por que um LLM é adequado | Formalidade depende de contexto, gíria e estrutura da frase | Ver "Teste contra regra fixa" na Decisão 1 |
| Interface de acesso ao LLM | API REST compatível com OpenAI: `POST` em `LLM_API_BASE_URL` + `LLM_API_PATH` (padrão `/chat/completions`) com `requests`; autenticação `Bearer` só quando há chave | Segue o padrão do material de apoio; troca de provedor exige só mudar o `.env` (Decisão 2) |
| Parâmetros configurados | `LLM_MODEL_NAME`, `LLM_TEMPERATURE` (padrão 0.7), `LLM_MAX_TOKENS` (padrão 1000; 2000 no `.env.example`), `LLM_TIMEOUT` (30 s) e `LLM_INSTRUCAO` (opcional) | Limite alto porque o modelo gasta tokens no raciocínio (Falha 5). Usei a temperatura 0.7, o valor padrão da aplicação, porque ela não depende de que o resultado seja sempre idêntico. |
| Como o código será organizado | `src/app.py` (CLI), `src/client.py` (cliente), `src/registro.py` (log), `tests/` e `.env` | Cada parte tem uma responsabilidade |
| Erros com tratamento específico | Entrada vazia, configuração inválida, 401, 403, 404, 429, 5xx, timeout, SSL, conexão, resposta vazia, cortada ou inesperada | Situações previsíveis do enunciado e falhas observadas nos testes |
| Casos usados nos testes | Reais: texto informal, gíria, texto longo e texto já formal. Simulados: entrada vazia, configuração inválida, erros HTTP e de rede, respostas inválidas e o conteúdo do log | Cobrem sucesso e falha |
| Mudar o comportamento central | Escolha da instrução do sistema por terceiros (`LLM_INSTRUCAO` no `.env`) | Considero importante testar novas possibilidades sem sobrepor a função original do sistema. Quem tiver acesso à aplicação poderá testar outras instruções |

### Diagrama de caso de uso (fluxo básico)

![Diagrama de caso de uso do fluxo básico do P0](p0-caso-de-uso-basico.png)

O diagrama representa a formulação do problema: uma **pessoa que escreve mensagens do dia a dia** (ator principal) precisa transformar uma **mensagem informal** (entrada) em uma **versão em tom formal** (saída), porque tem dificuldade de ajustar o tom sem mudar o sentido. O caso de uso central, "Reescrever mensagem em tom formal", inclui digitar a mensagem no terminal e exibir a versão formal; o **LLM (Gemini, via API REST)** aparece como sistema externo que realiza a reescrita. O caso "Encerrar" corresponde ao comando `sair` da CLI. O tratamento de erros fica de fora por ser o fluxo básico.

## 3. Testes e resultados

### Testes reais (chamadas à API, manuais — 2026-11-07)

| Teste | Entrada ou situação | Resultado esperado | Resultado obtido |
|---|---|---|---|
| Modelo descontinuado | `LLM_MODEL_NAME=gemini-2.5-flash` | Resposta do modelo | 404 "no longer available to new users" |
| Alta demanda | `gemini-3.8-flash` | Resposta do modelo | 503 "high demand" (recorrente) |
| Troca de modelo | `gemini-3.5-flash` | Resposta do modelo | Funcionou sem erros |
| Servidor lento | Timeout de 30 s | Resposta do modelo | `ReadTimeout` (traceback longo, sem tratamento) |
| Conexão válida | Chave, URL e modelo corretos, `max_tokens=50` | 200 com texto | 200, mas sem texto (`finish_reason: length`, `completion_tokens: 0`) |

### Testes reais do cliente (`enviar_prompt_llm`, `gemini-3.5-flash`, temperatura 0.7 — 2026-11-08)

Chamada real à API, com a instrução de reescrita em tom formal colada antes do texto (o prompt fixo ainda não estava implementado). As saídas variam entre execuções; abaixo, o que foi obtido em uma execução.

| Teste | Entrada | Resultado esperado | Resultado obtido |
|---|---|---|---|
| Informal com abreviações | `vc pode me mandar o relatório pra hj?` | Versão formal, sentido preservado | "Você poderia me enviar o relatório para hoje?" |
| Informal com gíria | `oi, to atrasado, chego em 10 min, avisa o pessoal pfv` | Versão formal, sentido preservado | "Olá, estou atrasado e chegarei em 10 minutos. Por gentileza, avise a todos." ("pessoal" virou "a todos", mudança pequena) |
| Texto já formal | `Prezado senhor, segue em anexo o documento solicitado.` | Texto mantido ou quase igual | "Prezado Senhor, encaminho, em anexo, o documento solicitado." (reescreveu um texto que já estava formal) |

### Testes reais da CLI (`python -m src.app`, `gemini-3.5-flash`, temperatura 0.7 — 2026-11-08)

Execução de ponta a ponta, com a instrução de sistema fixa já implementada. As saídas variam entre execuções; abaixo, o que foi obtido em uma execução.

| Teste | Entrada | Resultado esperado | Resultado obtido |
|---|---|---|---|
| Texto já formal (com espaço no início) | ` Você poderia, por gentileza, pegar o lápis que está naquela mesa e trazê-lo para mim?` | Texto mantido ou quase igual | "Poderia, por gentileza, pegar o lápis localizado naquela mesa e trazê-lo até mim?" (alterou um texto já formal; o espaço inicial foi removido pelo `strip()`) |
| Gíria e erros de escrita | `eae chefe, nao vo conseguir ir na reuniao hj, tive um imprevisto aq. dps te explico, blz?` | Versão formal, sentido preservado | "Prezado, não poderei comparecer à reunião de hoje, pois tive um imprevisto. Posteriormente explicarei o ocorrido, tudo bem?" (sentido preservado; acrescentou "Prezado" e manteve "tudo bem?") |
| Risada e exclamações | `mano, o sistema caiu de novo kkkk ja é a terceira vez essa semana, alguem precisa resolver isso urgente!!!` | Tom profissional, urgência preservada, sem inventar causas | "O sistema apresentou indisponibilidade novamente, sendo esta a terceira ocorrência nesta semana. É necessária a resolução deste problema com urgência." (bom) |
| Texto longo e vago | `oi tudo bem? queria saber se vc consegue me ajudar com aquele negócio de ontem, sabe? o das planilhas, mas se tiver ocupado nao precisa não` | Versão formal completa, mantendo a vagueza | "Olá, tudo bem? Gostaria de saber se você teria disponibilidade para me auxiliar com a questão das planilhas tratada ontem. Contudo, se estiver ocupado no momento, não" (**resposta cortada no meio da frase**; ver Falha 7) |
| Texto já formal | `Prezados, solicito a gentileza de encaminhar o relatório até sexta-feira.` | Texto mantido ou quase igual | "Prezados, solicito o encaminhamento do relatório até sexta-feira, por gentileza." (reescreveu um texto já formal; ver Limitação 1) |

### Testes simulados (mock, offline)
- Arquivos em `tests/` (`test_app.py`, `test_client.py`, `test_configuracao.py`, `test_erros.py` e `test_registro.py`), sem chamada real nem gasto de requisições. `python -m pytest`: 42 passaram.
- Credencial **ausente e inválida** foi demonstrada por teste **simulado** (status 401). Com o Gemini a chave é obrigatória, então a ausência é recusada pela API.

| Teste | Entrada ou situação | Resultado esperado | Resultado obtido |
|---|---|---|---|
| Credencial inválida ou ausente | Status 401 | Mensagem cita `LLM_API_KEY`, sem expor a chave | Passou |
| Modelo ou endereço inexistente | Status 404 | Mensagem cita modelo, base e caminho | Passou |
| Limite de requisições | Status 429 | Mensagem pede para aguardar | Passou |
| Indisponibilidade | Status 503 | Mensagem de serviço indisponível | Passou |
| Recusa genérica | Status 400 | Mensagem com o status | Passou |
| Timeout | `ReadTimeout` e `ConnectTimeout` | Mensagem com o tempo em segundos | Passou |
| Falha de conexão | `ConnectionError` | Mensagem de conexão | Passou |
| Certificado | `SSLError` | Mensagem de SSL, não a de conexão | Passou |
| Resposta inesperada | Sem `choices`, `choices` vazio, corpo não JSON | Mensagem de formato inesperado ou JSON | Passou |
| Resposta vazia | Texto vazio ou ausente | Mensagem de resposta vazia | Passou |
| Resposta cortada | `finish_reason: length` | Mensagem cita `LLM_MAX_TOKENS` | Passou |
| Segurança | 401 com chave fictícia | Chave não aparece na mensagem | Passou |
| Configuração inválida | Base ou modelo ausente, número inválido ou fora da faixa, `#` no caminho | Mensagem cita a variável | Passou |
| Entrada vazia | Vazio, espaços, quebra de linha, tabulação | LLM não é chamado | Passou |
| Instrução enviada | Configuração com instrução de teste | Instrução vai na mensagem `system` | Passou |
| Log sem dados sensíveis | Chamada com chave, mensagem e resposta fictícias | Nenhuma das três no registro | Passou |
| Log em arquivo | Pasta temporária | Arquivo criado com a linha | Passou |

### Validação em ambiente limpo (execução real — 2026-11-28)

| Teste | Entrada ou situação | Resultado esperado | Resultado obtido |
|---|---|---|---|
| Instalação limpa | `.venv` nova e `requirements.txt` | Instala sem erro | Instalou |
| Testes | `python -m pytest` | Todos passam | 42 passaram |
| Modelos disponíveis | Comando de listagem do README | Lista de modelos | Listou, incluindo `gemini-3.5-flash` |
| Entrada válida | `Pode me mandar o relatório que você vai mandar amanhâ` | Versão formal | "Poderia, por gentileza, me enviar o relatório que será encaminhado amanhã?" |

### Testes do programa (CLI)

| Teste | Entrada ou situação | Resultado esperado | Resultado obtido |
|---|---|---|---|
| Encerrar | `sair` / `SAIR` | Programa encerra | Encerra |
| Entrada vazia | Enter sem texto | Envio impedido, orientação ao usuário | Orientação exibida e LLM não chamado (teste simulado, `tests/test_app.py`) |
| Credencial ausente / inválida | Teste simulado com 401 (`tests/test_erros.py`) | Mensagem sem expor dados, volta ao prompt | Mensagem "A chave de API está ausente ou foi recusada (401)…", sem a chave |
| Erro da chamada na CLI | Execução real com `LLM_MODEL_NAME` inexistente | Mensagem curta, sem traceback, volta ao prompt | "Modelo ou endereço não encontrado (404). Confira LLM_MODEL_NAME, LLM_API_BASE_URL e LLM_API_PATH.", sem traceback, e voltou ao prompt |

## 4. Falhas e limitações

### Falha 1 — Modelo descontinuado (404)
- **O que aconteceu:** o `gemini-2.5-flash` deixou de estar disponível para contas novas.
- **Como foi identificada:** teste manual da API, mensagem do servidor.
- **Como foi tratada:** troca de `LLM_MODEL_NAME` no `.env`, sem mexer no código.
- **Por que permanece:** modelos podem ser descontinuados de novo; o nome do modelo precisa continuar configurável.
- **Tratamento (issue #8):** o 404 agora vira `ErroLLM` com a mensagem "Modelo ou endereço não encontrado (404)", que cita `LLM_MODEL_NAME`, `LLM_API_BASE_URL` e `LLM_API_PATH`; a CLI volta ao prompt.

### Falha 2 — Variável de ambiente antiga sobrescrevendo o `.env`
- **O que aconteceu:** mesmo com o `.env` corrigido, o programa seguia usando o modelo antigo.
- **Como foi identificada:** o script imprimia o modelo antigo; a sessão do PowerShell tinha `LLM_MODEL_NAME` definida.
- **Como foi tratada:** `Remove-Item Env:LLM_MODEL_NAME`; decisão de usar `override=True` no `load_dotenv`.
- **Por que permanece:** não permanece: com `override=True`, o valor do `.env` prevalece sobre a variável do ambiente.

### Falha 3 — Indisponibilidade por alta demanda (503)
- **O que aconteceu:** o `gemini-3.8-flash` respondeu repetidamente "high demand" (503).
- **Como foi identificada:** status 503 nos testes manuais da API.
- **Como foi tratada:** troca do modelo para `gemini-3.5-flash` pelo `.env`, que passou a funcionar sem erros. Depois, a mensagem clara no cliente (`client.py`) foi implementada (issue #8): o 503 e os demais 5xx viram "O serviço do LLM está indisponível ou sobrecarregado".
- **Por que permanece:** a demanda do serviço está fora do controle do projeto; um modelo pode voltar a ficar indisponível, por isso o 503 continua sendo um erro a tratar no código.

### Falha 4 — Timeout de leitura
- **O que aconteceu:** `ReadTimeout` após 30 s; sem tratamento, o terminal mostrou um traceback extenso.
- **Como foi identificada:** execução do script de teste.
- **Como foi tratada:** `try/except requests.exceptions.Timeout` no `client.py` (issue #8), que levanta `ErroLLM` com "O LLM não respondeu em N segundos. Tente de novo ou aumente LLM_TIMEOUT."; a CLI mostra a mensagem e volta ao prompt. O `ConnectTimeout` também cai nessa mensagem, porque o `except Timeout` vem antes do `except ConnectionError`.
- **Por que permanece:** o servidor pode demorar de novo; o tempo continua configurável em `LLM_TIMEOUT`.

### Falha 5 — Resposta sem texto (`finish_reason: length`)
- **O que aconteceu:** status 200, mas o campo `content` não veio; o modelo gastou o limite de 50 tokens no raciocínio interno.
- **Como foi identificada:** corpo da resposta (`completion_tokens: 0`).
- **Como foi tratada:** `max_tokens` maior (`LLM_MAX_TOKENS=1000` no `.env`); `extrair_texto` (issue #8) trata `content` ausente ou vazio como "A resposta do LLM veio vazia".
- **Por que permanece:** um modelo que raciocina pode esgotar o limite de novo; a mensagem agora orienta a aumentar `LLM_MAX_TOKENS`.

### Falha 6 — Exemplo de configuração inconsistente com o código
- **O que aconteceu:** o `.env.example` inicial trazia a URL completa terminando em `/chat/completions`, mas o código acrescenta esse caminho; quem copiasse o exemplo geraria `.../chat/completions/chat/completions` (404).
- **Como foi identificada:** revisão da montagem da URL ao pensar em outros provedores (institucional e Ollama).
- **Como foi tratada:** URL base e caminho separados em duas variáveis (`LLM_API_BASE_URL` e `LLM_API_PATH`), `.env.example` atualizado com a base e comentários, e README com a tabela de variáveis.
- **Por que permanece:** não permanece como erro; fica a limitação de que o formato de pedido e de resposta continua sendo o compatível com OpenAI.

### Falha 7 — Resposta cortada no meio da frase
- **O que aconteceu:** na CLI, a entrada `oi tudo bem? queria saber se vc consegue me ajudar com aquele negócio de ontem, sabe? o das planilhas, mas se tiver ocupado nao precisa não` gerou uma resposta interrompida em "Contudo, se estiver ocupado no momento, não".
- **Como foi identificada:** execução real da CLI (2026-11-08); a frase termina sem pontuação.
- **Investigação (2026-11-08):** script de diagnóstico local (não versionado) repetiu a mesma entrada duas vezes, com `max_tokens` 1000 e 4000. Em ambas a resposta veio **completa** (`finish_reason: "stop"`), então o corte **não foi reproduzido**; a falha é intermitente.

  | `max_tokens` | `prompt_tokens` | `completion_tokens` | `total_tokens` | `finish_reason` | Texto |
  |---|---|---|---|---|---|
  | 1000 | 85 | 43 | 864 | `stop` | Completo ("... compreendo perfeitamente.") |
  | 4000 | 85 | 38 | 889 | `stop` | Completo ("... não há problema.") |

  Evidência indireta da causa: a soma `prompt + completion` é só 128 e 123 tokens, mas o `total_tokens` é 864 e 889. Os cerca de 740 a 770 tokens restantes não aparecem como texto; presume-se que sejam o raciocínio interno do modelo (como na Falha 5), que parece ocupar a maior parte do limite de 1000. Sobra pouca margem para o texto, e uma execução em que o raciocínio fosse maior poderia esgotar o limite e cortar a resposta (`finish_reason: "length"`), o que explicaria o corte observado na CLI. Essa explicação é uma inferência: o `finish_reason` da execução cortada não foi registrado.
- **Como foi tratada:** `LLM_MAX_TOKENS=2000` no `.env.example` e, no código (issue #8), `extrair_texto` verifica o `finish_reason` **antes** do texto: com `length`, levanta `ErroLLM` ("A resposta foi cortada porque o limite de tokens acabou. Aumente LLM_MAX_TOKENS no .env."). A resposta cortada é tratada como erro, e não exibida como se estivesse completa. Teste simulado cobre os casos com e sem texto.
- **Por que permanece:** a resposta do modelo varia entre execuções (as duas respostas acima terminam de formas diferentes), então o corte pode reaparecer com limites apertados. Agora o usuário é avisado, mas a correção continua sendo aumentar `LLM_MAX_TOKENS`.

### Falha 8 — README levou ao erro na validação em ambiente limpo (Ubuntu)
- **O que aconteceu:** ao clonar o projeto e seguir o README em um terminal Ubuntu, os comandos do bloco do Windows (PowerShell) foram executados e falharam: `python` não encontrado (no Ubuntu é `python3`), `Set-ExecutionPolicy` e `.venv\Scripts\Activate.ps1` inexistentes.
- **Como foi identificada:** teste em ambiente limpo (Ubuntu), seguindo apenas o README (2026-11-08).
- **Como foi tratada:** o README passou a avisar, no passo 2, para executar apenas o bloco do sistema operacional em uso, e a incluir a instrução `sudo apt install python3-venv` para o caso de o módulo `venv` não estar instalado no Ubuntu/Debian.
- **Por que permanece:** não permanece como erro; o aviso reduz o risco, mas depende de a pessoa ler a instrução antes de copiar o primeiro bloco.

### Falha 9 — Variável opcional deixada vazia no `.env` quebra a chamada (404)
- **O que aconteceu:** no teste em ambiente limpo (Ubuntu, Python 3.14), o `.env` ficou com `LLM_API_PATH=` sem valor. A chamada falhou com `404 Client Error: Not Found for url: .../v1beta/openai/` e a CLI encerrou com traceback. Ao preencher `LLM_API_PATH=/chat/completions`, funcionou ("Vc pode mi passar aquela caneta?" → "Você poderia me passar aquela caneta?").
- **Como foi identificada:** execução real da CLI seguindo o README (2026-11-08); a URL do erro mostrava que o caminho não foi acrescentado.
- **Causa:** o código usa `os.getenv("LLM_API_PATH", "/chat/completions")`, e o valor padrão só vale quando a variável **não existe**. Com a variável presente e vazia, `getenv` devolve `""`; a URL ficou `base + "/" + ""`, ou seja, só a base, e a API respondeu 404. O mesmo vale para `LLM_TEMPERATURE`, `LLM_MAX_TOKENS` e `LLM_TIMEOUT` (nesses casos, o erro seria `ValueError` em `float("")`/`int("")`).
- **Como foi tratada:** primeiro, com a correção pontual `os.getenv(...) or padrao` e teste de variáveis vazias; depois, de forma geral, com `ler_variavel` e `ler_numero` (ver Decisão 2), que tratam vazio ou só espaços como ausente para todas as variáveis.
- **Por que permanece:** não permanece: variável vazia usa o padrão (issue #7) e os erros HTTP viram mensagem (issue #8).

### Falha 10 — Configuração trocada e esquecida: erro de rede com traceback gigante (equívoco meu)
- **O que aconteceu:** ao testar o endereço do LLM institucional, troquei `LLM_API_BASE_URL` para `https://servidor-interno.exemplo:porta/` no `.env` e **esqueci de voltar** aos valores do Gemini. Ao executar `python -m src.app` e digitar "Olá", o programa encerrou com um traceback de mais de 50 linhas, terminando em `NameResolutionError ... Failed to resolve 'servidor-interno.exemplo' ([Errno 11001] getaddrinfo failed)`.
- **Dois equívocos, na mesma configuração:**
  1. **Provedor trocado e esquecido.** O `.env` ficou apontando para o servidor interno, enquanto o modelo (`gemini-3.5-flash`) e a chave continuavam sendo os do Gemini. Misturar a base de um provedor com a chave e o modelo de outro é um erro de configuração, e teria um efeito de segurança: se o nome tivesse resolvido, a **chave do Gemini seria enviada no cabeçalho `Authorization` a outro servidor**. Não houve vazamento, porque o nome nem resolveu e nenhuma requisição saiu do computador.
  2. **Caminho do endpoint comentado errado.** A linha estava `LLM_API_PATH=#/chat/completions`. O `#` depois do `=` não comenta a linha: o `python-dotenv` leu o valor como `#/chat/completions`, e a URL ficou `https://servidor-interno.exemplo:porta/#/chat/completions`. Em uma URL, o `#` inicia o fragmento, que o `requests` não envia, e o pedido iria só para `/` (o traceback mostrava `url: /`). Mesmo com o servidor acessível, o resultado seria um erro 404 ou 405.
- **Como foi identificada:** pela última linha do traceback (`Failed to resolve ...`) e pelo trecho `url: /`; a leitura do `.env` e a reprodução da montagem da URL confirmaram o `#` como causa do caminho perdido. Antes, o guia da plataforma já informava que o endereço `servidor-interno.exemplo:porta` só é acessível por aplicações dentro do ambiente da plataforma, o que explica por que o nome não resolve na máquina local.
- **Como foi tratada:** restaurei no `.env` a base, o caminho (`/chat/completions`), o modelo e a chave do Gemini; as linhas do institucional ficaram guardadas **comentadas, com o `#` no começo da linha** (e não depois do `=`). Regra adotada: ao trocar a base da URL de provedor, trocar junto a chave e o modelo.
- **Por que permanece:** trocar de provedor e esquecer ainda é possível; o que mudou é que o erro agora aparece como mensagem curta. Antes do tratamento, qualquer servidor inacessível gerava um traceback longo.
- **Tratamento (issue #8):** o `except requests.exceptions.ConnectionError` (issue #8) transforma o erro em "Não foi possível conectar ao servidor do LLM. Verifique a internet e o LLM_API_BASE_URL.", sem traceback e sem expor a URL; a CLI volta ao prompt. A validação da configuração (issue #7) já cobre o `#` no caminho.
- **Por que isso justifica o tratamento de exceções (nível Intermediário):** este episódio mostra, com um caso real e doméstico, que um erro de configuração ou de rede é **comum e previsível**, e que o traceback bruto atrapalha em vez de ajudar: são dezenas de linhas de bibliotecas internas (`urllib3`, `requests`) antes de a causa aparecer na última. Um tratamento com `try/except` de `requests.exceptions.ConnectionError` (e a validação da configuração antes da chamada) transformaria isso em uma mensagem curta, compreensível e sem detalhes técnicos desnecessários, que é exatamente o que o enunciado pede do nível Intermediário ("encerrar de maneira controlada... apresentar uma mensagem compreensível"). Também reforça a importância de não expor credenciais ao testar configurações diferentes.

### Limitações conhecidas

#### Limitação 1 — O modelo reescreve textos que já estão formais
- **O que aconteceu:** ao receber `Prezado senhor, segue em anexo o documento solicitado.`, o modelo devolveu "Prezado Senhor, encaminho, em anexo, o documento solicitado.", alterando uma frase que já estava em tom formal (trocou "segue" por "encaminho" e mudou a pessoa verbal).
- **Como foi identificada:** teste real com um texto já formal (2026-11-08). Reproduzida na CLI com outros dois textos já formais: "Você poderia, por gentileza, pegar o lápis..." virou "Poderia, por gentileza, pegar o lápis localizado..." e "Prezados, solicito a gentileza de encaminhar o relatório..." virou "Prezados, solicito o encaminhamento do relatório..., por gentileza."
- **Como foi tratada:** não foi tratada; a instrução padrão não pede para manter textos já formais.
- **Por que permanece:** a sensação de "já está formal" depende do modelo; uma correção exigiria ajustar a instrução e comparar o antes e o depois.

#### Limitação 2 — Modelos pequenos podem ignorar a instrução de devolver só o texto reescrito
- **O que pode acontecer:** com modelos menores ou locais (por exemplo, via Ollama), o modelo pode acrescentar comentários, aspas ou explicações, mesmo com a instrução de sistema pedindo apenas o texto reescrito; modelos que "pensam" podem ainda incluir o raciocínio na resposta, dependendo da versão.
- **Como foi identificada:** não foi observada nos testes (nenhum segundo provedor foi testado); é um risco previsto.
- **Como foi tratada:** não tratada.
- **Por que permanece:** o projeto não valida nem limpa o conteúdo gerado; o cumprimento da instrução depende do modelo escolhido por quem executa.

#### Outras limitações
- O cliente só entende o formato de resposta compatível com OpenAI (`choices[0].message.content`); a interface nativa do Ollama (`/api/chat`) exigiria ajustes no pedido e na leitura da resposta.
- A saída do LLM varia entre execuções, então os resultados dos testes reais valem para a execução registrada.
- Em um dos casos o modelo trocou "pessoal" por "a todos", uma pequena mudança de sentido; não há verificação automática de que o sentido foi totalmente preservado.
- O log não é rotacionado: o arquivo cresce a cada execução.
- Com uma `LLM_INSTRUCAO` própria, o resultado pode deixar de ser uma reescrita formal.

## 5. Uso de IA no desenvolvimento

Usei a IA para me apoiar em decisões, nas tarefas, no código e na documentação. Como tenho dificuldade e tudo era novo para mim, esse apoio foi muito importante neste primeiro momento. Mesmo assim, continuei participando das decisões importantes e buscando aprender coisas novas.

| Ferramenta | Tarefa delegada | Resultado aproveitado | Correções ou alterações | Forma de verificação |
|---|---|---|---|---|
| Claude (Claude Code) | Leitura da documentação do projeto e orientação sobre fluxo de Git/PR | Fluxo issue → branch → PR → `dev` → `main` e uso de tags | _A preencher_ | Conferido com o enunciado e o material de apoio |
| Claude (Claude Code) | Esqueleto de `app.py`, `client.py` e `test_client.py` | Estrutura base | _A preencher_ | `python -m pytest` (1 passed) |
| Claude (Claude Code) | Organização das tarefas a serem implementadas: divisão do trabalho em issues, definição do escopo de cada nível (Básico, Intermediário, Avançado) e rascunho da issue do fluxo funcional, com tarefas e critérios de aceitação | Divisão em issues e checklist de tarefas, adaptados ao problema escolhido | _A preencher (ajustes feitos por mim)_ | Conferido com o enunciado e o material de apoio |
| Claude (Claude Code) | Orientação passo a passo para implementar o `client.py` (configuração do `.env`, `POST`, instrução de sistema) e discussão da compatibilidade com outros provedores (Ollama, institucional) | Estrutura do cliente, testes com mock e ajustes de configuração (caminho configurável, chave opcional e timeout configurável) | Digitei e testei o código por conta própria; a ideia da variável `LLM_API_PATH` foi minha; ajustei nomes e testes ao projeto. _Conferir e ajustar esta coluna com o que de fato foi alterado._ | `python -m pytest` e testes reais contra a API |
| Claude (Claude Code) | Script local de teste manual da API | Diagnóstico de 404, 503, timeout e resposta vazia | Ajuste de URL, modelo e `max_tokens` | Execução real contra a API |
| Claude (Claude Code) | Orientação passo a passo, com o código proposto, para erros da chamada, organização do código, instrução configurável e logs (issues #8, #9, #16 e #18) | Código e testes propostos, digitados por mim | Pedi uma versão mais simples quando os testes e os logs ficaram complexos | `python -m pytest` e execução da CLI |
| Claude (Claude Code) | Edições diretas, a meu pedido: README (erros, Gemini, `LLM_INSTRUCAO`), ajustes de estilo no código e este relatório | Textos e ajustes incorporados | Pedi uma seção própria deixando claro que a `LLM_INSTRUCAO` é opcional e os comandos do README em blocos separados | Revisão do diff e `python -m pytest` |
| Claude (Claude Code) | Manual de estudo para reconstruir o projeto (não faz parte da entrega) | Material de estudo | _A preencher_ | _A preencher_ |

## 6. Reflexão final

- **Principal aprendizado:** percebi que uma aplicação simples como esta pode ter várias utilidades quando integrada a outros sistemas. Também aprendi muito sobre Python, linguagem em que eu tinha bastante dificuldade, principalmente na integração com APIs de modelos de IA.
- **Competência mais desenvolvida:** sem dúvida, o pensamento crítico e a compreensão da arquitetura da aplicação: entender como as coisas funcionam.
- **Aspecto que ainda precisa ser aprimorado:** permitir que a aplicação se integre melhor a outros modelos, que usam estruturas diferentes, e, no código, melhorar a separação de responsabilidades.
