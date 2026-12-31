# Manual do MGR Drive OS

**Versão 1.1.0** · [English](MANUAL.en.md) · Um projeto [Maniaco Game Room](https://www.maniacogameroom.com.br/)

Este manual tem duas partes: o **Gerenciador** (o programa do computador, seções 2 a 8) e o **menu no console** (seções 9 a 12).

## 1. Antes de começar

- O MGR Drive OS é o menu oficial do **Mega EverDrive Pro** modificado. Ele foi feito sobre o firmware **v26.1206** e testado num cartucho com essa versão: se o seu é mais antigo, atualize-o pelo site da Krikzz antes de instalar.
- **Instale o firmware oficial antes, não depois.** O pacote `.efu` da Krikzz põe o menu original de volta no cartão. Se você o instalou ou reinstalou depois, abra o Gerenciador e grave de novo (seção 8). Não formate o cartão.
- **Cartão novo ou vazio**: não precisa baixar nada. O Gerenciador traz os arquivos da pasta `MEGA` do firmware oficial v26.1206 e cria a pasta inteira na gravação (seção 8).
- Tudo fica no **cartão SD**: o menu é o arquivo `MEGA/megaos.dat` e os dados extras ficam na pasta `MEGA/mgr`. Nada é gravado na memória do cartucho.
- O cartão precisa estar em **FAT32**.
- **Faça uma cópia do cartão** antes da primeira gravação. O Gerenciador também guarda backup de cada arquivo que substitui (seção 8).
- O programa **não traz jogos nem BIOS**. Você usa os seus arquivos.

## 2. O Gerenciador

Baixe o `MGR-Drive-OS-Gerenciador.exe` na página de Releases e abra. Não tem instalação. Na primeira vez o Windows pode mostrar o aviso do SmartScreen, porque o programa não é assinado: clique em "Mais informações" e "Executar assim mesmo".

A coluna da esquerda tem uma página por console (**Mega Drive, Master System, 32X, Sega CD, NES**) e as páginas **Sistema**, **Temas** e **Gravar**. A barra de baixo mostra o que o programa está fazendo e tem o botão **Cancelar** para operações demoradas.

No menu de cima:

- **Arquivo**: ler o cartão, abrir o cartão no Explorer, abrir a pasta de backups, sair.
- **Tema**: a aparência do programa (Noite, Claro, Mega Drive, Tela CRT).
- **Idioma**: português ou inglês, para o programa.
- **Ajuda**: manual, Blog Maniaco Game Room, verificar atualizações (e verificar ao abrir o programa), sobre.

![Página Sistema antes de escolher o cartão](imagens/app-pt/01-sistema-antes-pt.png)

As outras aparências do menu **Tema** (a das outras telas deste manual é a Noite):

![Tema Claro](imagens/app-pt/14-tema-claro-pt.png)

![Tema Mega Drive](imagens/app-pt/14-tema-mega-pt.png)

![Tema Tela CRT](imagens/app-pt/14-tema-tela-pt.png)

**Ajuda > Sobre** mostra a versão do programa e de onde vem cada parte.

![Janela Sobre](imagens/app-pt/20-sobre-pt.png)

## 3. Página Sistema

![Página Sistema com o cartão lido](imagens/app-pt/03-sistema-pt.png)

Nesta tela e em outras deste manual o "cartão" é uma pasta do computador, montada do zero pelo programa para o ensaio; com um cartão de verdade a primeira linha do laudo mostra o formato e o espaço livre.

### Cartão SD

Escolha a letra do cartão na lista (ou **Procurar…** para apontar uma pasta de ensaio no computador) e clique em **Conferir cartão**. O laudo mostra:

- o **formato** e o tamanho do bloco. FAT32 está certo; exFAT e FAT16 recebem aviso; outros formatos são recusados;
- o **espaço livre**;
- o **menu que está no cartão** (MGR Drive OS e a versão, ou o menu oficial);
- as **BIOS do Sega CD**: as três conferidas, ou qual falta;
- quantos **jogos** e **temas** foram lidos.

### MGR Drive OS no cartão

- **Instalar ou atualizar o sistema e o menu**: marcado, a gravação põe no cartão a pasta `MEGA` do firmware oficial v26.1206 (só os arquivos que faltam ou diferem; o que for trocado vai para o backup), o `MEGA/megaos.dat` do MGR Drive OS e a pasta `MEGA/mgr`. Desmarcado, o programa só cuida das capas, fichas, cheats e temas.
- **Cartão sem a pasta `MEGA`**: o laudo avisa e o sistema entra na gravação de qualquer jeito, com os quatro temas do pacote oficial. Você não precisa baixar o pacote da Krikzz.
- **Idioma do menu e das fichas**: português ou inglês. É o idioma com que o cartão sai da gravação; depois dá para trocar no próprio console (Opções > Idioma).

### Banco de capas

As capas não vêm dentro do programa. Elas ficam num **banco de capas**: arquivos `.mgrcapas`, um por console e por estilo, já convertidos para o formato do console.

- **Baixar ou atualizar o banco**: baixa os arquivos e confere cada um pelo SHA-256.
- **Usar uma pasta do computador…**: usa uma pasta sua que já tenha os arquivos `.mgrcapas`.
- **Voltar à pasta padrão**: volta ao banco baixado pelo programa.
- **Região preferida**: quando um jogo tem capa de mais de uma região, qual vem primeiro.

## 4. Páginas dos consoles

![Página Mega Drive, estilo Box](imagens/app-pt/04-md-box-pt.png)

Cada página lista os jogos daquele console que estão no cartão, com nome, região, tamanho, se tem imagem de **Box** e de **Cart**, quantos **cheats** e a pasta.

No alto:

- **Ler o cartão**: lê de novo os jogos do cartão.
- **Adicionar jogos…**: escolhe ROMs no computador; elas entram na lista em verde, com uma seta na coluna da pasta, e vão para o cartão na gravação.
- **Adicionar pasta…**: escolhe uma pasta do computador. O programa lê a pasta e as subpastas e põe na lista todos os jogos daquele console. Arquivos compactados (`.zip`, `.7z`, `.rar`) ficam de fora: o programa não descompacta.
- **Buscar cheats**: procura cheats para os jogos da página que ainda não têm (seção 6).
- **Buscar:** e o filtro (Todos, Sem box, Sem cart, Sem cheats, A copiar, Com problema) reduzem a lista.

### Nome e pasta dos jogos que entram pelo programa

A linha **Jogos que entram pelo programa** fica em cada página e vale só para aquele console. Você pode, por exemplo, usar lista simples no 32X e pastas por região no NES.

- **Pastas como na origem**: com **Adicionar pasta…**, as subpastas do computador são repetidas dentro da pasta do console (`Mega Drive/USA/…`, `Mega Drive/Japan/…`). A parte do caminho que é igual para todos os jogos fica de fora: se você escolher a pasta de cima de uma coleção baixada, a pasta de embrulho dela (`Nome da Coleção (2021)`) não vai para o cartão.
- **Lista simples**: todos os jogos direto na pasta do console.
- **Uma pasta por região**: `USA`, `Europe`, `Japan`, `Brazil` ou `Outros`, pela região que está no nome do arquivo.
- **Limpar os nomes**: tira o que vem entre parênteses e colchetes (região, revisão, idiomas) e põe o artigo na frente. `Addams Family, The (USA).md` vira `The Addams Family.md`. Se dois jogos ficariam com o mesmo nome, o da região preferida (página Sistema) fica com o nome limpo e o outro mantém as marcas.

![Pasta do computador na lista, como na origem](imagens/app-pt/15-md-pasta-pt.png)

![A mesma pasta com nomes limpos e uma pasta por região](imagens/app-pt/16-md-regiao-pt.png)

Mudar uma opção refaz na hora o nome e a pasta dos jogos que ainda estão na fila. Os jogos que **já estão no cartão não são movidos nem renomeados**, porque os saves e os favoritos dependem do nome. A capa, a ficha e os cheats de um jogo da fila são procurados pelo nome original do arquivo.

### O painel da direita: capa e ficha

Selecione um jogo. O painel mostra a capa como o console vai mostrar, e a ficha.

- **Box / Cart**: alterna entre a **caixa** e o **cartucho**. São os dois estilos que o menu do console tem em Opções > Tipo de capa; cada jogo guarda uma imagem para cada estilo.
- Embaixo da imagem o programa diz **de onde ela vem**: do banco, do cartão (a que já estava gravada), sua (enviada por você) ou sem imagem.
- **Escolher outra…**: abre as outras imagens do banco para o mesmo título (outras regiões, outras versões) e deixa procurar por outro nome.
- **Enviar imagem…**: usa uma imagem do seu computador; o programa converte para o formato do console.
- **Tirar imagem**: o jogo fica sem imagem naquele estilo.
- **Voltar ao padrão**: desfaz a sua escolha e volta à imagem que o banco de capas indica para o jogo, mesmo que o cartão já tenha outra gravada.
- **Editar cheats…**: mostra, cria e muda os cheats do jogo (seção 6).
- **Tirar da lista**: tira um jogo que você adicionou e ainda não gravou. O programa **não apaga** jogos que já estão no cartão.

![Página Mega Drive, estilo Cart](imagens/app-pt/04-md-cart-pt.png)

![Escolher outra capa](imagens/app-pt/09-escolher-capa-pt.png)

Regras de qual imagem vale, da mais forte para a mais fraca: a **sua escolha**; a imagem que **já está no cartão**; a **melhor do banco**; sem imagem.

A ficha que já está no cartão é mantida quando o idioma não muda. Jogo novo, jogo sem ficha e jogo que ganhou cheats recebem ficha nova, montada com os dados do banco.

### Master System, 32X e NES

![Página Master System](imagens/app-pt/05-sms-box-pt.png)

![Página 32X](imagens/app-pt/06-32x-box-pt.png)

![Página NES](imagens/app-pt/08-nes-box-pt.png)

As mesmas páginas no estilo Cart:

![Página Master System, estilo Cart](imagens/app-pt/05-sms-cart-pt.png)

![Página 32X, estilo Cart](imagens/app-pt/06-32x-cart-pt.png)

![Página NES, estilo Cart](imagens/app-pt/08-nes-cart-pt.png)

Funcionam como a do Mega Drive. No Master System e no NES não há cheats (o cartucho não aplica).

## 5. Página Sega CD

O Mega EverDrive Pro só abre um jogo de CD com a BIOS da região dele em `MEGA/bios` no cartão. Sem ela o console mostra "BIOS de CD não encontrada". Para nenhum jogo ficar sem, o Gerenciador pede as **três BIOS** (EUA, Europa e Japão) e a página fica travada até elas estarem gravadas e conferidas. Se já havia um arquivo errado na vaga de uma BIOS, ele vai para a pasta de backups antes de ser trocado.

![Página Sega CD pedindo as BIOS](imagens/app-pt/02-sega-cd-bios-pt.png)

1. Clique em **Selecionar os arquivos de BIOS…** e escolha os seus arquivos (pode selecionar os três de uma vez). O programa reconhece cada região (EUA, Europa, Japão) pelo conteúdo, não pelo nome do arquivo, e avisa o que não serve como BIOS de CD.
2. Clique em **Gravar no cartão e conferir**. O programa grava `mcd-us.bin`, `mcd-eu.bin` e `mcd-jp.bin` em `MEGA/bios`, lê de volta e compara. Nenhum outro arquivo do cartão é tocado. Num cartão novo, sem a pasta `MEGA`, o programa cria `MEGA/bios` neste passo; o resto do sistema entra na página Gravar.
3. Com as três conferidas, a lista de jogos aparece.

![Página Sega CD, capa da caixa](imagens/app-pt/07-cd-box-pt.png)

![Página Sega CD, capa do disco](imagens/app-pt/07-cd-cart-pt.png)

No programa os jogos de CD são tratados como CD: **uma linha por jogo**, e o segundo estilo de capa é o **Disco**. No cartão fica como o console espera: uma pasta por jogo, com o `.cue` e o `.bin` dentro.

**Adicionar jogos…** e **Adicionar pasta…** aceitam:

- `.cue` (com os `.bin` ao lado): copiados para uma pasta com o nome do jogo;
- `.chd`: o Mega EverDrive Pro não abre CHD, então o programa converte para **bin + cue** no computador antes de pôr o jogo na lista. Ele avisa quantos jogos vão ser convertidos, pede a pasta do computador onde guardar o resultado (prefira uma fora da pasta da coleção) e mostra na barra o jogo da vez e quantos MB já saíram. Cada jogo leva de segundos a alguns minutos e ocupa o tamanho do CD. Dá para cancelar.

![Aviso antes de converter os jogos em CHD](imagens/app-pt/19-chd-aviso-pt.png)

Jogo de vários discos: os arquivos ficam na mesma pasta, com o mesmo nome e o número no fim (`Night Trap 1.cue`, `Night Trap 2.cue`). Na origem, o programa entende como um jogo só tanto `Jogo (Disc 1)` e `Jogo (Disc 2)` quanto `Jogo 1.cue` e `Jogo 2.cue` dentro da pasta `Jogo`. Os discos `(Disc 1)`, `(Disc 2)` também podem estar cada um na sua pasta.

Coleção com o mesmo jogo duas vezes: se a pasta traz o jogo em `.chd` e também em bin + cue, o `.chd` fica de fora e nada é convertido à toa. Se o mesmo jogo em bin + cue está em duas subpastas, entra o da pasta mais perto do topo. O quadro de mensagens diz quantos ficaram de fora.

## 6. Cheats

**Buscar cheats** baixa os códigos do libretro-database para os jogos de **Mega Drive, 32X e Sega CD** que ainda não têm e prepara o arquivo `MEGA/gamedata/<arquivo do jogo>/cheats.txt` de cada um. A busca **não troca** os `cheats.txt` que já estão no cartão.

Os nomes dos cheats seguem o **idioma do programa** (menu Idioma) na hora da busca: em português, os mais comuns são traduzidos e os outros ficam em inglês, como na fonte; em inglês, todos ficam como na fonte. Se você mudar o idioma antes de gravar, clique em **Buscar cheats** de novo. Para trocar o idioma de um `cheats.txt` que já está no cartão, guarde uma cópia, apague o arquivo, leia o cartão de novo e busque outra vez; os cheats ligados e as edições daquele jogo se perdem.

Numa lista grande são centenas de arquivos pequenos. Se a conexão falhar, o programa tenta de novo sozinho; se cair de vez no meio, os cheats que já vieram ficam na lista e um aviso diz em que jogo parou. Clique em **Buscar cheats** de novo para continuar: o que já foi baixado não é baixado outra vez.

**Editar cheats…**, no painel da direita, abre as 16 vagas de cheats do jogo selecionado (o limite do cartucho). Vale para Mega Drive, 32X e Sega CD.

- Escreva o **nome** (até 20 letras; acentos são tirados) e o **código**. São aceitos Game Genie (`AX2T-AA8Y`) e RAW de 16 bits (`FFFE12:0009`). Códigos de 8 bits (`FFFE12:09`) não cabem no arquivo do cartucho.
- **Ligado** deixa o cheat já marcado no console.
- **▲ ▼** mudam a ordem e **✕** apaga a vaga.
- **Colar códigos copiados**: copie o texto de um site com os nomes e os códigos (Ctrl+C) e clique no botão. Os cheats entram nas vagas livres, desligados. Um cheat de vários códigos ocupa uma vaga por código e só entra inteiro.
- Em vermelho, o que impede de salvar (código fora do formato, falta o nome ou o código). **Código repetido** é só um aviso.
- **Salvar** guarda a edição no programa. Ela vai para o cartão em **Gravar no cartão**, aparece no plano como **Cheats editados**, e o arquivo antigo fica no backup. Se os cheats do jogo mudarem no cartão antes disso (no console, por exemplo), o programa descarta a edição e avisa nas mensagens.

O programa confere como o código está escrito, **não se ele funciona no jogo**: o código precisa ser da mesma região e versão do seu arquivo.

![Cheats de um jogo](imagens/app-pt/18-cheats-pt.png)

No console: A sobre o jogo, **Cheats**, ligue os que quiser e inicie o jogo.

## 7. Página Temas

![Página Temas](imagens/app-pt/10-temas-pt.png)

À esquerda ficam os **temas do cartão**. O programa não apaga temas.

- **Importar .bgr…**: põe na lista temas `.bgr` que você tem no computador.
- **Tirar tema novo**: tira da lista um tema que ainda não foi gravado.

Embaixo ficam os **temas do programa**: 60 temas prontos que vêm no Gerenciador.

- **Pôr os selecionados no cartão** e **Pôr todos no cartão**: os temas entram na próxima gravação. Tema que o cartão já tem com o mesmo nome não é trocado.
- **Abrir no criador**: carrega a imagem, as cores, os estilos e a rolagem do tema no criador, para você mudar e criar um tema seu com outro nome. A fonte volta para a padrão: escolha outra se quiser.

### Criador de temas

![Criador de temas com imagem de fundo](imagens/app-pt/11-temas-imagem-pt.png)

1. **Nome**: até 23 letras, sem acento (é o nome que aparece na lista de temas do console).
2. **Imagem de fundo** (opcional): qualquer imagem, de qualquer tamanho. O programa redimensiona para a tela do console (320×224) e converte para as 16 cores que o menu aceita.
3. **Ajuste da imagem**: **Preencher** (ocupa a tela toda e corta as sobras), **Caber inteira** (a imagem toda, com margens na cor de fundo) ou **Esticar**. Uma imagem que já está no formato do menu passa sem mudança.
4. **Fonte das letras**: Padrão do menu, Negrito com sombra, Fina, Com contorno, ou **Outra**, para usar um PNG seu de 128×64 com paleta, no formato das fontes do megatheme.
5. **Cores**: fundo, barras, texto dos arquivos, item selecionado, texto das pastas, mensagens e sombra da fonte (usada pelas fontes com sombra ou contorno).
6. **Cabeçalho, Rodapé e Lista de arquivos**: o estilo com que cada parte é desenhada.
7. **Rolagem H e V**: rolagem do fundo, horizontal e vertical, de -128 a 127 (0 = parado). A velocidade é o valor dividido por 8, em pontos por quadro. Valor negativo em H leva o fundo para a esquerda.
8. **Criar tema** põe o tema na lista para a próxima gravação. **Salvar .bgr no computador…** só guarda o arquivo.

![Tema criado e posto na lista](imagens/app-pt/12-temas-criado-pt.png)

A prévia mostra o menu do MGR Drive OS como ele fica no console: a lista à esquerda, a capa do jogo selecionado (no estilo Box ou Cart que estiver em uso no programa) e a ficha na moldura, com a fonte, as cores e o ajuste escolhidos. O fundo rola na prévia como no tema, inclusive nos temas abertos no criador que têm uma velocidade por faixa da tela. A capa vem do banco de capas; sem o banco no computador, a prévia mostra só o lugar da imagem.

## 8. Página Gravar

![Plano de gravação](imagens/app-pt/13-gravar-plano-pt.png)

1. **Preparar plano**: o programa monta tudo (menu, pacotes de capas `box.pak` e `cart.pak`, fichas das pastas, cheats, temas, jogos a copiar) e mostra a lista de arquivos que vai criar ou substituir, com o tamanho. Nada é gravado ainda.
2. **Gravar no cartão**: pede confirmação, grava e **confere cada arquivo** lendo de volta. O menu (`megaos.dat`) é o último a ser gravado.
3. O que foi substituído vai para a **pasta de backups** no computador (Arquivo > Abrir a pasta de backups), junto com um `alteracoes.json` que lista o que mudou e, se a gravação parou no meio, o motivo. Os pacotes de capas (`.pak`) não entram no backup, porque são refeitos pelo programa.

Se o cartão for trocado ou mexido depois do plano, o programa pede para preparar de novo.

### Cartão novo

![Plano de gravação num cartão novo](imagens/app-pt/17-cartao-novo-plano-pt.png)

Num cartão sem a pasta `MEGA`, o plano começa pelas linhas **Sistema**: são os arquivos da pasta `MEGA` do firmware oficial v26.1206, que vêm dentro do programa. Depois vêm o menu, os temas e os jogos. As BIOS do Sega CD não vêm no programa: grave as suas na página Sega CD.

## 9. O menu no console

![Raiz](imagens/menu-raiz.png)

| Botão | Faz |
|---|---|
| Direcional | anda na lista; esquerda e direita trocam de página |
| **A** | abre a pasta, ou o menu do jogo |
| **B** | volta |
| **C** | Menu principal (Opções, Info do cartucho, Diagnóstico, Sobre) |
| **START** | abre o último jogo |

- **Raiz**: **Favoritos** (estrela) e **Recentes** (relógio) ficam sempre no topo. A neles abre a lista. As pastas dos consoles mostram a foto do console e a quantidade de jogos.
- **Lista de jogos**: a capa e a ficha aparecem à direita do jogo selecionado. Nome comprido rola sozinho.
- **Ordem**: Road Rash, Road Rash II e Road Rash 3 aparecem nessa ordem, e o 2 vem antes do 10. Pastas com mais de 2.560 itens ficam na ordem original do cartucho.

![Box e Cart](imagens/menu-box-cart.png)

### Ficha do jogo

![Fichas](imagens/menu-fichas.png)

| Linha | Conteúdo |
|---|---|
| 1 | gênero |
| 2 | produtora e ano |
| 3 | região e quantidade de cheats (as vagas ocupadas na lista de cheats do jogo; um cheat de dois códigos ocupa duas) |
| 4 | tamanho e número de jogadores |

### Sega CD

A pasta de um jogo de CD mostra a capa da caixa ou do disco, e o arquivo `.cue` dentro dela também. A ficha traz a quantidade de discos. Na raiz, a pasta **Sega CD** conta um jogo por disco.

![Jogo de Sega CD no menu](imagens/menu-sega-cd.png)

#### Voltar ao menu de dentro do jogo (novo na 1.1.0)

Com o jogo de Sega CD rodando, **segure Baixo + A + B + C no controle 1 por quase um segundo** e solte. O console volta ao menu do cartucho, e dali você abre outro jogo, de CD ou de cartucho.

- É como apertar o Reset: **salve no jogo antes**, porque o que não foi salvo se perde.
- Vale para controle de 3 e de 6 botões, com ou sem fio. O Start ficou de fora porque desliga alguns controles sem fio.
- As BIOS do cartão são as mesmas de sempre. O menu acrescenta o atalho na cópia que carrega para o jogo; o arquivo no cartão não muda.
- Ao abrir um jogo de CD, o menu agora também limpa o que o jogo anterior deixou ligado no console, o que podia parar o seguinte na tela da BIOS ou em tela preta.

**Quando não responde:** nos trechos em que o jogo desliga a interrupção de vídeo (alguns filmes), espere o trecho acabar. Jogos **MD+** e de **CD com 32X** não têm o atalho. Nesses casos use o Reset do console com "Reset volta ao menu" ligado.

**Vindo de uma versão anterior:** abra o Gerenciador 1.1.0, leia o cartão, deixe **Instalar ou atualizar o sistema e o menu** marcado, prepare o plano e grave. Só abrir o Gerenciador novo não muda o cartão.

**Jogos de 32X:** o mesmo atalho está em desenvolvimento e ainda não funciona nesta versão.

### Menu do jogo (A sobre um jogo)

Iniciar jogo, Cheats, Dados do jogo, Info da ROM, Configurar, **Favoritar / Desfavoritar** e Operações. Em jogo de Sega CD aparecem **Abrir pasta** e **Favoritar**. Aberto pela lista de Favoritos, o mesmo menu serve para desfavoritar.

- **Iniciar jogo**: com esquerda ou direita o item vira **Abrir Modo-A**. No Modo-A o cartucho se comporta como um cartucho de um jogo só: nas próximas vezes o console liga direto nesse jogo. Para sair, ligue o console segurando **C**. É uma função do menu oficial.
- **Dados do jogo**: abre a pasta daquele jogo em `MEGA/gamedata`, com os arquivos que o cartucho guarda para ele, como o `cheats.txt`.

## 10. Opções (Menu principal > Opções)

Lista única, em três blocos separados por uma linha em branco:

1. Menu no jogo, Reset volta ao menu, Cheats, MegaKey, Atalhos no jogo.
2. BIOS do SMS, SMS YM2413, Trocar controles SMS, Unidade de expansão, Opções do Mega-CD.
3. **Tipo de capa** (Box ou Cart), **Temas**, **Idioma** (português ou inglês), Ordenar arquivos, Avisos, Ajustar relógio, **Teste de controle**.

Os itens em negrito são do MGR Drive OS; os outros são os do menu oficial, traduzidos.

**Tipo de capa**: A alterna entre **Box** (a caixa) e **Cart** (o cartucho; no Sega CD, o disco). Vale para todos os consoles e fica guardado no cartão.

**Temas**: a lista é paginada; A aplica o tema na hora e a lista continua aberta; B sai.

**Idioma**: A troca o menu para o outro idioma e aparece o aviso "Desligue e ligue o console". A troca só vale depois de **desligar e ligar** (o Reset não basta). O tema e o tipo de capa continuam os mesmos. Não desligue o console enquanto o aviso não aparecer: nessa hora o menu está regravando o próprio arquivo. Se faltar energia bem nesse momento, grave o menu de novo pelo Gerenciador.

### Teste de controle

Programa de teste que vem com o MGR Drive OS. Mostra o controle ligado em cada porta, desenhado a partir das fotos dos verdadeiros, e acende em azul cada botão apertado. Serve para saber se o console está lendo o controle como de **3 ou de 6 botões** (também os sem fio), se algum botão falha e se as duas portas respondem.

**Abrir:** Menu principal (C) > Opções > **Teste de controle**, o último item. O teste começa direto. O Gerenciador grava o programa do teste em `MEGA/mgr/teste-controle.md` junto com o menu.

**Vindo de uma versão anterior:** o desenho novo é da 1.1.0. Abra o Gerenciador 1.1.0, leia o cartão, deixe **Instalar ou atualizar o sistema e o menu** marcado, prepare o plano e grave: `MEGA/mgr/teste-controle.md` aparece como **atualizar**.

**Sair:** use a combinação do **Menu no jogo** (com "Menu no jogo" ligado nas Opções) ou o Reset do console (com "Reset volta ao menu" ligado). O teste passa a ser o "último jogo": START no menu abre o teste de novo.

![Controle de 3 botões: direita, B e Start apertados](imagens/controle-3-botoes.png)

![Controle de 6 botões: esquerda, A e Y apertados](imagens/controle-6-botoes.png)

**Um controle ligado**, em qualquer porta: o desenho dele ocupa a tela. **Dois ligados:** os dois ficam lado a lado, a porta 1 à esquerda e a porta 2 à direita, e cada um acende só os próprios botões. **Nenhum:** o desenho fica apagado. Ligar ou desligar um controle com o teste aberto rearruma a tela sozinho, em menos de um segundo.

![Controle de 6 botões na porta 1 com tudo apertado, e um de 3 botões na porta 2 com B e Start](imagens/controle-6-todos.png)

![Só um controle, ligado na porta 2: direita, B e Z apertados](imagens/controle-porta-2.png)

| Na tela | O que é |
|---|---|
| `1` e `2`, no alto | as portas, com o tipo lido naquele instante: `Vazia`, `3 botões` ou `6 botões` |
| `Sega` ou `8BitDo M30` | o modelo do desenho em uso naquela porta |
| Desenho do controle | cada botão apertado fica azul, brilha e afunda no lugar dele |
| Linha de botões | direcional, A, B, C, X, Y, Z, `S` (Start) e `M` (Mode); azul é apertado, cinza é solto |
| Linha de números | as 8 leituras brutas da porta em cada quadro, em hexadecimal |
| `Segure A+B+C por 3 segundos para trocar o modelo` | troca à mão o desenho daquele controle |

**O desenho acompanha o controle.** Ele passa sozinho para o de 3 ou o de 6 botões quando o tipo lido muda (leva menos de um segundo). Segurando A+B+C por 3 segundos o desenho daquele controle troca à mão, nesta ordem: Sega 3 botões, Sega 6 botões, 8BitDo M30. Só a imagem muda; a leitura dos botões é a mesma.

![Desenho do 8BitDo M30: baixo, C, X e Mode apertados](imagens/controle-m30.png)

**Como ler a linha de números.** O console lê o controle 8 vezes por quadro, alternando um sinal do conector (TH). Cada leitura são dois algarismos, uma em branco e a seguinte em cinza. Num controle de 3 botões as leituras se repetem aos pares (`67 13 67 13 67 13 67 13`). Num de 6 botões, a **sexta leitura termina em 0**: é assim que o controle se identifica. A sétima traz X, Y, Z e Mode, e a oitava termina em F (`7B 23 7B 23 7B 20 7D 2F`). Se você está com um controle de 6 botões e a sexta leitura não termina em 0, o console está vendo o controle como de 3 botões.

O teste foi feito para funcionar com "Menu no jogo" ligado: ele espera um instante depois de cada quadro antes de ler o controle, para a leitura do próprio cartucho não atrapalhar a contagem do controle de 6 botões.

Os textos do teste ficam em português nos dois idiomas do menu.

## 11. Voltar ao menu oficial

O menu oficial é o arquivo `MEGA/megaos.dat` do pacote da Krikzz. Para voltar:

1. pegue o `megaos.dat` que o Gerenciador guardou na pasta de backups na primeira gravação, ou o do pacote oficial v26.1206;
2. copie por cima do `MEGA/megaos.dat` do cartão.

A pasta `MEGA/mgr` pode ficar: o menu oficial não a usa. Seus saves e jogos não são tocados.

## 12. Problemas

| O que acontece | O que fazer |
|---|---|
| Jogo de Sega CD mostra "BIOS de CD não encontrada" | Grave as três BIOS pela página Sega CD (seção 5). |
| O menu aparece sem capas | Confira em Opções > Tipo de capa e veja se a gravação terminou sem erro; o jogo pode não ter imagem no banco (use Enviar imagem…). |
| O menu original voltou depois de instalar o firmware oficial | É o esperado: o `.efu` da Krikzz troca o `MEGA/megaos.dat`. Abra o Gerenciador, leia o cartão, prepare o plano e grave de novo. Não formate o cartão. |
| O programa recusa o cartão | O cartão precisa estar em FAT32. |
| Capa de outro jogo | Use **Escolher outra…** e procure pelo nome certo. |
| Tela preta em jogo de SG-1000 | O cartucho não é compatível com SG-1000, também no menu oficial. |
| Cheat não funciona em Master System ou NES | O cartucho não aplica cheats nesses sistemas. |
| Não consigo sair de um jogo de Sega CD pelo controle | Segure **Baixo + A + B + C** no controle 1 por quase um segundo (seção 9, Sega CD). O menu do cartão precisa ser o da 1.1.0. Em alguns filmes e em jogos MD+ e de CD com 32X o atalho não responde: use o Reset do console com "Reset volta ao menu" ligado. |
| O atalho Baixo + A + B + C não funciona no 32X | Ainda não existe para 32X; está em desenvolvimento. Use o Reset do console com "Reset volta ao menu" ligado. |
| Quero desfazer uma gravação | Os arquivos trocados estão na pasta de backups (seção 8). |
| O Windows bloqueia o programa | É o SmartScreen: "Mais informações" > "Executar assim mesmo". Confira o SHA-256 do arquivo com o `SHA256.txt` da release. |

---

© 2026 Maniaco Game Room. Todos os direitos reservados. É proibido copiar, modificar, vender ou fazer engenharia reversa do MGR Drive OS e do Gerenciador: veja a [licença](LICENCA.md).
