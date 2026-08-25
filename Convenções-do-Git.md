# Convenções do Git

> [!Note]
> A ser preenchido

## Criar um mini game

Criar uma nova branch partindo da Main.

### Padrões de Commits

> [!IMPORTANT]
> <ins>**Não é obrigatório**</ins> manter um padrão nas mensagens dos commits.

> Mas se quiser deixar *bonitinho...*

Devem existir mais padrões de commits por ai, mas o principal é o **Conventional Commits**.

Links para a explicação [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/) e a [lista de tipos](https://github.com/iuricode/padroes-de-commits#tipo-e-descri%C3%A7%C3%A3o-)

Basicamente a ideia é ter um padrão colocar na **mensagem do commit** (Summary no github desktop, vulgo único campo obrigatório do commit) 

Colocando um **tipo** (como uma "tag") antes de dizer sobre o q é o commit.

___
`tipo: mensagem`

Então em vez de ter a mensagem `Adiciona nova tela inicial`, ficaria

`feat: Adiciona nova tela inicial`

Exemplos:

`fix: Corrige botão de sair não clicavel`

`refactor: Renomea item para objeto no personagem.gd`
___

#### Tipos mais importantes são:

- `feat`- **novo recurso**.

- `fix` - **solucionando um problema** (bug fix).

- `docs` **mudanças na documentação**.

- `perf` - melhor **performance** (melhorando o código já existente).

- `style` - alterando a **formatações de código**, mas não alterando o funcionamento.

- `refactor` - **refatorações que não alterem sua funcionalidade**, alterações em como o parte do código funciona, mas que não adiciona nem corrige coisas (renomear coisas, mudar linhas de código de lugar, trocar pastas, etc).

- `cleanup` - remover código desnecessários (por legibilidade).

- `remove` - exclusão de arquivos, diretórios ou funcionalidades obsoletas ou não utilizadas.

Tirados dessa [lista de tipos](https://github.com/iuricode/padroes-de-commits#tipo-e-descri%C3%A7%C3%A3o-).

#### Outras Regrinhas:

A mensagem deve completar a frase: "Se aplicado, este commit irá..." (no imperativo, sem usar o passado).

Existem mais outras regrinhas, mas para esse projeto não é realmente necessário. **O principal é `tipo:` antes da descrição do commit**.

## Juntar no projeto (Merge)

Dar rebase, depois fazer um PR para a Main.
