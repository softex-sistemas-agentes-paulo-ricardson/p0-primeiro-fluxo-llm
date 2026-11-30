# P0 — Primeiro Fluxo com LLM

Aplicação em Python, executada no terminal, que reescreve uma mensagem informal em **tom formal e profissional** usando um LLM por meio de uma API REST.

Projeto desenvolvido durante o **Bloco 0 (Nivelamento) do Programa TrendsIA**.

---

## 🎯 Sobre o projeto

**Problema:** uma pessoa que escreve mensagens do dia a dia precisa transformar um texto informal em uma versão em tom formal e profissional, porque tem dificuldade de ajustar o tom sem mudar o sentido.

- **Usuário ou público:** estudantes e profissionais que escrevem e-mails, avisos e pedidos a pessoas de outros níveis hierárquicos e querem uma versão em tom formal do que digitaram.
- **Entrada:** mensagem informal, digitada no terminal.
- **Saída:** a mesma mensagem reescrita em tom formal.

**Por que um LLM?** trocar palavras por uma tabela de substituições (por exemplo, "vc" por "você") não resolve, porque a formalidade depende do contexto, da gíria e da estrutura da frase. O LLM reescreve a frase inteira preservando o sentido.

### Caso de uso

![Diagrama de caso de uso: a pessoa digita uma mensagem informal no terminal e recebe a versão formal, reescrita por um LLM](p0-caso-de-uso-basico.png)

### Exemplos de entrada e saída

| Entrada | Saída |
|---|---|
| `vc pode me mandar o relatório pra hj?` | Você poderia me enviar o relatório para hoje? |
| `oi, to atrasado, chego em 10 min, avisa o pessoal pfv` | Olá, estou atrasado e chegarei em 10 minutos. Por gentileza, avise a todos. |
| `mano, o sistema caiu de novo kkkk ja é a terceira vez essa semana, alguem precisa resolver isso urgente!!!` | O sistema apresentou indisponibilidade novamente, sendo esta a terceira ocorrência nesta semana. É necessária a resolução deste problema com urgência. |

A saída do LLM varia entre execuções; os exemplos acima são de execuções reais com `gemini-3.5-flash`.

## 📁 Estrutura do Projeto

```text
p0-primeiro-fluxo-llm/
├── .venv/                    # Ambiente virtual isolado (não versionado)
├── logs/                     # Registros de execução (criada ao rodar; não versionada)
├── src/
│   ├── __init__.py           # Marca a pasta como pacote Python
│   ├── app.py                # Interface de linha de comando (captura a entrada e exibe a resposta)
│   ├── client.py             # Cliente HTTP isolado (configuração e chamada à API do LLM)
│   └── registro.py           # Configuração do registro de execução (log)
├── tests/
│   ├── test_app.py           # Testes offline da CLI (entrada vazia)
│   ├── test_client.py        # Testes offline do cliente HTTP, com mock da API
│   ├── test_configuracao.py  # Testes offline de leitura e validação da configuração
│   ├── test_erros.py         # Testes offline do tratamento de erros da chamada
│   └── test_registro.py      # Testes offline do registro de execução
├── .env.example              # Modelo de configuração, sem credenciais reais
├── .gitignore                # Arquivos e pastas fora do controle de versão
├── LICENSE                   # Licença do projeto
├── p0-caso-de-uso-basico.png # Diagrama de caso de uso
├── README.md                 # Este guia
├── RELATORIO_EXECUCAO.md     # Decisões, testes, falhas e uso de IA
└── requirements.txt          # Dependências do projeto
```

## ⚙️ Pré-requisitos

- Python 3.10 ou superior (desenvolvido com Python 3.14.8).
- Git instalado e configurado no terminal.
- Acesso a um LLM por API compatível com OpenAI (ver "Configuração do LLM").

## 🚀 Como Configurar e Reproduzir o Ambiente

Para configurar o ambiente de desenvolvimento local em uma nova máquina, siga os passos abaixo:

### 1. Clonar o Repositório

```bash
git clone https://github.com/softex-sistemas-agentes-paulo-ricardson/p0-primeiro-fluxo-llm.git
```

```bash
cd p0-primeiro-fluxo-llm
```

### 2. Criar e Ativar o Ambiente Virtual (`.venv`)

> **Execute apenas o bloco do seu sistema operacional.** Os comandos do Windows (`python`, `Set-ExecutionPolicy`, `.venv\Scripts\...`) não funcionam no Linux/macOS, e os do Linux/macOS (`python3`, `source`) não funcionam no PowerShell.

- **Windows (PowerShell):**

  ```powershell
  python -m venv .venv
  ```

  ```powershell
  (Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned) ; .venv\Scripts\Activate.ps1
  ```

- **Windows (Prompt de Comando - CMD):**

  ```bat
  python -m venv .venv
  ```

  ```bat
  .venv\Scripts\activate.bat
  ```

- **Linux / macOS (Bash):**

  ```bash
  python3 -m venv .venv
  ```

  ```bash
  source .venv/bin/activate
  ```

  São **dois comandos separados**: copie e execute **um bloco de cada vez**. Colar os dois na mesma linha faz o `venv` falhar com `Unable to create directory '.../.venv/bin/activate'`. Para rodar os dois de uma vez, encadeie com `&&`:

  ```bash
  python3 -m venv .venv && source .venv/bin/activate
  ```

  No Ubuntu/Debian, se aparecer "ensurepip is not available" ou "python3-venv is not installed", instale o módulo **com `sudo`**:

  ```bash
  sudo apt update
  ```

  ```bash
  sudo apt install python3-venv
  ```

  A mensagem de erro do Ubuntu pode sugerir um pacote com a versão do Python, como `apt install python3.14-venv`. Copie o nome indicado na mensagem, mas **acrescente o `sudo`** (sem ele ocorre erro de permissão do `dpkg`):

  ```bash
  sudo apt install python3.14-venv
  ```

  Se a primeira tentativa falhou, a pasta `.venv` fica incompleta (sem `.venv/bin/activate`). Remova-a antes de recriar o ambiente:

  ```bash
  rm -rf .venv
  ```

  ```bash
  python3 -m venv .venv
  ```

  ```bash
  source .venv/bin/activate
  ```

Verifique se o terminal exibe o prefixo `(.venv)` no início da linha de comando para confirmar que a ativação foi concluída com sucesso.

### 3. Instalar as Dependências

Com o ambiente virtual devidamente ativado, execute a instalação dos pacotes declarados no manifesto:

```bash
pip install -r requirements.txt
```

### 4. Validar o Isolamento das Bibliotecas

Para conferir se os pacotes foram instalados dentro do ambiente isolado, execute:

```bash
pip list
```

Os seguintes pacotes devem constar na listagem:

- `requests 2.34.2`
- `python-dotenv 1.2.4`
- `pytest 9.2.0`
- `requests-mock 1.12.1`

## 🔑 Configuração do LLM

Copie o arquivo de exemplo e preencha com os dados do seu provedor:

- **Windows (PowerShell):** `Copy-Item .env.example .env`
- **Linux / macOS:** `cp .env.example .env`

O programa usa qualquer API compatível com OpenAI (`POST /chat/completions`, com a resposta em `choices[0].message.content`). Provedor e modelo utilizados no desenvolvimento: **Gemini, `gemini-3.5-flash`**.

| Variável | Descrição |
|---|---|
| `LLM_API_BASE_URL` | Base da API, sem o caminho final |
| `LLM_API_PATH` | Caminho do endpoint (opcional; padrão `/chat/completions`) |
| `LLM_API_KEY` | Chave da API (pode ficar vazia em servidores sem autenticação) |
| `LLM_MODEL_NAME` | Nome do modelo, como o provedor o identifica |
| `LLM_TEMPERATURE` | Temperatura de geração (opcional; padrão `0.7`) |
| `LLM_MAX_TOKENS` | Limite de tokens da resposta (opcional; padrão `1000`) |
| `LLM_TIMEOUT` | Tempo máximo de espera, em segundos (opcional; padrão `30`) |
| `LLM_INSTRUCAO` | **Opcional.** Não preencha para usar a aplicação normalmente (ver "Opcional: mudar o comportamento") |

As variáveis marcadas como opcionais podem ficar vazias ou ser removidas: nesse caso, o programa usa o valor padrão.

Para comentar uma linha do `.env`, coloque o `#` no **começo** da linha:

```dotenv
# LLM_API_PATH=/chat/completions     (certo: a linha é ignorada)
LLM_API_PATH=#/chat/completions      (errado: o # vira parte do valor)
```

Exemplo com Gemini:

```
LLM_API_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/
LLM_API_PATH=/chat/completions
LLM_API_KEY=<sua chave>
LLM_MODEL_NAME=gemini-3.5-flash
```

Exemplo com Ollama local:

```
LLM_API_BASE_URL=http://localhost:11434/v1
LLM_API_PATH=/chat/completions
LLM_API_KEY=
LLM_MODEL_NAME=<nome que aparece em "ollama list">
LLM_TIMEOUT=120
```

> Nunca versione o arquivo `.env`: ele contém a chave da API e está no `.gitignore`.

Modelos que raciocinam antes de responder gastam parte do limite de tokens nesse raciocínio. Se a resposta vier cortada, aumente `LLM_MAX_TOKENS` (por exemplo, para `2000`).

Os testes simulados (mock) não exigem chave nem acesso à rede; só a execução real do programa exige o `.env` preenchido.

## 🔐 Usando o Gemini (Google)

O projeto foi desenvolvido com a API do Gemini. Se for usar outro provedor, pule esta seção.

### 1. Obter a chave

1. Acesse o [Google AI Studio](https://aistudio.google.com/apikey) com a sua conta Google e aceite os termos, se for solicitado.
2. Clique em **Create API key**.
3. Copie a chave e guarde-a somente no seu arquivo `.env`.

A cobrança, os limites gratuitos e os tipos de chave mudam com o tempo: confira a [documentação das chaves](https://aistudio.google.com/docs/api-key) antes de usar.

> A chave é um segredo. Não a coloque no código, no `.env.example`, em capturas de tela ou em vídeos. Se ela vazar, apague-a no AI Studio e crie outra.

### 2. Configurar o `.env`

```dotenv
LLM_API_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/
LLM_API_PATH=/chat/completions
LLM_API_KEY=<sua chave>
LLM_MODEL_NAME=gemini-3.5-flash
```

A URL acima é a do modo compatível com OpenAI, que é o formato que este programa entende.

### 3. Consultar os modelos disponíveis

Com o `.env` preenchido e o ambiente virtual ativado, na raiz do projeto:

```bash
python -c "import os,requests; from dotenv import load_dotenv; load_dotenv('.env'); r=requests.get('https://generativelanguage.googleapis.com/v1beta/openai/models', headers={'Authorization':'Bearer '+os.environ['LLM_API_KEY']}, timeout=30); r.raise_for_status(); print(*[m['id'] for m in r.json()['data']], sep=chr(10))"
```

O comando lê a chave do `.env`, sem que você precise digitá-la no terminal, e lista um nome de modelo por linha. Copie o nome desejado para `LLM_MODEL_NAME` (a lista mostra os nomes com o prefixo `models/`; use o que vem depois dele, por exemplo `gemini-3.5-flash`).

A lista inclui modelos que não servem para esta aplicação (imagem, áudio, *embeddings*); escolha um de geração de texto. Modelos são descontinuados com o tempo: se aparecer o erro 404, consulte a lista de novo. Veja também a [página de modelos](https://aistudio.google.com/docs/models).

## 🧩 Opcional: mudar o comportamento (`LLM_INSTRUCAO`)

> **Você não precisa disto para usar a aplicação.** Deixe `LLM_INSTRUCAO` vazia, ou remova a linha, e o programa faz o que se propõe: reescrever a sua mensagem em tom formal e profissional.

Esta variável é para quem quer **experimentar** outros usos. Ela **substitui por completo** a instrução padrão enviada ao modelo; não é somada a ela.

Instrução padrão (usada quando a variável está vazia):

> Você reescreve mensagens em tom formal e profissional, em português do Brasil. Não acrescente nem remova informações e preserve o sentido original. Responda apenas com o texto reescrito, sem comentários, aspas ou explicações.

Exemplo no `.env`, em uma única linha e entre aspas:

```dotenv
LLM_INSTRUCAO="Você reescreve mensagens em tom cordial e descontraído. Responda apenas com o texto reescrito."
```

Para voltar ao comportamento original, deixe a variável vazia:

```dotenv
LLM_INSTRUCAO=
```

**Atenção:** com uma instrução própria, o resultado é por sua conta. O que este README descreve (tom formal, sentido preservado, só o texto reescrito) refere-se à instrução padrão.

## Erros de configuração

| Mensagem (início) | Correção |
|---|---|
| `LLM_API_BASE_URL não foi definida` | Defina a base da API. |
| `LLM_API_BASE_URL deve começar...` | Use `https://` (ou `http://` local). |
| `LLM_MODEL_NAME não foi definido` | Defina o nome do modelo. |
| `LLM_API_PATH contém '#'` | Comente a linha com `#` no início. |
| `LLM_MAX_TOKENS deve ser um número` | Use um inteiro. |
| `LLM_TIMEOUT deve ser maior que 0` | Use um valor positivo (segundos). |

Variável **obrigatória** vazia (`LLM_API_BASE_URL` ou `LLM_MODEL_NAME`) gera a mensagem de "não foi definida". Variável **opcional** vazia não é erro: o programa usa o valor padrão.

## Erros da chamada ao LLM

Quando a chamada falha, a CLI mostra `Erro ao consultar o LLM: <mensagem>` e volta ao prompt, sem traceback. A mensagem nunca exibe a chave nem a URL completa.

| Mensagem (início) | Correção |
|---|---|
| `A chave de API está ausente ou foi recusada (401)` | Confira `LLM_API_KEY`. |
| `Acesso negado (403)` | Verifique as permissões da chave. |
| `Modelo ou endereço não encontrado (404)` | Confira `LLM_MODEL_NAME`, `LLM_API_BASE_URL` e `LLM_API_PATH`. |
| `Limite de requisições atingido (429)` | Aguarde um pouco e tente de novo. |
| `O serviço do LLM está indisponível ou sobrecarregado (5xx)` | Tente de novo mais tarde. |
| `O LLM não respondeu em N segundos` | Tente de novo ou aumente `LLM_TIMEOUT`. |
| `Não foi possível conectar ao servidor do LLM` | Verifique a internet e `LLM_API_BASE_URL`. |
| `Falha na verificação do certificado SSL` | Confira `LLM_API_BASE_URL`. |
| `A resposta foi cortada porque o limite de tokens acabou` | Aumente `LLM_MAX_TOKENS`. |
| `A resposta do LLM veio vazia` ou `em formato inesperado` | Tente de novo. |

## ▶️ Execução

Com o ambiente virtual ativado, na raiz do projeto:

```bash
python -m src.app
```

Digite a mensagem informal e pressione Enter. Para encerrar, digite `sair`.

## 📝 Registros

Cada execução é registrada em `logs/app.log`: horário, modelo, duração e falhas. A chave, a mensagem digitada e a resposta do modelo não são gravadas. A pasta `logs/` não é versionada.

## 🧪 Testes

```bash
python -m pytest
```

Os testes rodam offline, com `requests-mock`, e não gastam requisições da API. Os cenários de erro (credencial ausente ou inválida, timeout, falha de conexão, indisponibilidade e resposta vazia, cortada ou inesperada) são **simulados** em `tests/test_erros.py`. A entrada vazia é testada em `tests/test_app.py`, também sem chamada real. O registro de execução é testado em `tests/test_registro.py`. A execução normal do programa, com o `.env` preenchido, é a única parte **real**, feita contra o LLM.

## 🚧 Limites do projeto

- Só reescreve o tom: não traduz, não confere fatos e não responde perguntas.
- Uma mensagem por vez, sem histórico de conversa.
- Uso local pelo terminal, sem interface gráfica ou web.
- Um único LLM por execução, em API compatível com OpenAI.

## ⚠️ Limitações conhecidas

- Modelos pequenos ou locais podem ignorar a instrução de devolver apenas o texto reescrito.
- O modelo pode reescrever até um texto que já está formal.
- A saída do LLM varia entre execuções.
- Em casos raros, a resposta pode vir cortada se o limite de tokens for apertado (ver `LLM_MAX_TOKENS`).
- O cliente entende o formato de resposta compatível com OpenAI; a interface nativa do Ollama (`/api/chat`) não é suportada.

## 🎥 Vídeo de demonstração

[Assistir no YouTube](https://youtu.be/62Cnnr2ViT8)
