English: [README.md](README.md)

<p align="center"><img src="docs/assets/logo.svg" width="96" alt="Logótipo do Almighty LLM Router"></p>

# Almighty LLM Router

**Um endereço local para todos os fornecedores de modelos, com alternativa automática.**

Servidor compatível com a API da OpenAI, no computador, que tenta os modelos escolhidos pela ordem até um responder.

Windows 10/11 · Sem conta, sem nuvem · Sem telemetria

## Capturas de ecrã

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/pt/status-dark.png">
  <img src="docs/screenshots/pt/status.png" alt="Página Estado">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/pt/chat-dark.png">
  <img src="docs/screenshots/pt/chat.png" alt="Página Conversa">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/pt/pool-editor-dark.png">
  <img src="docs/screenshots/pt/pool-editor.png" alt="Edição de um grupo">
</picture>

## O que resolve

Cada fornecedor tem endereço, chave, limites e dias maus próprios. Um plano gratuito esgota-se ao meio-dia, uma resposta chega vazia, uma chave atinge o limite e as ferramentas param. O Router mantém um só endereço para todos e passa ao modelo seguinte sem intervenção.

## Como funciona

1. **Um endereço.** Qualquer ferramenta compatível com a OpenAI aponta para `http://localhost:8790/v1`.
2. **Grupos.** Cada grupo é uma lista ordenada de modelos e chaves: gratuitos primeiro, pagos quando escolhidos, hardware próprio quando existe.
3. **Alternativa.** Uma falha ou uma resposta vazia passa o pedido à linha seguinte.
4. **Memória.** Limites, pausas e quotas diárias de cada chave são acompanhados; os pedidos esperam numa fila guardada em disco.

## Funcionalidades

- **Pontos de acesso e grupos.** Uma porta por tipo de trabalho (texto, visão, embeddings, voz, reordenação, código...), cada uma servida por um grupo.
- **Sem respostas vazias.** Uma resposta sem texto, sem chamada de ferramenta e sem áudio conta como falha.
- **Muitas APIs.** Conversa, embeddings, reordenação, moderação, imagem, voz, transcrição, voz em tempo real e passagem direta.
- **Várias chaves por fornecedor,** usadas à vez, com estado por chave.
- **Página de gestão.** Diagrama de estado, conversa, histórico, monitorização; tema claro e escuro.
- **Um programa pequeno.** Aplicação na barra do Windows, instalador por utilizador, sem nada mais para instalar.

## Privacidade e dados

- Corre no computador, a escutar em `127.0.0.1`; é obrigatório um token de cliente antes de escutar na rede.
- Os pedidos seguem para os fornecedores definidos nos grupos. Os planos gratuitos podem guardá-los: não se devem enviar dados pessoais ou confidenciais.
- As chaves ficam no Gestor de Credenciais do Windows e só os nomes são mostrados. As conversas e o histórico ficam no computador, sem cifra.
- Além dos fornecedores, a única ligação é a verificação de atualizações a api.github.com (sem conta nem cookies). Nunca instala sozinha: **Atualizar** (Sobre) verifica antes o SHA-256 e o certificado de assinatura. Desligar: **Sobre > Atualizações > Verificação automática**.

## Idiomas

Estão incluídos inglês e português de Portugal. Qualquer pessoa pode juntar outro sem recompilar: **Sobre > Exportar inglês**, traduzir, **Importar idioma**. Ver [Adicionar um idioma](docs/manual.pt.md#adicionar-um-idioma).

## Obter

- Descarregar `almighty-llm-router-windows-x86_64.zip` e `SHA256SUMS` da [última versão](https://github.com/pmsnascimento/almighty-llm-router/releases/latest), descompactar e executar `.\install.ps1`. Por utilizador, sem administrador.
- Abrir o ícone da barra, executar o assistente de configuração e apontar uma ferramenta a `http://localhost:8790/v1` com o modelo `auto`.
- Manual: [English](docs/manual.md) · [Português](docs/manual.pt.md)

## Licença

Utilização pessoal gratuita. Não é permitida utilização comercial, cópia nem engenharia inversa. Ver [LICENSE](LICENSE).

## Detalhes técnicos

Rust · programa único · fila em SQLite · HTTP/1.1 · rustls · API compatível com a OpenAI · barra do Windows
