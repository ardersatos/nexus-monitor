# Histórico de versões

Todas as versões estão em [`versoes/`](versoes). O NEXUS mostra estas notas na janela NOVIDADES.

## v2.8.4
[⬇ zip completo](versoes/v2.8.4/NEXUS-Monitor-v2.8.4.zip?raw=1) · [atualização](versoes/v2.8.4/NEXUS-Monitor-v2.8.4-update.zip?raw=1)

- Widgets: retirei os widgets de estética (experimentais) da 2.8.3: dia da semana, horas, data e ano; o aspeto «Estética» das letras mantém-se.
- Widgets: vidro estilo iOS (opção nova em Opções, nos widgets): luz suave a descer do topo, brilho fino nas margens e um aro de luz muito fino; o vidro escuro não clareia. Desligado, fica o vidro de antes.
- Equalizador: por trás da curva aparece o som que está a passar pelo dispositivo (analisador de espetro, só no PC), a curva é suave e há um controlo de proteção contra a distorção; o aviso de que o dispositivo não está preparado ficou bem visível.
- Auscultadores: ao ligares o cabo para carregar, já não aparecem duas vezes na lista de baterias.
- Widgets: o arco do sol liga-se à bola, a Lua é mais nítida e realista (o lado escuro ainda se vê) e o mapa-mundo é maior e mais limpo.
- Widgets: letra clara ou escura automática pelo papel de parede (também com o Wallpaper Engine); pilhas de widgets (botão direito, «Juntar numa pilha com…», e a roda do rato troca); modo de editar como no iPhone (botão direito, «Editar widgets»: abanam e ganham botão de tirar e de mudar o tamanho); clicar num widget abre a página certa do NEXUS.
- Sistema: os números dentro dos anéis (CPU, GPU, RAM) passam de um valor para o outro a deslizar, em vez de saltarem.
- Baterias: ícones novos nos anéis dos dispositivos (rato, teclado, auscultadores, auriculares, comando e outro), mais detalhados e ao estilo dos widgets da Apple.
- Widgets: novo widget «Aplicações»: atalhos dos programas que escolheres, em mosaicos de vidro com o ícone de cada um. Carrega para abrir; com o botão direito adicionas ou tiras programas e atalhos. Fica tudo guardado no PC.
- Widgets: novo widget «Tempo»: cidade, temperatura, estado e as próximas 6 horas; de noite mostra a fase da Lua desenhada. Precisa da internet, por isso vem desligado: liga «Procurar o tempo na internet» (só envia as coordenadas da cidade a open-meteo.com).
- Widgets: novo widget «Sol e Lua»: o próximo nascer ou pôr do sol com o arco do dia e a Lua grande com a fase de agora. Calculado no PC, sem internet.
- Widgets: novo widget «Mapa-mundo»: mapa de pontos com a linha do dia e da noite, as cidades do relógio de ponteiros em destaque e a hora da primeira em grande. Calculado no PC, sem internet.
- Widgets: as cidades do tempo e do sol passam a ser as principais de cada país das línguas do NEXUS (Lisboa, São Paulo, Madrid, Cidade do México, Paris, Berlim, Londres e Nova Iorque); os widgets novos ficaram com as mesmas larguras e alturas dos outros; o relógio de ponteiros tem um desenho novo.
- Baterias: o «cheio em …» já não é cortado: a letra do tempo tem mais espaço.
- Baterias: o tempo até aos 100 % fica guardado nas definições do NEXUS: reiniciar ou atualizar o NEXUS a meio de uma carga já não o perde.
- Baterias: o tempo até aos 100 % já calculado nunca volta a «a calcular»: se não houver ritmo novo, fica o anterior a descer, e o ritmo fica guardado logo para as cargas seguintes.
- Widgets: um texto que não cabe na largura encolhe um pouco antes de ser cortado (por exemplo «cheia em 3h24» nas baterias).
- Widgets: quando estão tapados por outra janela ou há um programa em ecrã inteiro, não desenham, não leem dados e quase não acordam (menos consumo).
- Baterias: os dispositivos ficam juntos por tipo (ratos, teclados, fones, comandos…) e, dentro de cada tipo, por ordem alfabética.
- Baterias: o tempo que falta até descarregar também fica guardado (recalcula de 10 em 10 minutos, desce sozinho entre cálculos) e aprende ao longo dos ciclos, gastando menos recursos.
- Baterias: o tempo de carga aprende ao longo das recargas: o ritmo de cada carga entra na média das anteriores, por isso fica cada vez mais certo.
- Baterias: o tempo até aos 100 % fica guardado e só é recalculado de 5 em 5 minutos (entre cálculos vai descendo sozinho e as mudanças são suavizadas).
- Baterias: o tempo até aos 100 % aparece mais cedo (mede-se a partir do primeiro degrau da carga) e uma leitura falhada já não o apaga.
- Baterias: o aviso «a carregar» já não desaparece por uns segundos quando uma leitura do rato falha.
- Widgets: os anéis deslizam até ao valor novo com um movimento mais suave e ao ritmo do tempo real (mantém as 25 imagens por segundo, sem gastar mais).
- Baterias: enquanto o tempo até aos 100 % ainda não se sabe (os primeiros minutos da carga), aparece «a calcular».
- Letras: a passagem de uma linha para a seguinte é mais lenta e suave, com as linhas a arrancar em cascata.
- Letras: uma frase maior do que a janela mantém o tamanho e desce aos poucos, ao ritmo da música, para mostrar o que falta.
- Letras: a posição da música é lida com a hora exacta e sem arredondar, para a letra ficar sincronizada com o que se ouve.
- Baterias: com mais de 4 dispositivos, as linhas ficam equilibradas (5 = 3+2) em vez de um anel sozinho.
- Baterias: um dispositivo a carregar mostra quanto falta até aos 100 % («cheia em 1h20»), pelo ritmo da carga.
- Música: clicar na barra do tempo (no widget normal e no de letras) salta para esse ponto da música ou do vídeo; o de letras mostra também o programa que está a tocar.
- Widgets mais fluidos: aparecem a crescer um pouco e a ganhar opacidade, e os anéis deslizam até ao valor novo em vez de saltarem.
- Widget «Música com letras»: a capa desfocada como fundo, a capa pequena, os botões e a barra do tempo; mostra as letras em tempo com a música (opcional, desligado por defeito: procura-as em lrclib.net ou lê ficheiros .lrc do PC).
- Widgets: o desfoque do que está por trás já segue os cantos redondos (antes via-se um retângulo escuro por trás de cada widget).
- Relógio de ponteiros: pequeno com um relógio, médio com quatro cidades (hora, «Hoje/Amanhã» e a diferença de horas); a face é clara de dia e escura de noite.
- Som: quando o Windows falha uma leitura da lista de dispositivos, o NEXUS tenta outra vez e mantém a última lista boa.
- Stream Deck: se o dispositivo de som estiver desligado, a tecla mostra o nome dele e «desligado» em vez de «não encontrado».
- Stream Deck: as teclas de saída de som encontram o dispositivo mais depressa e seguem-no se o Windows lhe mudar o id.
- Baterias: bateria fraca (20 % ou menos) a vermelho de alerta, também nos dispositivos desligados; a carregar, o anel fica verde com um raio.

## v2.8.3
[⬇ zip completo](versoes/v2.8.3/NEXUS-Monitor-v2.8.3.zip?raw=1) · [atualização](versoes/v2.8.3/NEXUS-Monitor-v2.8.3-update.zip?raw=1)

- Instalador novo: um só ecrã com tudo já escolhido, Enter instala (um número muda uma opção), com o aspeto novo a preto e branco.
- Widgets: quando um cresce, os de baixo descem na mesma coluna em vez de saltarem para o lado; o de baterias mantém o tamanho mesmo sem dispositivos.
- Widgets: quando o de cima volta a encolher (ou o escondes), os que tinham descido sobem outra vez; as baterias mostram o ícone do aparelho dentro do anel em vez do nome cortado.
- Baterias: clica com o botão direito no widget, Mudar ícone, para escolher o ícone de um aparelho se o NEXUS o adivinhar mal.
- Baterias: o nome curto do aparelho volta a aparecer por baixo, inteiro e sem reticências (sem a marca).
- Widgets: mais pormenores a vermelho, como no iPhone: o dia da semana no relógio, os títulos dos widgets e a letra do dia de hoje no calendário.
- Baterias: aparecem também os aparelhos sem fios desligados (com a última bateria, mais apagados), só os sem fios; com mais de quatro, o widget ganha mais uma linha de anéis. Ficam agrupados por tipo: ratos juntos, auscultadores juntos, e assim por diante.
- Nova (experimental): vidro líquido nos widgets, com aro de luz e brilho suave nas bordas, como no iPhone. Funciona com qualquer papel de parede, também animado. Está desligado: liga-o em Opções, nos widgets.
- Música: o widget já não pisca para "nada a tocar" quando o Windows perde a sessão por um instante.
- Música: barra do tempo ao estilo do iPhone (tempo decorrido e tempo que falta); um título comprido corre devagar e em contínuo; tocar e pausar responde logo.
- Widgets: ao usar «Mostrar o ambiente de trabalho» os widgets continuam à vista.
- Calendário: linhas mais juntas, número e círculo de hoje alinhados; o Sistema com anéis contínuos e alinhados, e a hora com os dois pontos centrados. Stream Deck: animações mais fluidas, com pouco CPU.
- Instalador e update mais rápidos: o programa é criado em paralelo com o resto (fechar o NEXUS, copiar, downloads, Stream Deck) e os atalhos fazem-se de uma vez.
- Widgets novos: atalhos (limpar memória, modo jogo, mudar o plano de energia e ligar o overlay com um clique) e calendário do mês com os feriados de Portugal e o próximo feriado.
- Widgets novos: temperaturas, o que está a gastar e som (mudar a saída, microfone e som mudo com um clique). Cada widget tem tamanho pequeno, médio ou grande (botão direito em cima dele), o Sistema mostra o consumo do processador e da placa, a Rede mostra todos os discos e a capa da música aparece.
- Widgets: medem-se em ícones do ambiente de trabalho e encaixam na grelha deles (nunca ficam uns em cima dos outros), letra parecida com a do iPhone (Inter) e personalização só para eles: números, cor da letra, destaque, vidro mais ou menos tapado, cantos e relógio com segundos ou de 12 horas.
- Widgets no ambiente de trabalho (Opções → Aparência): relógio, sistema, música com botões, baterias e rede com discos. Quatro aspetos (como os cartões, vidro líquido, vidro escuro e sem fundo, 100% transparente), tamanho à escolha e posição fixa. Tapados por janelas ou jogos não gastam nada.
- Estilos novos: Vidro líquido e Vidro líquido escuro, com painéis de vidro por cima do teu papel de parede (lido só do PC).
- Stream Deck: a tecla «bateria mais fraca» ignora os dispositivos desligados, a dormir ou os auriculares no estojo, e a lista de dispositivos só mostra os que estão ligados.

## v2.8.1
[⬇ zip completo](versoes/v2.8.1/NEXUS-Monitor-v2.8.1.zip?raw=1) · [atualização](versoes/v2.8.1/NEXUS-Monitor-v2.8.1-update.zip?raw=1)

- Procurar foto na internet mostra várias fotos para escolheres (as deste modelo e dos sites oficiais primeiro). Stream Deck: as teclas de bateria já não se esquecem do dispositivo depois de atualizar o NEXUS.
- Fotos: a busca também usa o DuckDuckGo quando o Bing não dá nada, a tua foto ou a encontrada já se tira sempre, e os dispositivos que já têm foto deixam de mostrar os botões. No Editar painel os cartões já não saltam a cada segundo enquanto rolas.
- Rolar a página já não dá saltos para trás a editar o painel, numa vista tua ou em Dispositivos. A procura de fotos confirma que a imagem é mesmo do modelo (nada de um rato no lugar dos auriculares).
- Editar painel: cada cartão principal tem versões com menos ou mais informação (botão − = +). A Rede em Menos fica só com a descida e a subida; em Mais mostra os totais, o adaptador e um gráfico maior.
- Editar painel: ao esconder um cartão, ele desliza para o fim e os outros fecham o espaço. Os cartões ficam arrumados sem buracos a meio, e podes largar um cartão num espaço vazio: fica nessa coluna.
- Dispositivos sem foto no SignalRGB: botão «Procurar foto na internet» (só quando carregas: pesquisa o nome primeiro nos sites oficiais da marca, guarda uma foto sem fundo no PC e pára) ou uma foto tua.
- Stream Deck: a tecla de mudar o som deixou de falhar quando o Windows demora (auscultadores a acordar). Confirma a troca, faz uma de cada vez e não falha se já estiver nesse dispositivo. A bateria dos auriculares com estojo tem o texto maior.
- 30 fundos novos em Aparência → Fundo: 18 fixos (matriz de LED, papel milimétrico, grão, topográfico, céu…) e 12 animados (céu a cintilar, radar, chuva de pontos, equalizador…). Ficam na cor do tema; os animados param com a janela escondida, durante um jogo e com Animações desligadas.
- Fotos reais dos dispositivos, sem fundo (opção em Dispositivos, desligada por defeito): o endereço vem dos plugins do SignalRGB no PC e cada foto é descarregada uma vez e guardada no PC.
- Tema novo por defeito: preto, branco e cinzento, com vermelho só no que precisa de atenção. Os quatro cartões principais ficam todos da mesma cor, lisos e sem brilho. As cores antigas continuam no tema Ciano.
- Ícones desenhados em vez de emojis em todo o NEXUS (menu, botões e avisos).
- Mais animação: os cartões entram em cascata ao abrir a página, deslizam para o sítio novo quando mudas de vista e o cartão que aquece faz um aviso. Desliga-se em Opções → Aparência → Animações.
- Cartões opcionais no Painel (mostram-se em Editar painel): baterias dos dispositivos, música a tocar com botões, o que limita os FPS, tempo por imagem e espaço nos discos.
- Bateria: o tempo que falta conta só o tempo em que o dispositivo está ligado e vai descendo com o uso (antes saía muito exagerado). Na Stream Deck aparece em letra grande.
- Tutorial atualizado: vistas e cartões opcionais, e a pesquisa em todo o NEXUS.
- Editar painel: cada cartão tem Menos, Normal e Mais informação (na Rede, Menos mostra só a descida e a subida e Mais mostra o gráfico maior, os totais e os detalhes do adaptador).
- Editar painel: ao esconder um cartão, ele desliza para o fim e os outros fecham o espaço, em vez de ficar um buraco a meio.
- Dispositivos: podes pôr uma foto tua nos modelos que não têm foto (fica só no PC e o fundo liso sai sozinho).
- Stream Deck: a troca de som já não fica presa nem dá falha quando o Windows demora, e a tecla de bateria lembra-se do dispositivo e da última bateria mesmo quando ele desaparece da lista.
- Versões beta (Opções → Atualizações → Receber versões beta): recebe as novidades antes de toda a gente, se quiseres. Desligado, só recebes as versões finais.
- Stream Deck: teclas de bateria, de som e de música redesenhadas, com letras grandes. A bateria mostra-se como uma pilha com a % em grande; o nome do dispositivo de som e o título da música aparecem inteiros (em páginas, se forem compridos).
- Auriculares: a bateria de cada lado e do estojo, com teclas na Stream Deck (uma geral e uma por lado). AirPods e Beats também, se ligares a opção em Dispositivos (só ouve o sinal Bluetooth que eles já emitem; nada sai do PC).
- Painel à tua maneira: em cima dos cartões escolhes a vista (Normal, Jogo, Trabalho, Stream ou uma tua). Em «Editar painel» arrastas os cartões, escondes os que não usas e escolhes a vista que abre sozinha quando começas um jogo.
- Stream Deck: estilos novos para as teclas (ponteiro, líquido, medidor de som, osciloscópio e gráfico gigante por várias teclas), números a rolar e carrossel, em que uma tecla mostra até 4 sensores.
- Stream Deck: teclas novas para o 1% low e o FPS mínimo, um contador, o símbolo vivo do NEXUS, a capa do jogo com as horas jogadas, fechar o jogo que congelou e o limite de FPS, sem o RivaTuner nas placas NVIDIA.
- Pesquisa em todo o NEXUS: carrega em Ctrl+K (ou /) em qualquer página, ou em Procurar na barra lateral, e escreve o que queres fazer, como «menos lag», «PC lento» ou «microfone baixo». Leva-te direto à caixa ou à definição certa, mesmo noutra página, e aceita erros de escrita. Corre só no browser: nada sai do PC.
- Mudar de tema e de página ficou mais fluido: cada página abre já com as tuas cores e o teu estilo, mudar de página tem um fundido curto com a barra lateral parada, e trocar de tema faz um fundido em vez de um salto.

## v2.8.0
[⬇ zip completo](versoes/v2.8.0/NEXUS-Monitor-v2.8.0.zip?raw=1) · [atualização](versoes/v2.8.0/NEXUS-Monitor-v2.8.0-update.zip?raw=1)

- Novo aspeto: os cartões principais passam a blocos de cor sólida (com os anéis de traços e os números em pontos), os outros são de vidro com uma quadrícula fina, e o fundo tem uma grelha de pontos. Em todas as páginas.
- Símbolo novo do NEXUS: um N feito de quatro barras, animado. No ícone junto ao relógio e na barra lateral, as barras do meio sobem e descem com o uso do processador e da placa gráfica.
- Stream Deck redesenhada: números em pontos maiores e fáceis de ler nas teclas pequenas, gráfico em colunas de pontos, anel de traços, estilo novo Bloco (a tecla inteira na cor do sensor) e um painel de definições novo.
- Stream Deck: botão novo para mudar o som do PC para um dispositivo à tua escolha (auscultadores, colunas ou microfone). A tecla mostra qual está em uso.
- Estilo novo Instrumento (passa a ser o aspeto do NEXUS; os outros continuam em Opções → Aparência). Números principais num visor de pontos, anéis feitos de traços, núcleos em barras de cápsula onde só o mais ocupado tem cor, títulos sem maiúsculas a gritar, cartões calmos com bordas finas e sem brilho.
- Temas redesenhados: todas as paletas foram refeitas de raiz com cores calculadas para terem o mesmo contraste em todos os temas, menos néon, texto mais legível e cores de aviso que se distinguem bem do destaque.
- Menu do ícone junto ao relógio redesenhado: CPU, RAM e GPU com barras, interruptores em vez de caixas de visto, cada tema mostra as suas cores e cantos redondos no Windows 11. O painel que aparece ao passar o rato tem o mesmo aspeto.
- Ficheiros entre o telemóvel e o PC (Opções → Telemóvel e remoto): pela página do NEXUS no telemóvel (cartão FICHEIROS) e pela app LocalSend (grátis, Android e iPhone), sempre dentro da rede de casa. Envia e recebe ficheiros e mensagens; cada telemóvel ou envio é aceite no PC.
- Atualizar programas (Deep Scan → Programas): procura versões novas dos programas instalados com o winget do Windows e atualiza um, os escolhidos ou todos, sem janelas. Só se liga à internet quando carregas no botão; dá para desligar a telemetria do winget.
- Mais auscultadores com bateria: Razer BlackShark V2 HyperSpeed, Razer Kraken V4 e Sony INZONE H5.
- Modo de jogo do som (em Auscultadores e microfone): o Windows passa a misturar o som em blocos mais pequenos, com menos atraso (ex.: 10 ms → 2,7 ms), em qualquer auscultador cujo driver o permita.
- Mais marcas com bateria (protocolos do projeto open source Halo Battery): HyperX Cloud II Wireless, Cloud Flight, Cloud Alpha Wireless, Cloud Alpha 2, Cloud III S, Cloud Core; ratos MSI sem fios (VERSA, Clutch GM31/GM41, STRIKE PRO); Logitech G435; Glorious Model O/D Wireless; Rapoo VT7/VT9/V700.
- Mais leve: os dispositivos que só têm bateria são lidos de 15 em 15 a 30 em 30 segundos em vez de a cada 4, e a procura de dispositivos lê cada um só uma vez.
- HyperX Cloud III Wireless e Cloud II Core Wireless: o recetor deixa de aparecer como "compatibilidade geral"; mostra a bateria, se está a carregar e, com os auscultadores desligados, aparece como desligado.
- Som 3D nos auscultadores (em Auscultadores e microfone): Windows Sonic, grátis e já incluído no Windows, ou Dolby Atmos / DTS se estiverem instalados, com um clique.
- Razer Hammerhead V3 X HyperSpeed: os auriculares aparecem em Dispositivos com a bateria de cada um (esquerdo e direito), se estão ligados ou no estojo, e o aviso de bateria fraca.
- Todos os ratos, de qualquer marca: velocidade do ponteiro, linhas da roda e velocidade do duplo clique diretamente no cartão do rato, mais atalhos para medir a taxa real e testar o duplo clique.
- Compatibilidade geral: estava desligada por um erro (uma marca repetida na lista); os ratos e auscultadores Logitech/Razer que o módulo da marca não encontra também passam a aparecer, e os auscultadores reconhecem-se pelo nome.
- Compatibilidade geral: os ratos com fio (como os da MSI) já não aparecem como "Recetor sem fios"; o nome passa a vir do próprio dispositivo USB quando falta.
- O equalizador já não falha com "(403) Proibido" em algumas redes: o motor tenta vários servidores e, se nenhum der, usa o ficheiro que descarregaste para as Transferências.

## v2.6.1
[⬇ zip completo](versoes/v2.6.1/NEXUS-Monitor-v2.6.1.zip?raw=1) · [atualização](versoes/v2.6.1/NEXUS-Monitor-v2.6.1-update.zip?raw=1)

- Compatibilidade geral: ratos, teclados, comandos e auscultadores de qualquer marca passam a aparecer em Dispositivos, com a bateria quando o próprio dispositivo ou o Windows a dizem (inclui auscultadores e auriculares Bluetooth).
- Analisar o microfone: grava 8 s, mede o nível da voz, o ruído de fundo, o zumbido elétrico e o eco, e acerta o ganho sozinho. Depois ouves a mesma gravação com e sem a melhoria.
- Portão de ruído e compressor no microfone (plugins gratuitos ReaPlugs, só descarregados se quiseres). Aviso de qualidade do micro baixa (ex. 16 kHz) com mudança para 48 kHz, e aviso quando o Discord, o NVIDIA Broadcast ou outros também estão a tratar a voz.
- Melhorar o microfone: modos Voz clara, Voz de rádio, Menos ruído e Menos "s" a chiar, ganho do micro e teste de gravar 5 s e ouvir. Usa o mesmo motor do equalizador, no Discord, nos jogos e em tudo.
- Equalizador: modos novos Clareza do som (voz e detalhe mais nítidos, menos som abafado) e Bass boost (graves fortes), e Música afinada. Com auscultadores reconhecidos, também em versão corrigida.
- Equalizador redesenhado: gráfico grande onde arrastas os pontos, barras novas, ajustes com pré-visualização, os teus próprios ajustes guardados, comparação A/B (ouvir sem equalizador enquanto carregas) e modo paramétrico com arrastar, roda do rato e duplo clique.

## v2.6.0
[⬇ zip completo](versoes/v2.6.0/NEXUS-Monitor-v2.6.0.zip?raw=1) · [atualização](versoes/v2.6.0/NEXUS-Monitor-v2.6.0-update.zip?raw=1)

- Galeria no telemóvel: vê os clipes (com avanço) e descarrega capturas e vídeos pela rede de casa, se ligares a opção no PC.
- Rede de casa (menu novo): quem está ligado ao teu router, aviso de dispositivo novo, portas que o router abriu para a internet, aviso se o router mudar (possível ataque) e cabo de rede lento. Só fala com a rede de casa, nunca com a internet.
- Galeria (menu novo): as capturas e clipes da Steam, Xbox Game Bar, NVIDIA, AMD, Medal, OBS e Win+PrtSc num só sítio, por jogo.
- Microfone: atalho em qualquer programa, falar só enquanto carregas numa tecla, silenciar todos os micros e aviso no ecrã enquanto está silenciado.
- Telemóvel como rato e teclado do PC (trackpad, escrever, setas, Alt+Tab), no cartão de controlo do PC.
- Conquistas têm o seu próprio menu e desbloqueiam temas de cores e estilos (o estilo Windows 98 só sai com uma conquista). Quem já usava um destes continua com ele.
- Comandos Xbox e PlayStation (DualSense e DualShock 4): bateria no NEXUS, na Stream Deck e no telemóvel.
- Quanto tempo falta de bateria em ratos, teclados, auscultadores e comandos, pelo ritmo a que desce.
- Estatísticas do rato e do teclado (teclas, cliques, metros de rato, mapa das teclas e ações por minuto em cada jogo) e conquistas que desbloqueiam temas novos.
- Saúde do PC: aviso de pó (o PC aquece mais do que há uns meses com a mesma carga), fugas de memória, programas a trabalhar com o PC parado (mineradores escondidos) e quem usou a câmara e o microfone.
- Rede: internet de cada programa por mês, portas abertas com aviso de programa novo, VPN ou proxy esquecidos e aviso quando o ficheiro hosts muda.
- Arranque escalonado: os programas do arranque abrem um de cada vez, depois de o PC acalmar.
- Aviso quando um jogo da Steam ou da Epic acaba de atualizar, e dispositivos USB 3 ligados numa porta USB 2.
- Tudo isto fica no PC: nada é enviado para a internet.

## v2.5.4
[⬇ zip completo](versoes/v2.5.4/NEXUS-Monitor-v2.5.4.zip?raw=1) · [atualização](versoes/v2.5.4/NEXUS-Monitor-v2.5.4-update.zip?raw=1)

- Corrigido o erro «A porta 8765 já está a ser usada» que aparecia às vezes ao abrir: os programas lançados pelo NEXUS ficavam com a porta presa.
- Definições: os separadores Atualizações, Integrações, Cópia de segurança e Sobre apareciam vazios. Corrigido.
- A barra «Está tudo bem» deixou de aparecer: a barra do topo só surge quando há algum aviso.

## v2.5.3
[⬇ zip completo](versoes/v2.5.3/NEXUS-Monitor-v2.5.3.zip?raw=1) · [atualização](versoes/v2.5.3/NEXUS-Monitor-v2.5.3-update.zip?raw=1)

- Revisão completa do código: corrigidos 35 problemas, entre eles o «Ensinar ao NEXUS» que nunca mostrava os valores depois de gravar (as receitas antigas são recuperadas), comandos do Windows sem tempo limite que podiam deixar páginas penduradas, o Discord sem resposta a esgotar o NEXUS e o início de um jogo tratado duas vezes.
- Mais leve: os atalhos do teclado já não acrescentam atraso a cada tecla, a página Otimizar abre mais depressa e os sensores e a deteção de jogo gastam menos processador e escrevem menos no disco.
- NOVA INTERFACE: um menu à esquerda com tudo arrumado por assunto (Painel, Jogos, Otimizar, Dispositivos, Hardware, Discos, Rede, Saúde do PC e Definições), com um título e uma frase a explicar cada secção.
- Definições reorganizadas por assunto num painel grande: Geral, Aparência, Avisos e limites, Atualizações, Privacidade, Telemóvel e remoto, Integrações, Cópia de segurança e Sobre.
- Dispositivos arrumados por tipo (ratos, teclados, auscultadores) e guardados mesmo depois de reiniciar: os desligados aparecem à parte com a última bateria e saem sozinhos ao fim de 7 dias sem aparecer (ou quando os removes).
- Stream Deck: um dispositivo desligado mostra a última bateria conhecida, a cinzento. Corrigido: o plugin não se instalava desde a 2.5.1 (erro ao compilar).
- Tutorial novo: passa pelas páginas (Monitor, Performance e Deep Scan), abre cada separador e mostra as funções principais com dicas, incluindo o que é a Rota para jogos.
- Cada caixa diz logo, numa frase, o que é e o que faz (a explicação completa continua no ⓘ). Os títulos ficaram todos iguais, sem ícones só nalguns.
- Primeiros socorros: cada passo tem "ir" para a caixa certa, e há guias novos (jogo que não abre por causa do anti-cheat, dispositivos que não aparecem, equalizador, NEXUS que fechou, plugin da Stream Deck).
- Corrigido: o assistente de configuração nunca aparecia sozinho depois do tutorial; as definições já não se perdem se o PC desligar a meio de gravar; links para outro separador na mesma página já funcionam.
- Ensinar ao NEXUS: percebe sozinho o que é cada leitura. Dizes o que queres ensinar (bateria, a carregar, DPI ou outra coisa), ele lê o dispositivo várias vezes, ignora o que muda sozinho e sugere o mais provável com a explicação e a confiança. A bateria também se reconhece pela tensão (mV).
- Testar o monitor a partir do telemóvel faz o teste no monitor do PC (o telemóvel serve de comando para passar de ecrã); antes testava o ecrã do telemóvel.
- O plugin da Stream Deck atualiza-se sempre sozinho junto com o NEXUS (sem perguntar e sem ter de correr o instalador do plugin).
- Dispositivos aparecem muito mais depressa: são lidos todos ao mesmo tempo e cada um aparece logo que responde.
- Jogos: o NEXUS deixou de pôr em pausa o OneDrive, Dropbox, Google Drive e iCloud Drive (com a pasta Documentos na nuvem, os jogos travavam ou nem abriam), não fala com o rato e o teclado durante o jogo e o gancho do rato só se liga quando é mesmo preciso.
- Teste de estabilidade com força Normal, Forte e Extremo, e duração até 60 minutos.
- Boost de jogo: nunca mexe no jogo nem no anti-cheat dele (com anti-cheat aberto já não limpa a RAM nem muda a prioridade do jogo: davam erro ao abrir e imagem estragada).
- As ventoinhas da placa gráfica a parar em repouso (modo 0 RPM) já não dão o aviso de ventoinha parada.
- Stream Deck: a tecla de bateria só lista dispositivos com bateria e atualiza mais depressa.
- Corrigido: logo a seguir a atualizar podia aparecer uma barra verde vazia no início.
- Jogos com anti-cheat: o NEXUS nunca abre o jogo para ler a memória dele (só pergunta o caminho do ficheiro, como o Gestor de Tarefas). Antes, o tempo de ecrã e o arranque do jogo faziam isso e alguns anti-cheats davam erro ou fechavam o jogo.
- Teclado mais rápido nos jogos: os atalhos, o Snap Tap e o modo jogo já não esperam pelo ficheiro de definições a cada tecla (podia dar pequenos atrasos). O Snap Tap desliga-se sozinho em jogos com anti-cheat.
- Equalizador: mexer numa banda ou filtro liga-o logo (antes ficava desligado e parecia não fazer nada) e funciona nos dispositivos com drivers modernos do Windows 11 (listas de efeitos compostas). Se não funcionava, carrega outra vez em preparar.
- Atualização automática: se não conseguir instalar já não fica "a instalar" para sempre (deixa o zip nas Transferências) e a limpeza do arranque já não apaga a pasta de uma atualização a decorrer.
- Plugin da Stream Deck: o instalador funciona também a partir do zip de atualização e confere que o plugin copiado é mesmo o novo (tenta 3 vezes se a Stream Deck ainda o tiver aberto).
- Estabilidade: um erro inesperado já não fecha o NEXUS sem explicação (fica registado em nexus_crash.txt); o ping, o plugin da Stream Deck e o teste de estabilidade já não morrem com um erro.
- Auscultadores: corrigida a leitura que podia escrever em memória errada (fechos do NEXUS ao acaso).
- Segurança: um site aberto no browser já não consegue falar com o NEXUS a fingir outro endereço (DNS rebinding), e o que outros PCs da rede mandam é verificado antes de aparecer.
- Dispositivos ensinados ao NEXUS: só se leem os dados das receitas (antes lia tudo a cada poucos segundos) e corrigido um caso em que os valores ensinados nunca apareciam.
- Segurança: remover um driver antigo já não deixa juntar opções escondidas ao comando do Windows (uma aspa no nome do dispositivo bastava).

## v2.5.2
[⬇ zip completo](versoes/v2.5.2/NEXUS-Monitor-v2.5.2.zip?raw=1) · [atualização](versoes/v2.5.2/NEXUS-Monitor-v2.5.2-update.zip?raw=1)

- Atualizações automáticas: usa sempre o pacote completo (funciona venha de que versão vier), pode instalar sozinho (nunca durante um jogo) e apaga o que descarregou. Botão para a página no GitHub.
- Avisos ignorados: deixam de contar quando o problema passa (ex.: a RAM volta ao normal) e o indicador ficou discreto.

## v2.5.1
[⬇ zip completo](versoes/v2.5.1/NEXUS-Monitor-v2.5.1.zip?raw=1) · [atualização](versoes/v2.5.1/NEXUS-Monitor-v2.5.1-update.zip?raw=1)

- Stream Deck: as teclas de bateria mostram o nome do dispositivo (ex.: VIPER, G502 X, CLOUD III).
- Corrigido: a lista do "Ensina-o ao NEXUS" não mostrava os dispositivos. Os HyperX Cloud III Wireless mostram o tempo até desligarem.

## v2.5
[⬇ zip completo](versoes/v2.5/NEXUS-Monitor-v2.5.zip?raw=1) · [atualização](versoes/v2.5/NEXUS-Monitor-v2.5-update.zip?raw=1)

- NOVO SEPARADOR CONTROLOS (Performance): ratos, teclados e auscultadores Razer e Logitech sem o Synapse nem o G HUB. DPI, níveis de DPI, taxa de envio (até 8000 Hz), bateria, tempo até adormecer, roda dos MX, teclas F e "ouvir a minha voz". Só aparece o que o teu dispositivo tem, com um desenho parecido com ele.
- DPI e taxa de envio por jogo: mudam sozinhos quando o jogo abre e voltam quando fecha.
- Macros: grava teclas e cliques e repete-os uma vez, várias vezes, enquanto seguras ou liga/desliga.
- Atalhos à tua escolha, também com os botões laterais do rato e só num jogo ou só num teclado/rato: macro, clique rápido (turbo), DPI seguinte/anterior, DPI de precisão, microfone, música, painel pequeno, medir FPS, abrir um programa, escrever um texto.
- Nos jogos com anti-cheat as macros e o turbo ficam desligados (podiam dar ban), a não ser que autorizes.
- Auscultadores e microfone de qualquer marca: escolher o dispositivo, volume e silenciar.
- Equalizador para todo o som do PC, preparado pelo NEXUS num clique (sem janelas, programas extra nem reiniciar): modo simples de 10 bandas ou avançado com filtros, curva desenhada, ajustes prontos e, para mais de 60 auscultadores conhecidos, correção do som feita para eles (AutoEq).
- Testes: taxa real do rato, duplo clique (botões a estragar-se) e teclas (teclado no ecrã).
- Aviso de bateria fraca do rato, teclado e auscultadores.
- Bateria dos auscultadores HyperX Cloud III Wireless (descoberta pelo NEXUS, sem precisar do NGENUITY).
- Modo jogo e Snap Tap: esconde a tecla Windows, Alt+Tab e Alt+F4 enquanto jogas (e liga o modo jogo dos teclados Razer); Snap Tap em qualquer teclado (desliga-se sozinho no CS2).
- Bateria do Razer Viper Ultimate (o recetor só respondia ao pedido longo).
- Bateria de auscultadores SteelSeries (Arctis e Nova), Corsair (Void, HS) e HyperX (Cloud Alpha, Cloud II, Cloud Flight). Modo descobrir: ensina ao NEXUS um dispositivo que ele não conhece.
- Cores do papel de parede corrigidas: usa as cores reais da imagem e já não voltam ao tema anterior ao recarregar.
- Rato sem fios a dormir: o NEXUS mostra "a dormir" e guarda os últimos valores em vez de dar erro.
- Stream Deck: nova tecla de Bateria; a Estatística do PC volta a mostrar todos os sensores.
- Stream Deck: bateria dos dispositivos, DPI (carregar troca de nível), microfone e uma tecla para cada macro.
- Os avisos do estado do PC (ex.: disco que pode falhar) podem ser ignorados: os dos discos até mudarem, os outros durante 1 hora.
- Teclas e botões: clica numa tecla do teclado desenhado (ou num botão do rato) para a trocar por outra, desligar, pôr turbo, uma macro, DPI, música…
- Histórico: o gráfico mostra o período escolhido inteiro e a escala ajusta-se aos valores (as linhas já não ficam espalmadas).
- Corrigido: Alt+Shift+N e Alt+Shift+M também ligavam/desligavam o overlay.

## v2.4.3
[⬇ zip completo](versoes/v2.4.3/NEXUS-Monitor-v2.4.3.zip?raw=1) · [atualização](versoes/v2.4.3/NEXUS-Monitor-v2.4.3-update.zip?raw=1)

- A rota para jogos ficou mais segura: se fechares o jogo enquanto ela ainda está a ligar, desliga-se na mesma, e um teste nunca desliga a rota de um jogo que esteja a usá-la.
- Performance e Deep Scan: cartões que podiam ficar em branco quando o Windows não devolvia dados (tempo de ecrã, atraso do clique, teste da RAM, o que impede o PC de dormir, limpeza, velocidade do disco).
- Painéis do 2.º monitor e pequeno: já não mostram o aviso de versão nova.
- Estilos Clássico e Blocos: a temperatura dos núcleos já não sai do cartão no telemóvel.
- Traduções em falta.

## v2.4.2
[⬇ zip completo](versoes/v2.4.2/NEXUS-Monitor-v2.4.2.zip?raw=1) · [atualização](versoes/v2.4.2/NEXUS-Monitor-v2.4.2-update.zip?raw=1)

- Corrigido: o painel pequeno aparecia todo espremido (cartões estreitos e sem valores).
- O painel no 2.º monitor e o painel pequeno fecham com Esc ou com o ✕ no canto.

## v2.4.1
[⬇ zip completo](versoes/v2.4.1/NEXUS-Monitor-v2.4.1.zip?raw=1) · [atualização](versoes/v2.4.1/NEXUS-Monitor-v2.4.1-update.zip?raw=1)

- Corrigido: o botão 2.º MONITOR (e o PAINEL PEQUENO) abria uma página com "404" em vez do painel.

## v2.4
[⬇ zip completo](versoes/v2.4/NEXUS-Monitor-v2.4.zip?raw=1) · [atualização](versoes/v2.4/NEXUS-Monitor-v2.4-update.zip?raw=1)

- TEMAS NOVOS: 17 esquemas de cores (Vampiro, Nórdico, Oceano, Sakura, Papel antigo, Clássico 98, Alto contraste...) e 7 estilos que mudam o aspeto de todas as páginas: Néon, Simples, Terminal antigo, Clássico, Vidro, Blocos e Elegante. Combinações prontas com um clique e ajustes de letra, cantos, fundo, tamanho e animações (Opções → Aparência).
- OS MEUS TEMAS: guarda o teu aspeto com um nome e partilha-o num ficheiro. Quem o importar fica igual a ti. Nada vai para a internet.
- A rota para jogos nunca muda a meio de uma partida (isso desligava-te do servidor): liga-se logo que abres o jogo, para os servidores que ele já usou.
- ROTA PARA JOGOS (opcional, tipo ExitLag): em Performance → Rede, um botão liga tudo. O NEXUS instala o Cloudflare WARP, descobre o servidor de cada jogo, mede as duas rotas e só usa a da Cloudflare se for mais rápida, só para esse jogo. Pede autorização antes e mostra "ROTA CLOUDFLARE" no topo e no overlay enquanto está ativa.
- ONDE ESTÁ O LAG?: segue o caminho até ao servidor do jogo e diz se o atraso está em casa, na operadora ou na distância.
- Stream Deck com ações separadas: Estatística do PC, Música, Botões do NEXUS e Abrir jogo (abre um jogo com uma tecla). Botões novos: Deep Scan e Rota Cloudflare.
- Arranque do PC: cada programa que atrasou o arranque aparece uma vez (com o pior atraso) e tem botões para o tirar do arranque ou desinstalar. As partes do Windows ficam marcadas.
- Cartões que não servem para o teu PC deixam de aparecer: pasta térmica sem sensor de hotspot, Wi-Fi quando estás por cabo, NVIDIA App quando não está instalada, controlo da placa em placas que não são NVIDIA, Steam sem Steam.

## v2.3.1
[⬇ zip completo](versoes/v2.3.1/NEXUS-Monitor-v2.3.1.zip?raw=1) · [atualização](versoes/v2.3.1/NEXUS-Monitor-v2.3.1-update.zip?raw=1)

- Desinstalar a partir do NEXUS: em OPÇÕES → GERAL → DESINSTALAR e no menu do ícone junto ao relógio. Abre o desinstalador, que mostra o que sai e pergunta antes de apagar.
- Os ficheiros do NEXUS passam a ter nomes em inglês: INSTALL NEXUS.bat, UPDATE NEXUS.bat, UNINSTALL NEXUS.bat e INSTALL STREAM DECK ADDON.bat. O texto em português fica em README.pt.txt e CHANGELOG.pt.txt.
- O instalador, o atualizador e o desinstalador falam a língua do Windows (português, inglês, espanhol, francês ou alemão), incluindo as teclas das perguntas.
- Corrigido: a atualização não refazia o plugin da Stream Deck quando não encontrava a app (as teclas novas de música não apareciam). Agora refaz sempre que o plugin está instalado.

## v2.3
[⬇ zip completo](versoes/v2.3/NEXUS-Monitor-v2.3.zip?raw=1) · [atualização](versoes/v2.3/NEXUS-Monitor-v2.3-update.zip?raw=1)

- DEEP SCAN organizado em separadores: Analisar (o mapa e as pastas), Limpar, Saúde e Programas. Tudo o que é discos está lá: vida dos SSD (TB escritos e ritmo por dia), otimizar discos (TRIM/desfragmentar), espaço escondido, poupar o SSD, espaço da Steam e programas esquecidos.
- PERFORMANCE reorganizada: Hardware só com as peças, Sistema com o Windows e os drivers, e um separador novo PROBLEMAS com tudo o que serve quando algo corre mal (primeiros socorros, crashes, testes, reparar, arranque lento, PC que não dorme, zip de suporte).
- NVIDIA App: um botão desliga a app, o overlay, o arranque, o serviço e as tarefas dela (o driver e o Painel de Controlo ficam). "Manter desligada" volta a desligar sempre que o NEXUS abre.
- Jogos: engasgos (soluços) contados por sessão com os minutos piores, tempo de carregamento por disco, fechar programas ao jogar e reabrir no fim, overlays ativos e abrir jogos pelo telemóvel.
- Hardware: fonte de alimentação (chega ou não, com aviso de pico), o que limita o boost, simulador de upgrade, inventário com números de série e garantias, baterias dos periféricos e drivers gráficos antigos.
- Otimizar: menu do botão direito (esconder entradas e menu clássico do Windows 11), tarefas agendadas escondidas e mais serviços dispensáveis.
- Rede: prioridade de rede para o jogo, teste de lag com a rede cheia (bufferbloat), quem está a usar a internet, Wi-Fi (sinal e canal) e partilhar: link só de leitura e copiar as definições de outro PC da casa.
- Sistema: segurança do Windows, versão do Windows e até quando tem suporte, últimas atualizações (desinstalar uma), apps padrão (aviso se mudarem) e avisos novos.
- Início: o meu PC (imagem para partilhar) e antes/depois de mudar peças.
- Avisos novos: ventoinha parada, PC quente parado, fonte no limite, bateria fraca e apps padrão mudadas.
- Stream Deck: teclas de música (com a capa do que está a tocar), seguinte, anterior e volume.
- Painel numa janela: ecrã inteiro no 2.º monitor ou pequeno por cima do jogo (Alt+Shift+N). Cores a partir do papel de parede.
- Mais ferramentas: tempo de ecrã, atraso do clique, pasta térmica da placa (núcleo vs hotspot), teste da RAM, espaço da Steam, o que não deixa o PC dormir, primeiros socorros e zip de suporte anónimo.
- Gráfico de cada sessão de jogo, FPS por euro no simulador de upgrade, aviso de driver gráfico antigo, desinstalar drivers antigos (Sistema) e programas esquecidos (Deep Scan → Programas).
- Processos: clica no nome para saberes o que é e se é seguro fechar. No topo do painel, o estado do PC numa frase.
- Deep Scan: o aviso dos discos agora diz o motivo e o que fazer. Otimizar: cada categoria mostra o ganho estimado. Painel numa janela com Edge, Chrome, Brave ou Vivaldi.
- Botão SIMPLES na Performance: explicações muito simples em cada cartão.
- Corrigido: o plugin da Stream Deck já não fecha por causa de uma tradução repetida, e o instalador apaga o plugin antigo antes de compilar.
- Corrigido no instalador: a janela para escolher a pasta já não abre escondida atrás da consola (e se não abrir, passa a pedir o caminho escrito); a pasta escolhida já não se perde quando o administrador é outra conta do Windows.

## v2.2.2
[⬇ zip completo](versoes/v2.2.2/NEXUS-Monitor-v2.2.2.zip?raw=1) · [atualização](versoes/v2.2.2/NEXUS-Monitor-v2.2.2-update.zip?raw=1)

- Corrigido: o plugin da Stream Deck fechava-se logo ao abrir desde a 2.1 (a Stream Deck acabava por o desativar).
- Procura atualizações sempre que o NEXUS abre e de hora a hora (se a ligação ao GitHub estiver ligada).

## v2.2.1
[⬇ zip completo](versoes/v2.2.1/NEXUS-Monitor-v2.2.1.zip?raw=1) · [atualização](versoes/v2.2.1/NEXUS-Monitor-v2.2.1-update.zip?raw=1)

- Ventoinhas: curvas pela temperatura do CPU ou da GPU, ou valor fixo (modo Completo).
- Ladrões de FPS: quando os FPS caem, o NEXUS vê que programas estavam a gastar o processador.
- Ping em jogo (latência, jitter e perdidos) e o DNS mais rápido com um clique.
- Limpeza automática semanal ou diária, nunca a meio de um jogo.
- BIOS e drivers antigos, com as páginas oficiais.
- Modo streaming (Alt+Shift+P): esconde IPs, nome do PC e pastas.
- O teu PC comparado com outros e FPS esperados.
- Notificações no telemóvel (app ntfy), mesmo fora de casa.
- Overlay com letra, cores, contorno, ping e gráfico de frametime.
- Assistente de configuração e Wake-on-LAN para ligar o PC à distância.
- Performance arrumada em separadores (Início, Jogos, Otimizar, Hardware, Rede, Sistema) e explicações atrás do ⓘ.
- Cenários com um clique (Silencioso, Normal, Máximo e os teus), não incomodar em jogo e limite de FPS automático.
- Teste de estabilidade da placa gráfica, verificações (Hz do monitor, XMP, PCIe), bateria e teste do monitor.
- Crashes explicados, reparar o Windows (SFC/DISM), tempo de arranque e programas como administrador.
- Velocidade dos discos e ficheiros duplicados no Deep Scan; desgaste dos SSD pelo SMART.
- Avisar, suspender ou desligar quando uma transferência acaba, outros PCs da casa e partilhar resultados como imagem.

## v2.1
[⬇ zip completo](versoes/v2.1/NEXUS-Monitor-v2.1.zip?raw=1) · [atualização](versoes/v2.1/NEXUS-Monitor-v2.1-update.zip?raw=1)

- Atualizações pelo GitHub: o NEXUS avisa quando há versão nova e instala-a com um botão, sem o aviso do Windows. Podes desligar nas Opções.
- Histórico de temperaturas e uso: últimas horas ou 7 dias, na página principal.
- Resumo de cada sessão de jogo: tempo, FPS médio, pior 1% e temperaturas máximas.
- Saúde dos discos (SMART) no Deep Scan e versão do driver da placa gráfica na Performance.
- Modo poupança com o PC parado, cópia de segurança das definições, pesquisa nas opções e relatório do PC.
- Gargalo CPU ou GPU e avisos no overlay (temperatura, RAM cheia, quedas de FPS).
- Limite de FPS por jogo (com o RivaTuner) e limite de energia da placa NVIDIA.
- Arranque do Windows: liga e desliga os programas que abrem com o PC.
- Teste de estabilidade do processador e da RAM, com temperatura máxima e erros.
- Telemóvel: ícone no ecrã principal e controlo do PC (música, volume, overlay, suspender, desligar).
- Stream Deck: teclas novas (overlay, medir FPS, limpar RAM, boost, gargalo, tempo de jogo).
- Estado no Discord com o jogo e os FPS (opcional).

## v2.0
[⬇ zip completo](versoes/v2.0/NEXUS-Monitor-v2.0.zip?raw=1) · [atualização](versoes/v2.0/NEXUS-Monitor-v2.0-update.zip?raw=1)

- Perfis por jogo: escolhe overlay, boost e otimizações para cada jogo; ligam-se sozinhos quando o jogo abre e voltam ao fechar.
- Medir os FPS a sério: grava cada frame e compara antes e depois das otimizações (Alt+Shift+M dentro do jogo).
- Updates mais pequenos: o zip de update só traz os ficheiros que mudaram.
- Updates para quem está até 2 versões atrás (o zip de update serve para a 1.8 e para a 1.9).

## v1.9
- Página Performance: mais de 50 otimizações do Windows para jogos (energia, jogos, sistema, rede), adaptadas ao teu PC (portátil ou desktop, Intel ou AMD, NVIDIA, AMD ou Intel), com o ganho estimado e escolha do que aplicar. Tudo pode ser reposto.
- Debloat do Windows: privacidade, anúncios, Copilot, Recall e as apps que vêm com o Windows.
- Overlay em jogo com FPS, CPU, GPU, temperaturas e RAM: escolhes o que aparece e arrastas para onde quiseres. Atalho Alt+Shift+O.
- Boost de jogo: prioridade alta, desempenho máximo e RAM limpa só enquanto jogas.
- Modo simples: só o essencial, sem IPs nem detalhes técnicos.
- O teste de comandos passou para dentro da página Performance.
- Opções arrumadas em separadores, com o tema e o idioma lá dentro.

## v1.8
- Teste de velocidade no cartão REDE: download, upload e latência (em repouso e com carga), com o servidor Cloudflare mais próximo. Só corre quando carregas.
- srgb
- Cores do SignalRGB: o tema segue o efeito em tempo real nas páginas, no menu do ícone e na Stream Deck, com atraso ajustável. O plugin fica só neste PC.
- Cores do SignalRGB: o tema segue o efeito em tempo real nas páginas e no menu do ícone, com atraso ajustável. O plugin fica só neste PC.
- Desinstalador de programas no Deep Scan: vários de uma vez, modo silencioso, remoção forçada e limpeza dos restos (pastas, atalhos, registo, serviços, tarefas e firewall), com cópia do registo.
- Botão de novidades e tutorial guiado (podes voltar a vê-lo nas Opções).
- Página principal mais limpa: os discos passam a estar só no Deep Scan e os sensores ficam todos à vista, em duas colunas.

## v1.7.1
- Instalador: escolher outra pasta voltou a funcionar e há a opção de escrever o caminho à mão.
- O atualizador volta a encontrar sozinho a pasta onde o NEXUS está instalado.
- Opções > Pastas: botões para abrir a pasta das definições e a pasta do NEXUS.

## v1.7
- Instalação a sério: escolhes a pasta e os atalhos, e o NEXUS fica em Definições > Aplicações.
- Página para testar comandos, com vibração nos comandos Xbox, DualShock 4 e DualSense.
- Deep Scan: a Reciclagem e os registos antigos do Windows passam a entrar na limpeza.
- Gráficos mais suaves e alertas do próprio NEXUS por cima dos jogos.
