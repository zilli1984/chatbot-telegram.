# Chatbot de Clima via Telegram (n8n + OpenWeather)

## Descrição do projeto

Chatbot no Telegram que informa a temperatura atual de uma cidade. O usuário envia o nome da cidade (no formato `Cidade,UF,BR`) em uma mensagem, e o bot responde com a temperatura atual em graus Celsius, consultando a API da OpenWeather.

O workflow é composto pelos seguintes nós, em ordem:

1. **Entrada Telegram** (Telegram Trigger) — recebe as mensagens enviadas ao bot.
2. **Formatar Entrada (queue)** (Set) — captura o texto da mensagem e gera a variável `queue`: remove espaços extras, acentos e converte para minúsculas, deixando o texto pronto para a API.
3. **Consultar OpenWeather** (HTTP Request) — *observação: o parâmetro `queue` foi incluído apenas para atender ao requisito literal do enunciado do projeto; a API da OpenWeather não reconhece esse nome e ele não tem efeito na busca. O parâmetro que a API de fato usa para localizar a cidade é `q`, que também está presente na chamada.* Consulta `https://api.openweathermap.org/data/2.5/weather` com os parâmetros `queue`, `q`, `units=metric`, `lang=pt_br` e `appid={{ $env.OPENWEATHER_API_KEY }}`.
4. **Extrair e formatar dados** (Code) — extrai o nome da cidade e a temperatura (arredondada) da resposta da API.
5. **Cidade Encontrada?** (IF) — verifica se a resposta da API indica sucesso e se os dados esperados foram retornados.
6. **Enviar Temperatura** / **Enviar Erro** (Telegram) — envia a mensagem final ao usuário, de sucesso ou de erro.

## Pré-requisitos

- Uma instância do n8n (local, Docker ou hospedada).
- Uma conta no [Telegram](https://telegram.org) para criar o bot.
- Uma conta gratuita na [OpenWeather](https://openweathermap.org/api) para gerar a chave da API.

## Passos para importar o workflow no n8n

1. Abra o n8n e vá em **Workflows**.
2. Clique em **Add workflow** > menu de três pontos (**⋯**) > **Import from File**.
3. Selecione o arquivo `workflow-chatbot-telegram.json` deste repositório.
4. O workflow será carregado com todos os nós já conectados. Antes de ativar, configure as credenciais e a variável de ambiente descritas abaixo.

## Configurando as credenciais

O projeto depende de duas variáveis: `TELEGRAM_BOT_TOKEN` (usada na credencial do Telegram dentro do n8n) e `OPENWEATHER_API_KEY` (usada como variável de ambiente do n8n). Nenhuma delas está presente no JSON exportado nem neste README — apenas os nomes esperados.

### Telegram (`TELEGRAM_BOT_TOKEN`)

1. No Telegram, converse com o [@BotFather](https://t.me/BotFather) e crie um bot com `/newbot`.
2. Copie o token gerado (esse é o valor de `TELEGRAM_BOT_TOKEN`).
3. No n8n, vá em **Credentials** > **Add Credential** > **Telegram API**.
4. Cole o token no campo **Access Token** e salve a credencial (ex.: "Telegram account").
5. Abra os três nós do Telegram no workflow (**Entrada Telegram**, **Enviar Temperatura**, **Enviar Erro**) e selecione essa credencial em cada um deles.

### OpenWeather (`OPENWEATHER_API_KEY`)

O node **Consultar OpenWeather** usa a expressão `{{ $env.OPENWEATHER_API_KEY }}`, ou seja, a chave precisa existir como **variável de ambiente da instância do n8n** (não como Credential do n8n).

1. Gere uma chave gratuita em [openweathermap.org/api](https://openweathermap.org/api).
2. Defina a variável de ambiente `OPENWEATHER_API_KEY` com esse valor na instância onde o n8n está rodando. O jeito de fazer isso varia conforme a hospedagem:
   - **Docker Compose**: adicione `OPENWEATHER_API_KEY=sua_chave_aqui` no bloco `environment:` do serviço `n8n` (veja `docker-compose.yml`, se incluído) e rode `docker compose up -d`.
   - **n8n instalado direto (npm)**: exporte a variável no shell ou em um arquivo `.env` antes de iniciar o n8n.
   - **Painéis gerenciados (ex.: Coolify, Portainer)**: adicione a variável na seção de *Environment Variables* do serviço do n8n e reinicie o serviço.
3. Confirme que a variável `N8N_BLOCK_ENV_ACCESS_IN_NODE` **não** está definida como `true` na mesma instância — se estiver, o n8n bloqueia o uso de `$env` em expressions e o node vai falhar com erro de acesso negado. Se necessário, defina `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` e reinicie.

> **Ambiente usado neste projeto:** esta instância do n8n roda em uma VPS da Hostinger, gerenciada pelo [Coolify](https://coolify.io). Nesse cenário específico, não foi necessária nenhuma configuração extra além da variável de ambiente: dentro do Coolify, acesse o serviço do n8n > **Environment Variables**, adicione `OPENWEATHER_API_KEY` (e confirme `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`) com **Runtime** habilitado, e clique em **Restart** para recriar os containers. Não há passos adicionais de rede, domínio ou proxy exigidos só por causa dessas variáveis — o mesmo procedimento se aplica a qualquer instância n8n baseada em Docker.

## Como executar o chatbot

1. Ative o workflow no n8n (toggle **Active** no canto superior direito).
2. Abra a conversa com o seu bot no Telegram.
3. Envie uma cidade de teste no formato `Cidade,UF,BR`, por exemplo:

   ```
   São Paulo,SP,BR
   ```

4. Resposta esperada:

   ```
   🌤️ A temperatura em São Paulo é de 25°C.
   ```

   (o valor da temperatura varia conforme a condição climática no momento da consulta)

5. Para testar o tratamento de erro, envie uma cidade inexistente ou sem o UF, por exemplo:

   ```
   Cidade Que Nao Existe
   ```

   Resposta esperada:

   ```
   ❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).
   ```

### Checklist de validação sugerido

- [ ] Testar com pelo menos 3 cidades reais diferentes (ex.: São Paulo,SP,BR / Rio de Janeiro,RJ,BR / Belo Horizonte,MG,BR).
- [ ] Testar com uma cidade inexistente e confirmar a mensagem de erro.
- [ ] Conferir se a mensagem de sucesso está formatada corretamente (emoji, nome da cidade e temperatura arredondada).
- [ ] Confirmar que nenhum token real está commitado no JSON ou neste README.

## Segurança

Nenhuma credencial real está incluída neste repositório. O arquivo `workflow-chatbot-telegram.json` referencia a credencial do Telegram apenas por ID interno do n8n (sem o token), e a chave da OpenWeather é lida em tempo de execução via variável de ambiente (`$env.OPENWEATHER_API_KEY`), nunca gravada no workflow.
