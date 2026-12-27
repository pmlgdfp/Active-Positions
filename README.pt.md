# Active Positions

Posições ligadas e as frequências delas.

[English](README.md) · **Português** · [Descarregar](download) · [Manual em PDF](manual/Active-Positions-Manual-PT.pdf)

![Active Positions](images/active-positions.png)

## Instalar e usar, em resumo

1. Descarrega [`Active-Positions-Setup.exe`](download/Active-Positions-Setup.exe?raw=true), fecha o EuroScope e abre o instalador. Escolhe a pasta **Plugins** do pacote da tua vACC.
2. Abre o EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **Active-Positions.dll**. Na mesma janela, passa os teus ecrãs para a lista **Allowed to draw on types**.
3. A janela aparece no radar. Escreve `.LFRPOS` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

## Introdução

### O que é

A janela **Active Positions** mostra a tua posição, as que estão à tua volta e as outras do teu país, com as frequências.

### Para que serve

- Dar a frequência certa ao piloto.
- Ver quem está ligado.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, na pasta [`download`](download). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Active-Positions-Setup.exe`](download/Active-Positions-Setup.exe?raw=true) | Instalador. É a maneira mais fácil. |
| [`Active-Positions.zip`](download/Active-Positions.zip?raw=true) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Active-Positions.dll`](download/Active-Positions.dll?raw=true) | Só o plugin. |

### Com o instalador

1. Fecha o EuroScope.
2. Abre **Active-Positions-Setup.exe**. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim.

### À mão

1. Fecha o EuroScope.
2. Copia **Active-Positions.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Active-Positions.dll**.
3. Clica em **Active Positions** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** fecha o EuroScope e instala por cima, ou troca o **Active-Positions.dll** pelo novo. As posições das janelas ficam guardadas.

**Tirar:** em **OTHER SET** > **Plug-ins...**, escolhe **Active Positions**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava: nenhum ficheiro dele é mudado.

## A janela

### A janela Active Positions

![A janela Active Positions](images/active-positions-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Barra de título: arrasta-a para mudar a janela de sítio. O quadrado da direita fecha. |
| **2** | **FREQ**: frequência. |
| **3** | **Name**: posição ligada. |

### De onde vem a lista

| O que se vê | Significado |
|---|---|
| Ao alcance do teu radar | Do EuroScope, na hora. |
| Mais longe, no mesmo país | Da rede VATSIM, de 15 em 15 ou de 30 em 30 segundos. |

## Passo a passo

### Abrir e fechar

1. Escreve `.LFRPOS` e carrega em <kbd>Enter</kbd>. A janela aparece.
2. Arrasta a barra de título para o sítio onde a queres.
3. Da próxima vez abre no mesmo sítio, aberta ou fechada como a deixaste.

### Ao ligares

1. A tua posição aparece logo na lista.
2. A frequência da tua posição fica logo marcada como primária, se ainda não houver nenhuma. É a que está na lista de frequências do EuroScope com o teu indicativo.
3. Se vires `---.---`, essa lista não tem o teu indicativo: escolhe a frequência primária à mão.

> [!NOTE]
> As estações de ATIS e os observadores não entram na lista.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRPOS` | Abre ou fecha a janela. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Active-Positions/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `mod199.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Active-Positions
```

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
