![MGR Drive OS · Maniaco Game Room](imagens/banner.png)

# MGR Drive OS

**Versão 1.1.0** · **[English](README.en.md)**

Menu personalizado para o **Mega EverDrive Pro** (Mega Drive / Genesis), em português e inglês, com a **capa de cada jogo ao lado da lista** (caixa ou cartucho), ficha do jogo, favoritos, recentes, cheats prontos e seletor de temas, e o **MGR Drive OS · Gerenciador**, aplicativo para Windows que prepara o cartão SD: confere o cartão, instala o menu, põe as capas e as fichas, busca os cheats, grava e confere as BIOS do Sega CD, converte jogos de CD e cria temas.

Um projeto [Maniaco Game Room](https://www.maniacogameroom.com.br/).

> **Leia antes:** o MGR Drive OS **não é um firmware novo**. É o menu oficial do cartucho (versão **v26.1206** da Krikzz, arquivo `MEGA/megaos.dat`) com uma rotina nossa encaixada, os textos traduzidos e arquivos extras lidos do cartão SD. Foi testado em **um** Mega EverDrive Pro com o firmware **v26.1206**; atualize o cartucho para essa versão antes de usar. Nada é gravado na memória do cartucho: tudo fica no **cartão SD**, e o Gerenciador guarda backup de cada arquivo que troca. **Faça uma cópia do cartão antes.**

## Novo na 1.1.0: volte ao menu de dentro dos jogos de Sega CD

O menu oficial não tem atalho no controle para sair de um jogo de Sega CD: era preciso apertar o Reset do console. No MGR Drive OS agora basta **segurar Baixo + A + B + C no controle 1 por quase um segundo**, e o console volta ao menu do cartucho.

- Vale para controle de **3 e de 6 botões**, com ou sem fio, e não usa o Start (que desliga alguns controles sem fio).
- **Não precisa trocar as BIOS**: o arquivo delas no cartão não muda.
- Testado no console e, em emulador, na abertura de **76 discos** de Sega CD.

**Em desenvolvimento:** o mesmo atalho para os jogos de **32X**. Ainda não está nesta versão.

![Raiz com Favoritos, Recentes e as pastas dos consoles](imagens/menu-raiz.png)

## O menu

- **Capa ao lado da lista**, em dois estilos escolhidos nas Opções: **Box** (a caixa do jogo) e **Cart** (o cartucho; no Sega CD, o disco).
- **Ficha do jogo** em 4 linhas: gênero, produtora e ano, região e quantidade de cheats, tamanho e número de jogadores.
- **Português do Brasil com acentos** ou **inglês**, trocados nas Opções sem sair do menu.
- **Favoritos** (21) e **Recentes**, fixos no topo da raiz, cada um com o seu ícone.
- **Pastas dos consoles** com a foto do console e a quantidade de jogos.
- **Sega CD / Mega-CD**: capa da caixa e do disco, tanto na pasta do jogo quanto no arquivo `.cue`; Favoritar também funciona em jogo de CD.
- **Voltar ao menu de dentro do jogo de Sega CD**: segure **Baixo + A + B + C** no controle 1.
- **Cheats prontos** para Mega Drive, 32X e Sega CD: é só abrir o menu do jogo e ligar.
- **Temas**: lista paginada nas Opções; o tema é aplicado na hora, sem sair da lista.
- **Menu Opções reorganizado** em blocos, com **Tipo de capa**, **Temas**, **Idioma** e **Teste de controle**.
- **Teste de controle** nas Opções: mostra o controle de cada porta (os dois lado a lado), com desenho novo feito das fotos dos verdadeiros, acende cada botão apertado e diz se ele é lido como de 3 ou de 6 botões.
- **Ordem natural na lista**: Road Rash, Road Rash II e Road Rash 3 aparecem nessa ordem, e o 2 vem antes do 10. Nenhum arquivo é renomeado.
- **Nome comprido rola** na linha selecionada; a extensão do arquivo não aparece.
- Tudo o que o menu oficial faz continua igual: save state, menu no jogo, MegaKey, relógio, operações de arquivo.

![Capa no estilo Box e no estilo Cart, com a ficha do jogo](imagens/menu-box-cart.png)

![Teste de controle](imagens/controle-6-todos.png)

## O aplicativo: MGR Drive OS · Gerenciador

![Gerenciador, página Mega Drive](imagens/app-pt/04-md-box-pt.png)

Uma página para cada console (**Mega Drive, Master System, 32X, Sega CD e NES**), uma para o **Sistema**, uma para os **Temas** e uma para **Gravar**. Com ele você:

1. **confere o cartão SD**: formato (FAT32), espaço livre, versão do menu, BIOS do Sega CD;
2. **instala ou atualiza o MGR Drive OS** no cartão, em português ou inglês; num **cartão novo** ele cria a pasta `MEGA` do firmware oficial v26.1206 sozinho, sem você baixar nada;
3. **lê os jogos que já estão no cartão** e põe mais jogos ou **pastas inteiras** do computador, do jeito que estão ou com **nomes limpos** e **uma pasta por região**, console por console;
4. **dá capa a cada jogo**, a partir do **banco de capas** (mais de 26 mil imagens já convertidas para o console): o painel alterna entre **Box** e **Cart**, e você pode **escolher outra** imagem do banco, **enviar a sua** ou tirar a imagem;
5. **monta a ficha** de cada jogo (gênero, produtora, ano, região, cheats, tamanho, jogadores);
6. **busca os cheats** de Mega Drive, 32X e Sega CD, grava o `cheats.txt` de cada jogo e tem um **editor** para você criar e mudar os seus;
7. **Sega CD**: só libera a página depois que você seleciona as **três BIOS**, e o programa as grava no cartão e confere; converte jogos em **CHD** para **bin + cue**;
8. traz **60 temas prontos** e **cria temas** com a sua imagem de fundo (redimensionada e convertida para o menu), as suas cores e quatro fontes, ou importa temas `.bgr`;
9. **mostra o plano** do que vai gravar, **grava conferindo cada arquivo** e guarda **backup** do que foi trocado.

O programa não apaga jogos nem temas do cartão.

## Como usar

1. Atualize o Mega EverDrive Pro para o firmware **v26.1206** (site da Krikzz), se ainda não estiver. A pasta `MEGA` do cartão o programa cria.
2. Baixe o `MGR-Drive-OS-Gerenciador.exe` na página de [Releases](../../releases) e abra. Não precisa instalar.
3. Ponha o cartão SD do cartucho no computador e escolha-o na página **Sistema**.
4. Na página **Sistema**, baixe o **banco de capas**.
5. Confira os jogos nas páginas dos consoles. No **Sega CD**, selecione as BIOS primeiro.
6. Na página **Gravar**, clique em **Preparar plano**, leia e depois em **Gravar no cartão**.
7. Ponha o cartão no cartucho e ligue o console.

> **Instale o firmware oficial antes, não depois.** O pacote `.efu` da Krikzz põe o menu original de volta no cartão. Se isso acontecer, abra o Gerenciador e grave de novo. Não formate o cartão.

O passo a passo completo, com todas as telas, está no **[manual](MANUAL.md)**.

## Requisitos

- **Mega EverDrive Pro** com o firmware **v26.1206**.
- Cartão SD em **FAT32**.
- Windows 10 ou 11 (64 bits).
- Internet para baixar o banco de capas e os cheats (o resto funciona sem).
- Para o Sega CD: os seus arquivos de BIOS (`mcd-us.bin`, `mcd-eu.bin`, `mcd-jp.bin`). **O programa não traz BIOS nem jogos.**

## Limites conhecidos

- **SG-1000**: o cartucho abre o arquivo, mas a tela fica preta, também com o menu oficial. Fora do projeto.
- **Cheats em Master System e NES**: o cartucho não aplica. Só Mega Drive, 32X e Sega CD.
- **Voltar ao menu no Sega CD**: o atalho sai direto para o menu do cartucho; não há menu no jogo nem save state em CD. Ele não responde nos trechos em que o jogo desliga a interrupção de vídeo (alguns filmes), nem em jogos MD+ e de CD com 32X. Nesses casos use o Reset do console com "Reset volta ao menu" ligado nas Opções.
- **Voltar ao menu no 32X** pelo mesmo atalho: em desenvolvimento, ainda não funciona.
- **NES e 32X** têm ficha e, quando o banco tem a imagem, capa; nem todo jogo tem imagem no banco.
- **Favoritos**: até 21; o 22º tira o mais antigo. As listas de Favoritos e Recentes são só de texto.
- Pastas com mais de 2.560 itens ficam na ordem original do cartucho.
- Temas com fonte própria em caixa alta mostram a letra acentuada achatada.
- Descrições dos cheats sem acento. Com o programa em português, só as mais comuns são traduzidas; as outras ficam em inglês, como na fonte.

## Créditos e licença

O menu é uma modificação do sistema oficial do Mega EverDrive Pro, de **Krikzz**. Capas: packs feitos pela comunidade e LaunchBox Games Database. Cheats: libretro-database. A lista completa está em [TERCEIROS.md](TERCEIROS.md).

**© 2026 Maniaco Game Room. Todos os direitos reservados.** Uso pessoal gratuito, sem garantia. É proibido copiar, modificar, vender ou fazer **engenharia reversa** do MGR Drive OS e do Gerenciador: veja a [licença](LICENCA.md).
