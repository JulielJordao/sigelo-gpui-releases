<p align="center">
  <img src="imagens/icone.png" width="96" alt="">
</p>

<h1 align="center">Sigelo Presenter</h1>

<p align="center">
  Projeção de letras, Bíblia, vídeos e avisos para igrejas.<br>
  Para Windows, macOS e Linux, com a interface em português.
</p>

<p align="center">
  <a href="https://github.com/JulielJordao/sigelo-gpui-releases/releases/latest"><b>Baixar a versão mais recente</b></a>
</p>

![Tela de controle, com a programação à esquerda e os slides da música à direita](imagens/controle.jpg)

<p align="center"><sub>O que você vê: a programação, a prévia e os slides.</sub></p>

![Telão com quatro linhas de letra sobre um fundo de montanhas ao amanhecer](imagens/telao.jpg)

<p align="center"><sub>O que a igreja vê.</sub></p>

## Baixar

Abra a [versão mais recente](https://github.com/JulielJordao/sigelo-gpui-releases/releases/latest) e escolha o arquivo
do seu sistema:

| Sistema | Arquivo que termina em | Precisa de |
| --- | --- | --- |
| Windows | `windows-x64-setup.exe` | Windows 10 ou 11 de 64 bits |
| macOS | `macos.dmg` | macOS 11 ou mais novo, com chip Apple ou Intel |
| Linux | `linux-x64.AppImage` | Ubuntu 22.04, Debian 12, Fedora 36 ou mais novos |

Os outros arquivos da lista são usados pela atualização automática. Não é preciso baixá-los.

## Instalar

**Windows**

1. Abra o arquivo baixado. Não pede senha de administrador.
2. Se aparecer "O Windows protegeu o computador", clique em **Mais informações** e em **Executar assim mesmo**. O aviso
   aparece porque o instalador ainda não tem assinatura digital.

**macOS**

1. Abra o `.dmg` e arraste o **Sigelo Presenter** para a pasta **Aplicativos**.
2. Abra pelo Launchpad. O programa é assinado e verificado pela Apple.

**Linux**

1. Nas propriedades do arquivo, permita a execução, ou use `chmod +x Sigelo-Presenter_*.AppImage`.
2. Abra com dois cliques. Se nada acontecer, rode pelo terminal com `--appimage-extract-and-run`.

Na primeira vez, deixe o computador com internet: o programa baixa o FFmpeg, que toca os vídeos.

## O que ele faz

- **Letras:** repertórios da sua conta Sigelo ou só do computador, com a letra já dividida em slides.
- **Bíblia:** busca por livro, capítulo e versículos, com o tema que você escolher.
- **Mídia:** vídeos com som, imagens, páginas de PDF e uma mídia fixa para quando nada está sendo projetado.
- **Programação:** a ordem do culto em uma lista, com o que já passou marcado. A seta segue para o próximo item.
- **Temas:** fundo, fonte, posição e transição. Dá para adicionar as suas fontes.
- **Aviso e cronômetro:** recados por cima do que está no telão, sem interromper, e contagem regressiva ou relógio.
- **Palco e transmissão:** letra atual e próxima para os músicos, e texto com fundo transparente para o OBS e o vMix.
- **Controle pelo celular:** troque os slides pelo navegador, na mesma rede Wi-Fi.
- **Segurança no meio do culto:** a tela não apaga, fechar pede confirmação e, se o computador desligar, o programa
  volta ao ponto em que estava.

O ícone **?**, no topo do programa, abre um guia por assunto e a lista de atalhos.

## Atualizar

O programa avisa quando sai uma versão nova, baixa e instala por ali mesmo, sem voltar a esta página. Para conferir na hora, abra **Sobre o Sigelo
Presenter > Verificar atualização**. O que mudou em cada versão aparece no próprio aviso.

## Seus arquivos

Músicas locais, temas, programações e mídias ficam no computador, em uma pasta separada do programa. Atualizar ou
desinstalar não apaga nada.

| Sistema | Pasta |
| --- | --- |
| Windows | `%LOCALAPPDATA%\SigeloPresenter` |
| macOS | `~/Library/Application Support/SigeloPresenter` |
| Linux | `~/.local/share/SigeloPresenter` |

## Ajuda

- **Um vídeo não abre ou algo falhou:** em **Sobre o Sigelo Presenter**, clique em **Salvar registro de erros** e envie o
  arquivo junto com a mensagem. Ele não guarda letras nem senhas.
- **Contato:** [sigelo.cloud/contact](https://sigelo.cloud/contact)

Este repositório guarda só os instaladores.
