# Manual do MGR Drive OS

**Versão 1.0.0** · [English](MANUAL.en.md) · Um projeto [Maniaco Game Room](https://www.maniacogameroom.com.br/)

Este manual tem duas partes: o **Gerenciador** (o programa do computador, seções 2 a 8) e o **menu no console** (seções 9 a 12).

## 1. Antes de começar

- O MGR Drive OS é o menu oficial do **Mega EverDrive Pro** modificado. Ele foi feito sobre o firmware **v26.1206**. Atualize o cartucho para essa versão pelo site da Krikzz antes de instalar.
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

## 3. Página Sistema

![Página Sistema com o cartão lido](imagens/app-pt/03-sistema-pt.png)

### Cartão SD

Escolha a letra do cartão na lista (ou **Procurar…** para apontar uma pasta de ensaio no computador) e clique em **Conferir cartão**. O laudo mostra:

- o **formato** e o tamanho do bloco. FAT32 está certo; exFAT e FAT16 recebem aviso; outros formatos são recusados;
- o **espaço livre**;
- o **menu que está no cartão** (MGR Drive OS e a versão, ou o menu oficial);
- as **BIOS do Sega CD**: as três conferidas, ou qual falta;
- quantos **jogos** e **temas** foram lidos.

### MGR Drive OS no cartão

- **Instalar ou atualizar o menu**: marcado, a gravação põe o `MEGA/megaos.dat` e a pasta `MEGA/mgr` da versão do programa. Desmarcado, o programa só cuida das capas, fichas, cheats e temas.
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
- **Adicionar jogos…**: escolhe ROMs no computador; elas entram na lista marcadas como "a copiar" e vão para a pasta do console na gravação.
- **Buscar cheats**: procura cheats para os jogos da página que ainda não têm (seção 6).
- **Buscar:** e o filtro (Todos, Sem box, Sem cart, Sem cheats, A copiar, Com problema) reduzem a lista.

### O painel da direita: capa e ficha

Selecione um jogo. O painel mostra a capa como o console vai mostrar, e a ficha.

- **Box / Cart**: alterna entre a **caixa** e o **cartucho**. São os dois estilos que o menu do console tem em Opções > Tipo de capa; cada jogo guarda uma imagem para cada estilo.
- Embaixo da imagem o programa diz **de onde ela vem**: do banco, do cartão (a que já estava gravada), sua (enviada por você) ou sem imagem.
- **Escolher outra…**: abre as outras imagens do banco para o mesmo título (outras regiões, outras versões) e deixa procurar por outro nome.
- **Enviar imagem…**: usa uma imagem do seu computador; o programa converte para o formato do console.
- **Tirar imagem**: o jogo fica sem imagem naquele estilo.
- **Voltar ao padrão**: desfaz a sua escolha e volta à imagem que o banco de capas indica para o jogo, mesmo que o cartão já tenha outra gravada.
- **Ver cheats…**: mostra os cheats do jogo.
- **Tirar da lista**: tira um jogo que você adicionou e ainda não gravou. O programa **não apaga** jogos que já estão no cartão.

![Página Mega Drive, estilo Cart](imagens/app-pt/04-md-cart-pt.png)

![Escolher outra capa](imagens/app-pt/09-escolher-capa-pt.png)

Regras de qual imagem vale, da mais forte para a mais fraca: a **sua escolha**; a imagem que **já está no cartão**; a **melhor do banco**; sem imagem.

A ficha que já está no cartão é mantida quando o idioma não muda. Jogo novo, jogo sem ficha e jogo que ganhou cheats recebem ficha nova, montada com os dados do banco.

### Master System, 32X e NES

![Página Master System](imagens/app-pt/05-sms-box-pt.png)

![Página 32X](imagens/app-pt/06-32x-box-pt.png)

![Página NES](imagens/app-pt/08-nes-box-pt.png)

Funcionam como a do Mega Drive. No Master System e no NES não há cheats (o cartucho não aplica).

## 5. Página Sega CD

O Mega EverDrive Pro só abre um jogo de CD com a BIOS da região dele em `MEGA/bios` no cartão. Sem ela o console mostra "BIOS de CD não encontrada". Para nenhum jogo ficar sem, o Gerenciador pede as **três BIOS** (EUA, Europa e Japão) e a página fica travada até elas estarem gravadas e conferidas. Se já havia um arquivo errado na vaga de uma BIOS, ele vai para a pasta de backups antes de ser trocado.

![Página Sega CD pedindo as BIOS](imagens/app-pt/02-sega-cd-bios-pt.png)

1. Clique em **Selecionar os arquivos de BIOS…** e escolha os seus arquivos (pode selecionar os três de uma vez). O programa reconhece cada região (EUA, Europa, Japão) pelo conteúdo, não pelo nome do arquivo, e avisa o que não serve como BIOS de CD.
2. Clique em **Gravar no cartão e conferir**. O programa grava `mcd-us.bin`, `mcd-eu.bin` e `mcd-jp.bin` em `MEGA/bios`, lê de volta e compara. Nenhum outro arquivo do cartão é tocado.
3. Com as três conferidas, a lista de jogos aparece.

![Página Sega CD, capa do disco](imagens/app-pt/07-cd-cart-pt.png)

No programa os jogos de CD são tratados como CD: **uma linha por jogo**, e o segundo estilo de capa é o **Disco**. No cartão fica como o console espera: uma pasta por jogo, com o `.cue` e o `.bin` dentro.

**Adicionar jogos…** aceita:

- `.cue` (com os `.bin` ao lado): copiados para uma pasta com o nome do jogo;
- `.chd`: convertido para **bin + cue** no computador antes de entrar na lista. O programa pergunta em que pasta guardar o resultado.

Jogo de vários discos: os arquivos ficam na mesma pasta, com o mesmo nome e o número no fim (`Night Trap 1.cue`, `Night Trap 2.cue`).

## 6. Cheats

**Buscar cheats** baixa os códigos do libretro-database para os jogos de **Mega Drive, 32X e Sega CD** que ainda não têm, traduz os nomes mais comuns e prepara o arquivo `MEGA/gamedata/<arquivo do jogo>/cheats.txt` de cada um. Os `cheats.txt` que já estão no cartão **não são trocados**.

No console: A sobre o jogo, **Cheats**, ligue os que quiser e inicie o jogo.

## 7. Página Temas

![Página Temas](imagens/app-pt/10-temas-pt.png)

À esquerda ficam os **temas do cartão**. O programa não apaga temas.

- **Importar .bgr…**: põe na lista temas `.bgr` que você tem no computador.
- **Tirar tema novo**: tira da lista um tema que ainda não foi gravado.

### Criador de temas

![Criador de temas com imagem de fundo](imagens/app-pt/11-temas-imagem-pt.png)

1. **Nome**: até 23 letras, sem acento (é o nome que aparece na lista de temas do console).
2. **Imagem de fundo** (opcional): qualquer imagem; o programa ajusta para a tela do console (320×224) e reduz as cores.
3. **Cores**: fundo, barras, texto dos arquivos, item selecionado, texto das pastas e mensagens.
4. **Cabeçalho, Rodapé e Lista de arquivos**: o estilo com que cada parte é desenhada.
5. **Rolagem do fundo**: horizontal e vertical, de -128 a 127 (0 = parado).
6. **Criar tema** põe o tema na lista para a próxima gravação. **Salvar .bgr no computador…** só guarda o arquivo.

A prévia é aproximada: o console usa a fonte do menu.

## 8. Página Gravar

![Plano de gravação](imagens/app-pt/13-gravar-plano-pt.png)

1. **Preparar plano**: o programa monta tudo (menu, pacotes de capas `box.pak` e `cart.pak`, fichas das pastas, cheats, temas, jogos a copiar) e mostra a lista de arquivos que vai criar ou substituir, com o tamanho. Nada é gravado ainda.
2. **Gravar no cartão**: pede confirmação, grava e **confere cada arquivo** lendo de volta. O menu (`megaos.dat`) é o último a ser gravado.
3. O que foi substituído vai para a **pasta de backups** no computador (Arquivo > Abrir a pasta de backups), junto com um `alteracoes.json` que lista o que mudou. Os pacotes de capas (`.pak`) não entram no backup, porque são refeitos pelo programa.

Se o cartão for trocado ou mexido depois do plano, o programa pede para preparar de novo.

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

![Box e Cart](imagens/menu-box-cart.png)

### Ficha do jogo

![Fichas](imagens/menu-fichas.png)

| Linha | Conteúdo |
|---|---|
| 1 | gênero |
| 2 | produtora e ano |
| 3 | região e quantidade de cheats |
| 4 | tamanho e número de jogadores |

### Menu do jogo (A sobre um jogo)

Iniciar jogo, Cheats, Dados do jogo, Info da ROM, Configurar, **Favoritar / Desfavoritar** e Operações. Em jogo de Sega CD aparecem **Abrir pasta** e **Favoritar**. Aberto pela lista de Favoritos, o mesmo menu serve para desfavoritar.

## 10. Opções (Menu principal > Opções)

Lista única, em três blocos separados por uma linha em branco:

1. Menu no jogo, Reset volta ao menu, Cheats, MegaKey, Atalhos no jogo.
2. BIOS do SMS, SMS YM2413, Trocar controles SMS, Unidade de expansão, Opções do Mega-CD.
3. **Tipo de capa** (Box ou Cart), **Temas**, **Idioma** (português ou inglês), Ordenar arquivos, Avisos, Ajustar relógio, **Teste de controle**.

Os itens em negrito são do MGR Drive OS; os outros são os do menu oficial, traduzidos.

**Temas**: a lista é paginada; A aplica o tema na hora e a lista continua aberta; B sai.

**Teste de controle**: inicia um programa de teste que mostra na tela cada botão apertado.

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
| O programa recusa o cartão | O cartão precisa estar em FAT32. |
| Capa de outro jogo | Use **Escolher outra…** e procure pelo nome certo. |
| Tela preta em jogo de SG-1000 | O cartucho não é compatível com SG-1000, também no menu oficial. |
| Cheat não funciona em Master System ou NES | O cartucho não aplica cheats nesses sistemas. |
| Não consigo abrir o menu durante um jogo de Sega CD | O cartucho não tem menu no jogo para CD. Use o Reset do console com "Reset volta ao menu" ligado. |
| Quero desfazer uma gravação | Os arquivos trocados estão na pasta de backups (seção 8). |
| O Windows bloqueia o programa | É o SmartScreen: "Mais informações" > "Executar assim mesmo". Confira o SHA-256 do arquivo com o `SHA256.txt` da release. |
