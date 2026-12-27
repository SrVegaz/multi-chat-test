DISCLAIMER: Feito com IA.

# Chat unificado para lives

Twitch, Kick e YouTube na mesma janela, para usar como dock no OBS ou direto no navegador. Só leitura, sem login e sem chave de API.

**Abrir:** https://SrVegaz.github.io/multi-chat-test/chat.html

## Como usar no OBS

1. Vá em **Docks → Docks de navegador personalizados**.
2. Dê um nome, cole o link acima e clique em **Aplicar**.
3. No dock, clique em **Canais** e adicione os seus.

Os canais ficam salvos no seu próprio OBS ou navegador. Ninguém mais vê a sua lista.

## Plataformas

| Plataforma | O que colocar | Como aparece |
|---|---|---|
| Twitch | Nome ou link do canal | Misturado na lista |
| Kick | Nome ou link do canal | Misturado na lista |
| YouTube | Link da live (muda a cada transmissão) | Ao lado ou embaixo, separado |
| YouTube pelo Streamer.bot | Nada, deixe em branco | Misturado na lista |

A opção pelo Streamer.bot só lê as suas próprias lives. Ela precisa do Streamer.bot aberto, com a conta do YouTube conectada e o WebSocket Server ligado.

Se o Kick não achar o canal pelo nome, o próprio chat mostra o que fazer.

## O que tem

- Emotes da Twitch, do Kick, do 7TV e do BTTV (o BTTV não funciona no Kick)
- Cores dos nomes e marcação de dono, mod e VIP
- Mensagens apagadas ficam riscadas
- A rolagem pausa quando você sobe para ler
- Reconexão automática, separada por plataforma

## Ajustes do YouTube

Com uma live adicionada, aparecem em **Canais** as opções de posição, tamanho e corte do topo e do rodapé. Para mudar o espaço de cada chat, arraste a barra entre os dois.

O YouTube pode abrir em "Principais mensagens", que esconde parte do chat. Para ver tudo, zere **Cortar topo**, troque para o chat ao vivo e corte de novo.

## Opções no link

| No fim do link | O que faz |
|---|---|
| `?painel=2` | Lista de canais separada, para ter mais de um dock |
| `?tamanho=18` | Tamanho da letra, em px |

Para usar as duas juntas: `?painel=2&tamanho=18`

## Se algo não funcionar

- **Continua na versão antiga:** coloque `?v=2` no fim do link e aumente o número a cada atualização. A versão aparece no fim do painel **Canais**.
- **O YouTube não aparece na página:** use o link do site. Com o arquivo aberto direto do PC, ele só abre em outra janela.
- **O Kick parou:** a conexão com o Kick não é oficial e pode quebrar quando eles mudam algo. Se a barra do topo avisar que a chave mudou, o arquivo precisa ser atualizado.

Projeto independente, sem vínculo com Twitch, Kick, YouTube, 7TV ou BTTV.
