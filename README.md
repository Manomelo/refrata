# Refrata

O Refrata separa uma música em seis faixas: voz, bateria, baixo, guitarra, piano e outros. Serve para estudar um instrumento, tocar por cima da gravação sem ele, tirar a voz ou só ouvir melhor o que cada um está fazendo.

**[Baixar o Refrata para Windows](https://github.com/Manomelo/refrata/releases/latest/download/Setup.exe)** (27 MB)

![A tela do Refrata com as seis faixas de uma música separadas](imagens/faixas.png)

## O que dá para fazer

Solte uma música na janela (mp3, wav, flac, ogg, m4a ou aiff) e espere a separação. Depois você pode:

- desligar faixas, deixar só algumas tocando (Solo) e mudar o volume de cada uma;
- mudar o BPM, da metade ao dobro, sem alterar o tom, para tirar um trecho difícil mais devagar;
- ver o tom da música em cifra, como Em ou G, e mudar em até 6 semitons sem alterar a velocidade;
- repetir um trecho sem parar, para treinar;
- selecionar várias faixas e ligar o Solo ou desligar todas de uma vez;
- salvar a música separada em uma pasta de projeto, para abrir depois sem esperar a separação;
- salvar a mistura do jeito que está tocando, as faixas em arquivos separados ou só um pedaço de uma delas.

Para repetir um trecho, arraste o mouse na onda para marcar e aperte L. Aperte L de novo para parar de repetir. Para salvar um pedaço, marque do mesmo jeito e clique com o botão direito na faixa. As misturas e as faixas são salvas em wav.

A mudança de tom não vale para a bateria, que fica como na gravação. Quanto maior a mudança, mais artificial a voz fica.

| Tecla | O que faz |
|---|---|
| Espaço | toca e pausa |
| L | repete o trecho marcado |
| S | liga ou desliga o Solo das faixas selecionadas |
| M | desliga ou liga as faixas selecionadas |

Para selecionar, clique no nome da faixa. Ctrl e clique junta ou tira uma, e Shift e clique pega todas até ela. Solar uma faixa tira o Solo das outras; para ouvir várias em Solo, selecione o grupo e aperte S.

Um projeto guarda também os volumes, o BPM e o tom, e abre em cerca de 1 segundo. Uma música de 4min34 ocupa uns 340 MB.

As 8 últimas músicas e projetos ficam em "Músicas recentes", no menu inicial.

A separação acontece no seu computador. A música não é enviada para lugar nenhum, e depois de instalado o programa funciona sem internet.

## O que o computador precisa ter

- Windows 10 ou 11 de 64 bits (testado só no 11).
- Uns 430 MB livres no disco.
- De preferência, uma placa de vídeo com uns 4 GB de memória livre.

Em uma RTX 2060, uma música de 4min35 leva menos de 2 minutos.

Sem uma placa boa, ligue "Usar o processador" na tela inicial ou marque essa opção na instalação. Funciona, só que bem mais devagar: uma música pode passar de 15 minutos.

## Instalação

Abra o `Setup.exe` e siga as telas. Ele não pede senha de administrador. Durante a instalação é baixado o modelo que faz a separação (353 MB), então é preciso ter internet nessa hora.

O programa não tem assinatura digital, e por isso o Windows pode mostrar um aviso azul dizendo que protegeu o computador. Clique em "Mais informações" e depois em "Executar assim mesmo". Se quiser conferir o arquivo antes, o SHA256 está na página de cada [versão](https://github.com/Manomelo/refrata/releases).

Para atualizar, baixe o `Setup.exe` novo e instale por cima. O modelo não é baixado de novo. Para remover, use a lista de aplicativos do Windows.

## Limites

A separação não é perfeita. Às vezes sobra um pouco de um instrumento na faixa do outro. O que não é voz, bateria, baixo, guitarra nem piano vai para "outros".

O BPM é detectado pela bateria e pode aparecer como o dobro ou a metade do que você espera. Isso não atrapalha a mudança de velocidade.

O tom também pode sair errado, principalmente em trechos curtos. Nos testes, acertou 7 de 9 músicas. Quando dois tons quase empatam, aparecem os dois.

## Uso pessoal

A separação usa o modelo BS-RoFormer SW, baixado [desta página](https://huggingface.co/elicwhite/bs-roformer-sw-6stem-onnx). Os pesos dele não têm autor nem licença conhecidos, então use o Refrata só para fins pessoais. Os direitos das músicas continuam sendo de quem as gravou.

Este repositório tem só o programa pronto, sem o código. Se algo der errado, abra uma [issue](https://github.com/Manomelo/refrata/issues) contando o que aconteceu e qual é a sua placa de vídeo.

A janela é feita com [Slint](https://slint.dev).
