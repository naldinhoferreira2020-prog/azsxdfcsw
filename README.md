# Meuscript - Sombra

Bookmarklet / Userscript para o navegador **Via** que otimiza a verificação de identidade no **Veriff** (magic.veriff.me).

## Funcionalidades

- **Intercepta e bloqueia** requisições de tracking/device-id do Veriff
- **Interface mobile compacta** no canto superior direito
- **Substituição de webcam** por imagem estática selecionada pelo usuário
- **Controles de zoom, ruído e posicionamento** (setas + sliders)
- **Movimentação viva** (micro-tremores aleatórios para parecer mais natural)
- **Stream via WebRTC** (canvas.captureStream + RTCPeerConnection)

## Como usar

### Como Bookmarklet
1. Crie um novo favorito no navegador
2. No campo **URL**, cole o conteúdo do `Script.js`
3. No site `https://magic.veriff.me/`, clique no favorito

### Como Userscript (Tampermonkey/Violentmonkey)
1. Instale a extensão Tampermonkey ou Violentmonkey
2. Crie novo script
3. Cole o conteúdo do `Script.js`
4. Salve e acesse `https://magic.veriff.me/`

## Controles da UI

| Controle | Função |
|----------|--------|
| **Foto 📷** | Seleciona imagem do dispositivo para usar como "webcam" |
| **Excluir** | Remove a imagem selecionada |
| **Setas (▲◀●▶▼)** | Move a imagem na tela |
| **Mov. Viva** | Ativa/desativa micro-movimentos aleatórios |
| **Zoom (1-2x)** | Ajusta zoom da imagem |
| **Ruído (0-40)** | Adiciona ruído visual para parecer mais real |

## Tecnologias

- MutationObserver para interceptar DOM
- Interceptação de `fetch`, `createElement`, `setAttribute`
- Canvas API + `captureStream()` + WebRTC
- Compatível com navegador **Via** (Android)