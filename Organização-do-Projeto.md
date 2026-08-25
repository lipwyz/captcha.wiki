# Pastas na Godot

Dentro da godot estão 3 grandes pastas: **Assets, Scene, _Debug**


```mermaid
kanban
  Assets
    [Arquivos de arte]
    [Gifs: Nodos com os gifs]
  Scene
    [Nodos em geral]
    [Scripts]
    [Cena Principal]
    [Navegador]
    [Mini Games]
  _Debug
    [Coisas que vão ficar somente na godot durante a criação do projeto]
    [Idealmente não deve estar presente no jogo compilado]
```

<!-- -------------------------------------------------------------------------- Pasta Scene -->
# Pasta Scene

Contêm os **Nodes** e o **Funcionamento do Jogo em geral**

<!-- -------------------------------------- Main -->
<details open>
<summary>Main</summary>

## Main

### Menu Inicial
Nodo inicial do jogo (com o menu de começar, configurações, sair)

### Game
Nodo com o cena do jogo em si (navegador, área de trabalho, gerenciador da partida, etc)

</details>

<!-- -------------------------------------- Mini Games -->
<details open>
<summary>Mini Games</summary>

## Mini Games

Script de definição do MiniGameRes (Resource que identifica o mini game - definições da aba e conteúdo mostrado na aba)

Orientações para os arquivos do mini game:
------
+ Cada Mini Game tem uma pasta com o seu nome 
  - Somente o nome do mini game
  - Letra inicial Maiúscula (e também para concatenar palavras)
  - **Ex: `CorridaKart`**
+ Tentar manter **somente o MiniGameRes e o Nodo principal do mini game** de arquivos dentro da pasta
  - MiniGameRes nomeado como `miniGameNomeJogo.tres`
  - Nodo do mini game nomeado como `mini_game_nome_jogo.tscn`
  - Criar outras pastas dentro da pasta do mini game para manter essa organização

> #### **!! IMPORTANTE !!**
> 
> Para o mini game estar presente no jogo, tem que ser adicionado a lista de mini games.
> 
> Adicionar o **MiniGameRes** dentro da `lista_mini_games_res.tres` na pasta `Scene/Gerenciador de Jogo`
___
</details>

<!-- -------------------------------------- Navegador -->
<details>
<summary>Navegador, Área de Trabalho, Sites</summary>

## Abobe Site

Página do navegador do site da Abobe.
> Inicio do jogo até o momento

## Área de Trabalho

Área de Trabalho do computador, como se fosse o desktop, ou a primeira coisa que você veria ao ligar o PC


## Navegador

### Aba

Ícone da aba que aparece no topo do navegador

### Navegador

Controle do Navegador em si (criação de abas, troca de abas, mostrar e fechar o navegador na área de trabalho).

Gerência o conteúdo ao trocar de aba (lidar com conteúdo das abas minimizadas).

Junção do **Navegador Controles** com **Navegador Conteúdo**.

#### Navegador Controles

Todos os controles do navegador (basicamente tudo que não é o conteúdo mostrado da página).
Contêm as abas, 3 botões (de min, max, fechar), endereço do site, etc.

#### Navegador Conteúdo

Basicamente o *panel* que segura o conteúdo de uma página.

> Paulo devia olhar o código desse navegador conteúdo

----

O produto final do navegador é algo semelhante a essa imagem.

Sendo o *Window* o equivalente ao **Navegador Conteúdo**

![navegador partes](https://coronite.net/assets/img/web-development/lesson1/1-2.jpg)

</details>

<!-- -------------------------------------- Gerenciamento -->
<details>
<summary>Gerenciamento Jogo</summary>

## Gerenciador de Jogo

Nodo e sub-nodos que gerenciam o funcionamento da partida.

> #### **!! IMPORTANTE !!**
>
> Contêm `lista_mini_games_res.tres` com os **MiniGameRes** dos mini games que vão ser chamados durante a partida.
>
> Contêm `lista_anuncios.tres` com a lista de `ImagemAnucio` que vão aparecer dentro dos pop ups durante a partida.
>
> Contêm `GerenciadorGlobal.gd` dentro da pasta `scripts`

## Anúncios

Cena do **Pop Up do anúncio**. Janela que contém a sprite (gif) do anúncio que vai aparecer na tela.

Script da classe `ImagemAnucio`, que o nodo que pai da cena precisa ter para ser mostrado corretamente dentro do **Pop Up do anúncio**. 

> #### **!! IMPORTANTE !!**
>
> Para adicionar uma nova "imagem" na partida, a cena com o nodo pai do tipo `ImagemAnucio` deve ser adicionado a lista de anúncios.
>
> Adicionar a cena com nodo pai do tipo `ImagemAnucio` dentro da `lista_anuncios.tres` na pasta `Scene/Gerenciador de Jogo`

</details>