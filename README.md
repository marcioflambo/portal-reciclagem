# Separa Aí!

Portal infantil (6 a 10 anos) sobre poluição dos rios e reciclagem, num único `index.html` com CSS e JavaScript embutidos. Os desenhos são SVG feito à mão dentro da página; não há arquivo de imagem nem biblioteca.

## O que tem

- Jogo "Ajude a limpar o rio!": a criança arrasta (ou toca) cada um dos 10 lixos até o caixote certo do ecoponto. O rio fica mais limpo a cada acerto. Funciona com mouse, toque e teclado (Tab e Enter). Sons gerados na hora (Web Audio), com botão para desligar.
- A turma do ecoponto: os cinco caixotes com o que comem e o que não comem.
- Jogo "Chuva de lixo": um lixo de cada vez cai do céu e a criança toca no caixote certo antes de ele chegar ao chão (ou aperta as teclas 1 a 5). São 3 vidas, a queda fica mais rápida a cada 5 pontos e o recorde fica guardado no navegador (`localStorage`). O jogo pausa sozinho quando sai da tela.
- Quanto tempo o lixo fica no mar: linha do tempo em escala logarítmica.
- Para onde vai a lata: ciclo animado da reciclagem da lata.
- Verdade ou mentira?: cinco cartas que viram, com placar.
- Missões da semana: cinco tarefas que ficam guardadas no navegador (`localStorage`).
- Rodapé para pais e professores, com as fontes e o QR code do site.

## Como abrir

Dê dois cliques em `index.html`. Não precisa de servidor. As fontes (Baloo 2 e Nunito) vêm do Google Fonts; sem internet, a página usa a fonte do sistema.

## No ar

Site público pelo GitHub Pages: https://marcioflambo.github.io/portal-reciclagem/

Os dois cartões "Jogue no celular!" trazem o QR code desse endereço, em SVG dentro de cada `.qr-slot`. Ao tocar no QR, ele abre ampliado. Se o endereço mudar, gere um SVG novo (por exemplo com a biblioteca Python `segno`) e troque o conteúdo dos dois `.qr-slot` e o `href` dos dois `[data-qr-link]`.

## Fontes dos números e das regras

- Cores e regras do ecoponto: Sociedade Ponto Verde (pontoverde.pt).
- Tempo de cada objeto no mar (jornal, caixa de papelão, sacola, lata, garrafa plástica, linha de pesca): estimativas do NOAA e do Woods Hole Sea Grant (EUA). Variam com o sol, a água e o tamanho do objeto.
- Lata com alumínio reciclado gasta cerca de 95% menos energia: Aluminum Association.
