# Manual do Almighty LLM Router

English: [manual.md](manual.md). Resumo e descarga: [README](../README.pt.md).

## Instalar

1. Descarregar `almighty-llm-router-windows-x86_64.zip` e `SHA256SUMS` da [última versão](https://github.com/pmsnascimento/almighty-llm-router/releases/latest); comparar o SHA-256 do zip com a linha de `SHA256SUMS`.
2. Descomprimir e executar `.\install.ps1` no PowerShell. A instalação é por utilizador, sem administrador, e arranca com o Windows (`-Autostart:$false` desliga-o).
3. Desinstalar com `.\install.ps1 -Uninstall`; pergunta se se mantêm as definições e os dados (mantêm-se por omissão).
4. Atualizar pelo botão **Atualizar** em Sobre, ou executando o instalador da nova versão.

Os programas são assinados com um certificado autoassinado: o Windows não confia nele e mostra um editor desconhecido.

## Primeiros passos

1. Abrir o ícone da barra: a página de gestão abre em `http://127.0.0.1:8790/admin`.
2. **Configuração > Assistente de configuração** junta as chaves dos serviços escolhidos, gratuitos e pagos. Cada chave é testada.
3. Apontar qualquer ferramenta compatível com a OpenAI a `http://localhost:8790/v1` com o modelo `auto`.
4. **Estado** mostra os pedidos: clientes à direita, fornecedores à esquerda.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/pt/status-dark.png">
  <img src="screenshots/pt/status.png" alt="Página Estado">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/pt/configuration-dark.png">
  <img src="screenshots/pt/configuration.png" alt="Página Configuração">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/pt/setup-dark.png">
  <img src="screenshots/pt/setup.png" alt="Assistente de configuração">
</picture>


## Páginas

| Página | Para que serve |
|---|---|
| Estado | Diagrama de pedidos, clientes, router, fornecedores e pontos de acesso, com contagens de um período |
| Conversa | Experimenta um modelo, um grupo ou Automático; separadores, pesquisa, ficheiros anexados, ditado |
| Configuração | Assistente, chaves, fornecedores próprios, catálogos de modelos |
| Fornecedores | Estado de cada fornecedor e chave; juntar, testar, ordenar, desligar ou apagar chaves |
| Grupos | Linhas ordenadas de modelo e chave |
| Pontos de acesso | Uma porta onde responde um grupo |
| Clientes | Quem está ligado ou enviou pedidos |
| Histórico | Cada pedido e como terminou; uma linha abre o pedido e a resposta |
| Definições | Opções da aplicação, chaves de acesso, idioma, ícone da barra |
| Monitorização | CPU, memória, disco e E/S de disco, registos, estado das chaves e dos pontos de acesso |
| Sobre | Versão, licença, atualizações, idioma, comunicar um problema |

## Chaves

**Fornecedores > Adicionar chave** aceita uma ou várias chaves (uma por linha, ou um ficheiro `.env`), descobre o fornecedor pela chave quando consegue e testa cada uma. As chaves ficam no Gestor de Credenciais do Windows. Só se mostram os nomes e os últimos quatro carateres. Pode escolher-se outra origem de chaves na instalação com `-KeyLauncher <script>`, `-KeyList '<excerto>'` e `-KeySet '<excerto>'`: um script que entrega as chaves ao serviço, um excerto que imprime os nomes que a origem guarda e outro que guarda uma chave escrita.

A primeira chave de um fornecedor é usada até este a recusar, e depois a seguinte. Um limite de pedidos pausa a chave pelo tempo indicado pelo fornecedor, uma quota diária gasta até às 00:00 UTC, e uma chave rejeitada ou sem crédito durante um dia. Com todas as chaves em pausa, o pedido passa à linha seguinte. As pausas sobrevivem a um reinício.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/pt/providers-dark.png">
  <img src="screenshots/pt/providers.png" alt="Página Fornecedores">
</picture>


## Grupos e pontos de acesso

Um **grupo** é uma lista ordenada de linhas, cada uma um modelo e uma chave. As mesmas chaves podem estar por ordem diferente em cada modelo, uma linha pode ser desligada, e o grupo usa só gratuitos, só pagos, ou gratuitos primeiro e depois pagos. As linhas arrastam-se (ou movem-se com o teclado). O nome de um grupo pode ser pedido como `model` na porta principal.

Um **ponto de acesso** é uma porta onde responde um grupo, com nome próprio e instruções acrescentadas a cada conversa. Existem pontos prontos por tipo de trabalho; um ponto sem modelo utilizável (sem chave) não aparece. As portas escutam em `127.0.0.1` e pedem o mesmo token de cliente que a porta principal.

| Ponto de acesso | Porta |
|---|---|
| Texto, Visão | 8801, 8802 |
| Embeddings | 8803 |
| Multimodal, Raciocínio, Código, Rápido | 8804 a 8807 |
| Contexto longo, Ferramentas | 8808, 8809 |
| Voz para texto, Texto para voz, Reordenação | 8810 a 8812 |
| OCR, Decisão | 8819, 8820 |

Vetores de modelos de embeddings diferentes não são comparáveis, por isso um ponto de embeddings tem um só modelo e uma só dimensão.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/pt/pools-dark.png">
  <img src="screenshots/pt/pools.png" alt="Página Grupos">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/pt/pool-editor-dark.png">
  <img src="screenshots/pt/pool-editor.png" alt="Editar um grupo">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/pt/endpoints-dark.png">
  <img src="screenshots/pt/endpoints.png" alt="Página Pontos de acesso">
</picture>


## Quando algo falha

Uma chamada que falha ou responde sem nada passa à linha seguinte; uma resposta em fluxo não pode mudar depois do primeiro token. Se nada puder servir o pedido, a resposta é `503` com `Retry-After`. `GET /health` mostra a fila e os fornecedores.

## Conversa

A página Conversa envia para Automático, para um grupo ou para um modelo. As conversas são separadores, com nome, emoji e pesquisa. Depois da primeira mensagem, o mesmo modelo é consultado para um título curto (pode desligar-se nas Definições). As imagens vão para modelos que as veem; texto, código, ficheiros Office e zip seguem como texto; o PDF vai para modelos da OpenAI, do OpenRouter e do Gemini. O menu do microfone escolhe quem escreve o texto ditado: o grupo do router, um modelo Whisper no navegador (descarga opcional) ou o serviço de voz do navegador.

**As conversas e os ficheiros anexados ficam guardados como ficheiros em `data/chats`, com o texto das mensagens, sem cifra.** Apagar uma conversa remove-os; as Definições têm um limite de tamanho, um número de dias a guardar e uma exportação.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/pt/chat-dark.png">
  <img src="screenshots/pt/chat.png" alt="Página Conversa">
</picture>


## Ícone da barra

O ponto mostra o estado: verde a funcionar, amarelo alguns fornecedores em pausa, vermelho todos em pausa, cinzento parado. Um clique abre a página de gestão; o botão direito abre o menu (estado, abrir, iniciar ou parar o serviço, definições, sair).

![Estados do ícone da barra](screenshots/pt/tray-states.png)

## Atualizações

**Sobre > Atualizações** mostra a versão atual e a última verificação. A verificação corre ao arrancar e a cada 24 h enquanto a **Verificação automática** estiver ativa (por omissão), e **Verificar agora** corre-a de imediato. Só lê a última versão em api.github.com; nunca instala sozinha.

**Atualizar** descarrega a versão, confere o SHA-256 com `SHA256SUMS` e o certificado de assinatura, executa o instalador e reinicia o router; recusa-se enquanto houver pedidos a ser respondidos, só avança de versão e repõe a anterior se a nova não arrancar. **Forçar atualização** reinstala a versão atual. As atualizações só se instalam a partir do computador onde corre o router.

Não é preciso conta. Um token do GitHub já existente no computador (ambiente ou Gestor de Credenciais) é enviado só a api.github.com e, se o servidor o recusar, o pedido repete-se uma vez sem ele.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/pt/about-dark.png">
  <img src="screenshots/pt/about.png" alt="Página Sobre">
</picture>


## Adicionar um idioma

Estão incluídos inglês e português de Portugal. Um idioma novo não exige recompilar:

1. **Sobre > Exportar inglês** guarda o ficheiro inglês.
2. Preencher `_code` (por exemplo `fr` ou `de-AT`) e `_name` (o nome mostrado na lista) e traduzir os textos. Os marcadores como `{version}` mantêm-se.
3. **Importar idioma** verifica o ficheiro (um objeto JSON com as chaves do inglês, até 1 MB) e guarda-o em `locales/`, na pasta de configuração. Os textos em falta usam o inglês.

As traduções podem ser enviadas através de Issues, para serem incluídas numa próxima versão.

## Monitorização e limites

A Monitorização desenha CPU, memória, disco e E/S de disco com histórico, abre a pasta dos registos e copia informação de diagnóstico; o nível, o tamanho, o número de ficheiros e a retenção dos registos definem-se aí. São aceites no máximo 512 ligações por porta e 1000 pedidos em fila (depois `429`); o corpo de um pedido tem um tempo limite para chegar (`408`).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/pt/monitoring-dark.png">
  <img src="screenshots/pt/monitoring.png" alt="Página Monitorização">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/pt/history-dark.png">
  <img src="screenshots/pt/history.png" alt="Página Histórico">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/pt/clients-dark.png">
  <img src="screenshots/pt/clients.png" alt="Página Clientes">
</picture>


## Privacidade e dados

- Nada é recolhido nem enviado sem um clique explícito: sem telemetria, sem envio em segundo plano. O único pedido agendado é a verificação de atualizações, que pode ser desligada.
- **Comunicar um problema** (Sobre) mostra exatamente o que sairia, sem caminhos, nomes, endereços, anfitriões nem chaves. Guarda um zip, copia o texto ou abre uma nova issue; o envio direto está desligado até ser permitido.
- `data/queue.db` guarda o histórico: uma linha por pedido durante 7 dias e, se não for desligado, o pedido e a resposta, sem cifra, até 7 dias e 50 MB, com as chaves e os tokens retirados antes. A pasta deve ser protegida.
- Os pedidos seguem para os fornecedores dos grupos. Muitos planos gratuitos podem guardá-los ou usá-los para treino.
- O router escuta em `127.0.0.1`. Antes de escutar na rede tem de existir um token de cliente; o serviço recusa arrancar sem ele.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/pt/settings-dark.png">
  <img src="screenshots/pt/settings.png" alt="Página Definições">
</picture>


## Licença

Utilização pessoal gratuita. Não é permitida utilização comercial, cópia nem engenharia inversa. Ver [LICENSE](../LICENSE).
