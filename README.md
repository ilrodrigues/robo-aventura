# Robô Aventura

Abra `dist/index.html` no navegador para jogar. Não precisa instalar dependências.

A criança toca ou arrasta nas cartas para montar seu algoritmo. As setas indicam direções fixas na tela. Cada comando percorre uma casa. O botão X exclui um comando. Para reordenar por toque, selecione um comando e toque noutro comando ou numa posição indicada; Escape cancela a seleção. Arrastar continua disponível com mouse e caneta.

A interface compacta adapta os painéis à tela: em monitores, código e tabuleiro ficam lado a lado, com as cartas numa faixa inferior; em celulares, o tabuleiro vem primeiro, seguido pelo código e pelas cartas. A lista longa rola dentro do próprio painel, mantendo os controles de execução próximos. Em telas baixas ou com ampliação, a página pode rolar para preservar a leitura.

## Aventuras

1. **O tesouro do Robi:** chegar ao baú.
2. **Passeio pela cidade:** desviar dos prédios e chegar ao carregador.
3. **Uma carta fora do lugar:** montar um caminho até o carregador, começando com uma lista vazia.
4. **Vamos poupar bateria?:** experimentar chegar em quatro movimentos. Caminhos maiores também concluem a atividade.
5. **Robi artista:** executar uma sequência válida para criar um desenho colorido e concluir a trilha automaticamente.

As cinco fases têm tabuleiros de 3 × 3. O jardim extra tem 5 × 5, cinco pedras aleatórias e sempre um caminho até a saída. **Reiniciar Jardim** cria outra distribuição e limpa a tentativa. **Voltar ao início** mantém as pedras e a lista; **Limpar** mantém as pedras e esvazia a lista.

Ao esbarrar em obstáculos ou bordas, o Robi treme e para antes do movimento inválido. A preferência de movimento reduzido do dispositivo é respeitada. Cada execução começa na posição inicial. Limites: oito comandos nas missões, dezesseis no ateliê e trinta no jardim.

Após uma conclusão, há dois segundos para observar o trajeto e uma faixa de celebração abaixo do tabuleiro. Nas fases 1 a 4, o jogo avança após mais três segundos. **Ficar nesta fase** pausa o avanço; **Próxima fase** permite continuar imediatamente. O ateliê encerra a trilha e oferece acesso ao jardim.

## Desenvolvimento e publicação

O jogo usa HTML, CSS e JavaScript, sem instalação ou etapa de compilação. A pasta publicável é `dist/`; mantenha `index.html`, `style.css` e `game.js` juntos. Os caminhos dos arquivos são relativos, compatíveis com hospedagem em subpastas.

Para verificar a lógica com Node.js, execute `node check.cjs`. Os testes abrangem os tempos de conclusão, avanço de fase, colisões, geração de jardins e inclusão, exclusão e reorganização dos comandos.

Para uma prévia HTTP local, execute na pasta `dist`: `python -m http.server 5173 --bind 127.0.0.1` e abra http://127.0.0.1:5173.

O jogo não exige cadastro nem serviços externos para a lógica. As fontes do Google são opcionais, com substitutas locais. Conquistas e desenhos duram apenas durante a sessão.
