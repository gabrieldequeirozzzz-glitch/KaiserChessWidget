# Kaiser Chess Widget — protótipo Android

Este é um **projeto-fonte inicial**, não um APK pronto. Ele define um widget nativo com tabuleiro e controles básicos, preparado para evoluir para jogo completo.

## Estado honesto do protótipo
- Widget Android nativo e atualização por toque: estrutura inicial.
- Biblioteca de regras: chesslib (dependência JitPack).
- Reiniciar e voltar: estrutura inicial.
- **Ainda não inclui uma IA Stockfish nem tem rating Elo 1600 validado.**
- A renderização 8×8 em RemoteViews precisa ser testada e ajustada em aparelhos reais; fabricantes como Xiaomi/HyperOS podem limitar atualização e interação de widgets.

## Como gerar o APK pelo celular
1. Crie um repositório no GitHub e envie todos os arquivos desta pasta.
2. Abra a aba **Actions** do repositório.
3. Execute **Build Android APK**.
4. Quando terminar, baixe o artefato `KaiserChessWidget-debug`.
5. Extraia o APK e instale no Android. O Android pode pedir autorização para instalar pelo navegador/gerenciador de arquivos.
6. Adicione o widget Kaiser Chess pela tela de widgets do launcher.

## Próxima etapa necessária
Integrar um binário Android do Stockfish com UCI e calibrar `Skill Level`/limites de busca. Um nível de engine não equivale automaticamente a Elo FIDE/Chess.com/Lichess; o alvo 1600 precisa de partidas de teste.
