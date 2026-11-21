# Respostas --- Módulo 01 --- Git --- Prática

## Repositório

-   Projeto: `lanchonete-beira-rio`
-   Repositório: https://github.com/KlismanAmiden/lanchonete-beira-rio
-   Arquivo principal utilizado na prática: `cardapio.txt`

------------------------------------------------------------------------

## Lab 0 --- Antes de tudo: navegando pelo terminal no Windows

Foi criada a pasta do projeto, criado o `cardapio.txt`, criada a
`pasta-teste` com o arquivo `tem.txt` e, depois, os arquivos de teste
foram removidos.

Comandos registrados:

``` text
cd
dir
mkdir lanchonete-beira-rio
cd lanchonete-beira-rio
type nul > cardapio.txt
dir
mkdir pasta-teste
cd pasta-teste
type nul > tem.txt
cd ..
del pasta-teste\tem.txt
rmdir pasta-teste
```

------------------------------------------------------------------------

## Lab 1 --- Fundamentos e primeiros commits

O repositório foi inicializado e o `cardapio.txt` foi adicionado ao
controle de versão.

O primeiro commit registrado foi:

``` text
325fded feat: adicionar cardapio inicial
```

Depois foi criado o segundo commit:

``` text
34c3d9e arruma coisa
```

O histórico registrado com `git log --oneline` foi:

``` text
34c3d9e (HEAD -> main) arruma coisa
325fded feat: adicionar cardapio inicial
```

Comandos:

``` text
git init
git status
git add cardapio.txt
git commit -m "feat: adicionar cardapioinicial"
git add .
git commit -m "arruma coisa"
git log --oneline
```

------------------------------------------------------------------------

## Lab 2 --- Branch

Foi criada a branch:

``` text
feature/cardapio-bebidas
```

Nela foi criado o commit:

``` text
ab9322e feat: adicionar secao de bebidas ao cardapio
```

Comandos:

``` text
git branch feature/cardapio-bebidas
git switch feature/cardapio-bebidas
git add cardapio.txt
git commit -m "feat: adicionar secao debebidas ao cardapio"
git branch
```

------------------------------------------------------------------------

## Lab 3 --- Remote, fetch/pull/push

O remote utilizado foi:

``` text
origin  https://github.com/KlismanAmiden/lanchonete-beira-rio.git (fetch)
origin  https://github.com/KlismanAmiden/lanchonete-beira-rio.git (push)
```

A `main` e a branch `feature/cardapio-bebidas` foram enviadas para o
GitHub.

Comandos:

``` text
git remote add origin https://github.com/KlismanAmiden/lanchonete-beira-rio.git
git remote -v
git branch
git push -u origin main
git switch feature/cardapio-bebidas
git push -u origin feature/cardapio-bebidas
```

------------------------------------------------------------------------

## Lab 4 --- Merge

A branch de bebidas foi integrada à `main`.

O merge registrado foi `Fast-forward`, chegando ao commit:

``` text
ab9322e feat: adicionar secao de bebidas ao cardapio
```

O histórico registrado foi:

``` text
* ab9322e (HEAD -> main, origin/main, origin/feature/cardapio-bebidas, feature/cardapio-bebidas) feat: adicionar secao de bebidas ao cardapio
* 34c3d9e arruma coisa
* 325fded feat: adicionar cardapio inicial
```

Comandos:

``` text
git switch main
git merge feature/cardapio-bebidas
git push
git log --graph --oneline
```

------------------------------------------------------------------------

## Lab 5 --- Gerando e resolvendo um conflito

Foram criadas as branches:

``` text
ajuste-preco-main
ajuste-preco-feature
```

Os commits das duas alterações de preço foram:

``` text
f95befa fix: corrigir preco do lanche principal
566be44 fix: atualizar preco do lanche principal
```

Depois o conflito foi resolvido e foi criado:

``` text
1b077e3 merge: resolver conflitode preco do lanche principal
```

Comandos registrados:

``` text
git switch main
git branch ajuste-preco-main
git switch ajuste-preco-main
git branch
git add cardapio.txt
git commit -m "fix: corrigir preco do lanche principal"
git switch main
git branch ajuste-preco-freature main
git switch ajuste-preco-freature
git add cardapio.txt
git commit -m "fix: atualizar preco do lanche principal"
git switch main
git reset --hard ab9322e
git branch -m ajuste-preco-freature ajuste-preco-feature
git merge ajuste-preco-main
git merge ajuste-preco-feature
git add cardapio.txt
git commit -m "merge: resolver conflitode preco do lanche principal"
git push
git branch
```

------------------------------------------------------------------------

## Lab 6 --- Rebase

Foi criada a branch:

``` text
feature/sobremesas
```

Foi criado o commit inicial:

``` text
1bc6825 feat: adicionar sobremesas ao cardapio
```

Depois da alteração na `main`:

``` text
3be57c0 feat: adicionar novo nomea lanchonete
```

foi executado o rebase.

Após o rebase, o commit da sobremesa passou a ser:

``` text
f0c1d55 feat: adicionar sobremesas ao cardapio
```

O histórico registrado foi:

``` text
f0c1d55 (HEAD -> feature/sobremesas) feat: adicionar sobremesas ao cardapio
3be57c0 (main) feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) merge: resolver conflito de preco do lanche principal
...
```

Comandos:

``` text
git branch feature/sobremesas
git switch feature/sobremesas
git add cardapio.txt
git commit -m "feat: adicionar sobremesas ao cardapio"
git switch main
git add cardapio.txt
git commit -m "feat: adicionar novo nomea lanchonete"
git switch feature/sobremesas
git rebase main
git log --oneline feature/sobremesas
```

------------------------------------------------------------------------

## Lab 7 --- Reset, Restore e Revert

O `revert` foi praticado sobre o commit:

``` text
34c3d9e arruma coisa
```

O comando utilizado foi:

``` text
git revert 34c3d9e
```

O revert gerou conflito, que foi resolvido com `git add cardapio.txt` e
finalizado com:

``` text
git revert --continue
```

O commit criado foi:

``` text
505a240 Revert "arruma coisa"
```

Também foi praticado `restore`:

``` text
git restore --staged cardapio.txt
git restore cardapio.txt
```

O `reset --hard` também aparece no terminal em dois momentos:

``` text
git reset --hard ab9322e
git reset --hard HEAD~1
```

Depois do segundo `reset --hard`, o `reflog` mostrou o movimento do
`HEAD`, permitindo recuperar a referência com:

``` text
git reset --hard 505a240
```

A diferença observada na prática é que o `reset` move a referência da
branch, enquanto o `revert` registra a reversão como um novo commit. O
`restore` foi utilizado para retirar alterações do arquivo.

------------------------------------------------------------------------

## Lab 8 --- Stash

Foi utilizado `git stash` para guardar alterações temporárias na branch
`feature/sobremesas`.

Depois foi feita uma alteração na `main`:

``` text
e438c8d chore: atualizar preco da agua
```

Ao retornar para `feature/sobremesas`, foi executado:

``` text
git stash pop
```

O terminal registrou a remoção do item do stash:

``` text
Dropped refs/stash@{0} (e96529a3b56f630e4d2480642a84e292a07aa5e3)
```

O conteúdo da seção de promoções utilizado na prática foi:

``` text
Promoções
Combo Lanche + Bebida - R$ 20,00
Combo Família - R$ 35,00
```

Comandos:

``` text
git stash
git stash
git switch main
git add cardapio.txt
git commit -m "chore: atualizar preco da agua"
git switch feature/sobremesas
git stash pop
```

------------------------------------------------------------------------

## Lab 9 --- Histórico e Reflog

Foram utilizados:

``` text
git log --oneline
git log --oneline --graph --all
git log --stat -3
git reset --hard HEAD~1
git reflog
```

O `reflog` registrou, entre outros movimentos:

``` text
f0c1d55 HEAD@{0}: reset: moving to HEAD~1
505a240 HEAD@{1}: checkout: moving from main to feature/sobremesas
e438c8d (main) HEAD@{2}: commit: chore: atualizar preco da agua
```

A referência recuperada depois foi:

``` text
git reset --hard 505a240
```

------------------------------------------------------------------------

## Lab 10 --- Tags

Foi criada a tag anotada:

``` text
v1.0.0
```

com a mensagem:

``` text
Lancamento oficial do cardapio
```

Depois ela foi enviada ao GitHub.

Comandos:

``` text
git switch main
git tag -a v1.0.0 -m "Lancamento oficial do cardapio"
git push origin v1.0.0
```

O terminal confirmou:

``` text
* [new tag]         v1.0.0 -> v1.0.0
```

No histórico, a tag aparece associada ao commit:

``` text
e438c8d (tag: v1.0.0) chore: atualizar preco da agua
```

------------------------------------------------------------------------

## Lab 11 --- Conventional Commits

Foram registrados commits com mensagens seguindo e não seguindo o
padrão.

Exemplos reais do histórico:

``` text
325fded feat: adicionar cardapio inicial
34c3d9e arruma coisa
ab9322e feat: adicionar secao de bebidas ao cardapio
f95befa fix: corrigir preco do lanche principal
566be44 fix: atualizar preco do lanche principal
1b077e3 merge: resolver conflitode preco do lanche principal
1bc6825 feat: adicionar sobremesas ao cardapio
3be57c0 feat: adicionar novo nomea lanchonete
505a240 Revert "arruma coisa"
e438c8d chore: atualizar preco da agua
```

Três mensagens reais que poderiam ser melhoradas são:

``` text
34c3d9e arruma coisa
3be57c0 feat: adicionar novo nomea lanchonete
1b077e3 merge: resolver conflitode preco do lanche principal
```

A análise foi feita sobre os commits que realmente aparecem no
histórico.

------------------------------------------------------------------------

## Lab 12 --- Pull Request e Code Review

Foi criada a branch:

``` text
feature/secao-contato
```

Foi criado:

``` text
59936a1 feat: adicionar contato ao cardapio
```

A branch foi enviada ao GitHub e depois o Pull Request foi integrado
pela interface.

O merge registrado no histórico foi:

``` text
ea99037 Merge pull request #1 from KlismanAmiden/feature/secao-contato
```

Comandos registrados:

``` text
git branch feature/secao-contato
git switch feature/secao-contato
git add cardapio.txt
git commit -m "feat: adicionar contato ao cardapio"
git push -u origin feature/secao-contato
git switch main
git pull
git switch main
```

------------------------------------------------------------------------

## Lab 13 --- Git Flow x Trunk Based

Depois da sincronização com a `main`, foi criada a branch:

``` text
develop
```

Comandos:

``` text
git switch main
git pull
git branch develop
git switch develop
```

No Git Flow, a `develop` participa de um fluxo com branches de feature,
release e hotfix, mantendo a `main` como linha de produção.

No Trunk Based Development, o trabalho fica concentrado em uma linha
principal, utilizando branches de vida curta.

Para um projeto pequeno como o da lanchonete, o fluxo mais simples tende
a ser mais adequado, pois reduz a quantidade de branches permanentes e a
complexidade do processo.

------------------------------------------------------------------------

## Lab 14 --- Cherry-pick

Na `develop` foi criado:

``` text
d47a007 fix: corrigir preco incorreto de item critico
```

Depois esse commit foi aplicado na `main` com:

``` text
git cherry-pick d47a007
```

Na `main`, o cherry-pick gerou:

``` text
e4eeb74 fix: corrigir preco incorreto de item critico
```

O histórico mostrou a correção nas duas linhas:

``` text
e4eeb74 (HEAD -> main) fix: corrigir preco incorreto de item critico
...
d47a007 (HEAD -> develop) fix: corrigir preco incorreto de item critico
```

Comandos:

``` text
git switch develop
git add cardapio.txt
git commit -m "fix: corrigir preco incorreto de item critico"
git switch main
git cherry-pick d47a007
git log --oneline
git switch develop
git log --oneline
git switch main
```

------------------------------------------------------------------------

## Lab 15 --- Bisect

Foram criados três commits na `main` antes do bisect:

``` text
b29f938 chore: adicionar horario de funcionamento
cbf4a01 chore: atualizar formas de pagamento
8df56d9 feat: adicionar informacao de delivery
```

Depois foi utilizado:

``` text
git bisect start
git bisect bad
git bisect good 325fded
git bisect good
git bisect good
git bisect good
git bisect bad
git bisect reset
```

O Git identificou como primeiro commit ruim:

``` text
cbf4a017f6fda62a0c1c2b3e448ae93835cce7c4
```

correspondente a:

``` text
cbf4a01 chore: atualizar formas de pagamento
```

------------------------------------------------------------------------

## Lab 16 --- Worktree

Foi criada uma worktree para a branch `hotfix`:

``` text
git worktree add -b hotfix ../lanchonete-hotfix main
```

A nova pasta foi acessada e seu estado foi consultado com:

``` text
cd ..\lanchonete-hotfix
git status
```

O histórico compartilhado foi consultado depois na pasta principal:

``` text
cd ..\lanchonete-beira-rio
git log --oneline
```

O histórico mostrou a referência:

``` text
8df56d9 (HEAD -> main, hotfix) feat: adicionar informacao de delivery
```

------------------------------------------------------------------------

## Lab 17 --- Hooks

Foi executado um commit após adicionar o conteúdo ao `cardapio.txt`:

``` text
git add cardapio.txt
git commit -m "chore: atualizar cardapio"
```

O hook bloqueou a tentativa quando havia `TODO`.

Depois, após a remoção do `TODO`, o commit passou:

``` text
b3f7816 chore: atualizar cardapio
```

A execução que passou foi:

``` text
git add cardapio.txt
git commit -m "chore: atualizar cardapio"
```

------------------------------------------------------------------------

## Lab 18 --- Git + CI/CD

Este laboratório é sobre a relação entre Git e CI/CD. **O repositório

No material da prática, o exemplo de workflow analisado pertence à
trilha, A explicação solicitada é sobre a diferença
entre um workflow acionado por:

``` yaml
on:
  push:
    branches: [main]
```

e um workflow que utiliza tags de versão, por exemplo:

``` text
v*.*.*
```

No primeiro caso, o gatilho pode ocorrer a cada push na `main`. Em um
fluxo baseado em tags, a execução pode representar uma publicação
oficial associada a uma versão.


------------------------------------------------------------------------

# Exercícios complementares

## Learn Git Branching

O progresso salvo foi:

``` text
lgb:eyJpbnRybzEiOnsicyI6MSwiYiI6MH0sImludHJvMiI6eyJzIjoxLCJiIjoxfSwiaW50cm8zIjp7InMiOjEsImIiOjB9LCJpbnRybzQiOnsicyI6MSwiYiI6MH0sInJhbXB1cDEiOnsicyI6MSwiYiI6MX0sInJhbXB1cDIiOnsicyI6MSwiYiI6MX0sInJhbXB1cDMiOnsicyI6MSwiYiI6MH19
```

------------------------------------------------------------------------

## Material em vídeo

Depois de assistir aos vídeos, o conceito que ficou mais claro para mim
foi o **fluxo de três estados do Git**. Entendi melhor que uma alteração
não vai diretamente para o histórico quando modifico um arquivo.
Primeiro ela fica no estado modificado, depois utilizo `git add` para
colocá-la no staging e, somente após executar `git commit`, essa
alteração é registrada no histórico do projeto. Isso ajudou a entender
melhor como o Git organiza e controla as alterações feitas durante o
desenvolvimento.

------------------------------------------------------------------------

# Comandos registrados no Prompt de Comando

Microsoft Windows [versão 10.0.26300.9974]
(c) Microsoft Corporation. Todos os direitos reservados.

C:\Users\Wkkli>cd
C:\Users\Wkkli

C:\Users\Wkkli>dir
 O volume na unidade C é OS
 O Número de Série do Volume é 78B4-ECD8

 Pasta de C:\Users\Wkkli

19/11/2026  17:25    <DIR>          .
29/08/2026  18:32    <DIR>          ..
09/09/2026  18:54    <DIR>          .antigravity-ide
02/09/2026  18:03    <DIR>          .aws
16/11/2026  22:33               372 .bash_history
30/08/2026  18:51    <DIR>          .cache
03/09/2026  12:03    <DIR>          .config
04/10/2026  14:43    <DIR>          .copilot
23/09/2026  07:37    <DIR>          .docker
09/09/2026  18:54    <DIR>          .gemini
16/11/2026  22:04    <DIR>          .ghcp-appmod
30/08/2026  11:45    <DIR>          .ghcp-appmod-java
30/08/2026  21:27                91 .gitconfig
03/09/2026  15:37    <DIR>          .junie
02/09/2026  19:22    <DIR>          .kiro
03/09/2026  15:35    <DIR>          .local
30/08/2026  13:01    <DIR>          .m2
30/08/2026  12:11               176 .packettracer
19/11/2026  17:25                 7 .python_history
30/08/2026  11:45    <DIR>          .redhat
30/08/2026  17:47    <DIR>          .sonar
14/09/2026  06:55    <DIR>          .sonarlint
21/09/2026  21:02               156 .testcontainers.properties
29/08/2026  21:38    <DIR>          .vscode
29/08/2026  21:38    <DIR>          .vscode-shared
29/08/2026  19:11    <DIR>          ansel
30/08/2026  12:11    <DIR>          Cisco Packet Tracer 9.0.0
29/08/2026  18:20    <DIR>          Contacts
29/08/2026  19:17    <DIR>          CrossDevice
09/09/2026  18:51    <DIR>          Documents
19/11/2026  17:07    <DIR>          Downloads
29/08/2026  18:20    <DIR>          Favorites
30/08/2026  19:03    <DIR>          IdeaProjects
29/08/2026  18:20    <DIR>          Links
29/09/2026  18:09    <DIR>          Music
20/11/2026  16:29    <DIR>          OneDrive
29/08/2026  23:10    <DIR>          Postman
29/08/2026  18:20    <DIR>          Saved Games
29/08/2026  18:32    <DIR>          Searches
29/09/2026  18:09    <DIR>          Videos
               5 arquivo(s)            802 bytes
              35 pasta(s)   262.736.826.368 bytes disponíveis

C:\Users\Wkkli>mkdir lanchonete-beira-rio

C:\Users\Wkkli>cd lanchonete-beira-rio

C:\Users\Wkkli\lanchonete-beira-rio>type nul > cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>

C:\Users\Wkkli\lanchonete-beira-rio>dir
 O volume na unidade C é OS
 O Número de Série do Volume é 78B4-ECD8

 Pasta de C:\Users\Wkkli\lanchonete-beira-rio

20/11/2026  17:31    <DIR>          .
20/11/2026  17:30    <DIR>          ..
20/11/2026  17:33                15 cardapio.txt
               1 arquivo(s)             15 bytes
               2 pasta(s)   262.729.994.240 bytes disponíveis

C:\Users\Wkkli\lanchonete-beira-rio>mkdir pasta-teste

C:\Users\Wkkli\lanchonete-beira-rio>cd pasta-teste

C:\Users\Wkkli\lanchonete-beira-rio\pasta-teste>type nul > tem.txt

C:\Users\Wkkli\lanchonete-beira-rio\pasta-teste>cd
C:\Users\Wkkli\lanchonete-beira-rio\pasta-teste

C:\Users\Wkkli\lanchonete-beira-rio\pasta-teste>del pasta-teste\tem.txt
O sistema não pode encontrar o arquivo especificado.

C:\Users\Wkkli\lanchonete-beira-rio\pasta-teste>cd ..

C:\Users\Wkkli\lanchonete-beira-rio>del pasta-teste\tem.txt

C:\Users\Wkkli\lanchonete-beira-rio>rmdir pasta-teste

C:\Users\Wkkli\lanchonete-beira-rio>git init
Initialized empty Git repository in C:/Users/Wkkli/lanchonete-beira-rio/.git/

C:\Users\Wkkli\lanchonete-beira-rio>git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        cardapio.txt

nothing added to commit but untracked files present (use "git add" to track)

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "feat: adicionar cardapioinicial"
[main (root-commit) 325fded] feat: adicionar cardapio inicial
 1 file changed, 1 insertion(+)
 create mode 100644 cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git add .

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "arruma coisa"
[main 34c3d9e] arruma coisa
 1 file changed, 6 insertions(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git log --online
fatal: unrecognized argument: --online

C:\Users\Wkkli\lanchonete-beira-rio>git log --oneline
34c3d9e (HEAD -> main) arruma coisa
325fded feat: adicionar cardapio inicial

C:\Users\Wkkli\lanchonete-beira-rio>git branch feature/cardapio-bebidas

C:\Users\Wkkli\lanchonete-beira-rio>git switch feature/cardapio-bebidas
Switched to branch 'feature/cardapio-bebidas'

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "feat: adicionar secao debebidas ao cardapio"
[feature/cardapio-bebidas ab9322e] feat: adicionar secao de bebidas ao cardapio
 1 file changed, 6 insertions(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git branche
git: 'branche' is not a git command. See 'git --help'.

The most similar command is
        branch

C:\Users\Wkkli\lanchonete-beira-rio>git branch
* feature/cardapio-bebidas
  main

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Switched to branch 'main'

C:\Users\Wkkli\lanchonete-beira-rio>git log --oneline
34c3d9e (HEAD -> main) arruma coisa
325fded feat: adicionar cardapio inicial

C:\Users\Wkkli\lanchonete-beira-rio>git remote add origin https://github.com/KlismanAmiden/lanchonete-beira-rio.git

C:\Users\Wkkli\lanchonete-beira-rio>git remote -v
origin  https://github.com/KlismanAmiden/lanchonete-beira-rio.git (fetch)
origin  https://github.com/KlismanAmiden/lanchonete-beira-rio.git (push)

C:\Users\Wkkli\lanchonete-beira-rio>git branch
  feature/cardapio-bebidas
* main

C:\Users\Wkkli\lanchonete-beira-rio>git push -u origin main
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 12 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (6/6), 540 bytes | 540.00 KiB/s, done.
Total 6 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/KlismanAmiden/lanchonete-beira-rio.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.

C:\Users\Wkkli\lanchonete-beira-rio>git switch feature/cardapio-bebidas
Switched to branch 'feature/cardapio-bebidas'

C:\Users\Wkkli\lanchonete-beira-rio>git push -u origin feature/cardapio-bebidas
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 12 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 396 bytes | 396.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'feature/cardapio-bebidas' on GitHub by visiting:
remote:      https://github.com/KlismanAmiden/lanchonete-beira-rio/pull/new/feature/cardapio-bebidas
remote:
To https://github.com/KlismanAmiden/lanchonete-beira-rio.git
 * [new branch]      feature/cardapio-bebidas -> feature/cardapio-bebidas
branch 'feature/cardapio-bebidas' set up to track 'origin/feature/cardapio-bebidas'.

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

C:\Users\Wkkli\lanchonete-beira-rio>git merge feature/cardapio-bebidas
Updating 34c3d9e..ab9322e
Fast-forward
 cardapio.txt | 7 ++++++-
 1 file changed, 6 insertions(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git push
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/KlismanAmiden/lanchonete-beira-rio.git
   34c3d9e..ab9322e  main -> main

C:\Users\Wkkli\lanchonete-beira-rio>git log --graph--oneline
fatal: unrecognized argument: --graph--oneline

C:\Users\Wkkli\lanchonete-beira-rio>git log --graph --oneline
* ab9322e (HEAD -> main, origin/main, origin/feature/cardapio-bebidas, feature/cardapio-bebidas) feat: adicionar secao de bebidas ao cardapio
* 34c3d9e arruma coisa
* 325fded feat: adicionar cardapio inicial

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Already on 'main'
Your branch is up to date with 'origin/main'.

C:\Users\Wkkli\lanchonete-beira-rio>git branch ajuste-preco-main

C:\Users\Wkkli\lanchonete-beira-rio>git switch ajuste-preco-main
Switched to branch 'ajuste-preco-main'

C:\Users\Wkkli\lanchonete-beira-rio>git branch
* ajuste-preco-main
  feature/cardapio-bebidas
  main

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "fix: corrigir preco do lanche principal"
[ajuste-preco-main f95befa] fix: corrigir preco do lanche principal
 1 file changed, 1 insertion(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

C:\Users\Wkkli\lanchonete-beira-rio>git branch ajuste-preco-freature main

C:\Users\Wkkli\lanchonete-beira-rio>git switch ahuste-preco-feature
fatal: invalid reference: ahuste-preco-feature

C:\Users\Wkkli\lanchonete-beira-rio>git switch ajuste-preco-feature
fatal: invalid reference: ajuste-preco-feature

C:\Users\Wkkli\lanchonete-beira-rio>git switch ajuste-preco-freature
Switched to branch 'ajuste-preco-freature'

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "fix: atualizar preco do lanche principal"
[ajuste-preco-freature 566be44] fix: atualizar preco do lanche principal
 1 file changed, 1 insertion(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

C:\Users\Wkkli\lanchonete-beira-rio>git merge ajuste-preco main
merge: ajuste-preco - not something we can merge

C:\Users\Wkkli\lanchonete-beira-rio>git merge ajuste-preco-freature
Updating ab9322e..566be44
Fast-forward
 cardapio.txt | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>

C:\Users\Wkkli\lanchonete-beira-rio>git switch mian
fatal: invalid reference: mian

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Already on 'main'
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

C:\Users\Wkkli\lanchonete-beira-rio>git reset --hard ab9322e
HEAD is now at ab9322e feat: adicionar secao de bebidas ao cardapio

C:\Users\Wkkli\lanchonete-beira-rio>git branch -m ajuste-preco-freature ajuste-preco-feature

C:\Users\Wkkli\lanchonete-beira-rio>git merge ajuste-preco-main
Updating ab9322e..f95befa
Fast-forward
 cardapio.txt | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git merge ajuste-preco-feature
Auto-merging cardapio.txt
CONFLICT (content): Merge conflict in cardapio.txt
Automatic merge failed; fix conflicts and then commit the result.

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "merge: resolver conflitode preco do lanche principal"
[main 1b077e3] merge: resolver conflito de preco do lanche principal

C:\Users\Wkkli\lanchonete-beira-rio>git push
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 12 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (7/7), 708 bytes | 708.00 KiB/s, done.
Total 7 (delta 3), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (3/3), completed with 1 local object.
To https://github.com/KlismanAmiden/lanchonete-beira-rio.git
   ab9322e..1b077e3  main -> main

C:\Users\Wkkli\lanchonete-beira-rio>git branch
  ajuste-preco-feature
  ajuste-preco-main
  feature/cardapio-bebidas
* main

C:\Users\Wkkli\lanchonete-beira-rio>git branch feature/sobremesas

C:\Users\Wkkli\lanchonete-beira-rio>git switch feature/sobremesa
fatal: invalid reference: feature/sobremesa

C:\Users\Wkkli\lanchonete-beira-rio>git switch feature/sobremesas
Switched to branch 'feature/sobremesas'

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "feat: adicionar sobremesas ao cardapio"
[feature/sobremesas 1bc6825] feat: adicionar sobremesas ao cardapio
 1 file changed, 5 insertions(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "feat: adicionar novo nomea lanchonete"
[main 3be57c0] feat: adicionar novo nomea lanchonete
 1 file changed, 1 insertion(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git switch feature/sobremesas
Switched to branch 'feature/sobremesas'

C:\Users\Wkkli\lanchonete-beira-rio>git rebase main
Successfully rebased and updated refs/heads/feature/sobremesas.

C:\Users\Wkkli\lanchonete-beira-rio>git log --oneline feature/sobremesas
f0c1d55 (HEAD -> feature/sobremesas) feat: adicionar sobremesas ao cardapio
3be57c0 (main) feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) merge: resolver conflito de preco do lanche principal
566be44 (ajuste-preco-feature) fix: atualizar preco do lanche principal
f95befa (ajuste-preco-main) fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) feat: adicionar secao de bebidas ao cardapio
34c3d9e arruma coisa
325fded feat: adicionar cardapio inicial

C:\Users\Wkkli\lanchonete-beira-rio>

C:\Users\Wkkli\lanchonete-beira-rio>git revert 34c3d9e
Auto-merging cardapio.txt
CONFLICT (content): Merge conflict in cardapio.txt
error: could not revert 34c3d9e... arruma coisa
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git revert --continue".
hint: You can instead skip this commit with "git revert --skip".
hint: To abort and get back to the state before "git revert",
hint: run "git revert --abort".
hint: Disable this message with "git config set advice.mergeConflict false"

C:\Users\Wkkli\lanchonete-beira-rio>git log --oneline
f0c1d55 (HEAD -> feature/sobremesas) feat: adicionar sobremesas ao cardapio
3be57c0 (main) feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) merge: resolver conflito de preco do lanche principal
566be44 (ajuste-preco-feature) fix: atualizar preco do lanche principal
f95befa (ajuste-preco-main) fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) feat: adicionar secao de bebidas ao cardapio
34c3d9e arruma coisa
325fded feat: adicionar cardapio inicial

C:\Users\Wkkli\lanchonete-beira-rio>git status
On branch feature/sobremesas
You are currently reverting commit 34c3d9e.
  (fix conflicts and run "git revert --continue")
  (use "git revert --skip" to skip this patch)
  (use "git revert --abort" to cancel the revert operation)

Unmerged paths:
  (use "git restore --staged <file>..." to unstage)
  (use "git add <file>..." to mark resolution)
        both modified:   cardapio.txt

no changes added to commit (use "git add" and/or "git commit -a")

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git revert --continue
hint: Waiting for your editor to close the file...
[feature/sobremesas 505a240] Revert "arruma coisa"
 1 file changed, 5 insertions(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git revert --continue
error: no cherry-pick or revert in progress
fatal: revert failed

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git revert --continue
error: no cherry-pick or revert in progress
fatal: revert failed

C:\Users\Wkkli\lanchonete-beira-rio>git status
On branch feature/sobremesas
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   cardapio.txt


C:\Users\Wkkli\lanchonete-beira-rio>git log --oneline
505a240 (HEAD -> feature/sobremesas) Revert "arruma coisa"
f0c1d55 feat: adicionar sobremesas ao cardapio
3be57c0 (main) feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) merge: resolver conflito de preco do lanche principal
566be44 (ajuste-preco-feature) fix: atualizar preco do lanche principal
f95befa (ajuste-preco-main) fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) feat: adicionar secao de bebidas ao cardapio
34c3d9e arruma coisa
325fded feat: adicionar cardapio inicial

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
error: Your local changes to the following files would be overwritten by checkout:
        cardapio.txt
Please commit your changes or stash them before you switch branches.
Aborting

C:\Users\Wkkli\lanchonete-beira-rio>git restore --staged cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git status
On branch feature/sobremesas
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   cardapio.txt

no changes added to commit (use "git add" and/or "git commit -a")

C:\Users\Wkkli\lanchonete-beira-rio>git restore cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git status
On branch feature/sobremesas
nothing to commit, working tree clean

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

C:\Users\Wkkli\lanchonete-beira-rio>git branch
  ajuste-preco-feature
  ajuste-preco-main
  feature/cardapio-bebidas
  feature/sobremesas
* main

C:\Users\Wkkli\lanchonete-beira-rio>git switch feature/sobremesas
Switched to branch 'feature/sobremesas'

C:\Users\Wkkli\lanchonete-beira-rio>git stash
No local changes to save

C:\Users\Wkkli\lanchonete-beira-rio>git stash
Saved working directory and index state WIP on feature/sobremesas: 505a240 Revert "arruma coisa"

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "chore: atualizar preco da agua"
[main e438c8d] chore: atualizar preco da agua
 1 file changed, 1 insertion(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git switch feature/sobremesas
Switched to branch 'feature/sobremesas'

C:\Users\Wkkli\lanchonete-beira-rio>git stash pop
On branch feature/sobremesas
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   cardapio.txt

no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (e96529a3b56f630e4d2480642a84e292a07aa5e3)

C:\Users\Wkkli\lanchonete-beira-rio>git log --oneline
505a240 (HEAD -> feature/sobremesas) Revert "arruma coisa"
f0c1d55 feat: adicionar sobremesas ao cardapio
3be57c0 feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) merge: resolver conflito de preco do lanche principal
566be44 (ajuste-preco-feature) fix: atualizar preco do lanche principal
f95befa (ajuste-preco-main) fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) feat: adicionar secao de bebidas ao cardapio
34c3d9e arruma coisa
325fded feat: adicionar cardapio inicial

C:\Users\Wkkli\lanchonete-beira-rio>git log --oneline --graph --all
* e438c8d (main) chore: atualizar preco da agua
| * 505a240 (HEAD -> feature/sobremesas) Revert "arruma coisa"
| * f0c1d55 feat: adicionar sobremesas ao cardapio
|/
* 3be57c0 feat: adicionar novo nomea lanchonete
*   1b077e3 (origin/main) merge: resolver conflito de preco do lanche principal
|\
| * 566be44 (ajuste-preco-feature) fix: atualizar preco do lanche principal
* | f95befa (ajuste-preco-main) fix: corrigir preco do lanche principal
|/
* ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) feat:adicionar secao de bebidas ao cardapio
* 34c3d9e arruma coisa
* 325fded feat: adicionar cardapio inicial

C:\Users\Wkkli\lanchonete-beira-rio>git log --stat -3
commit 505a240e218070a922e7ad08d5af87400bade7d8 (HEAD -> feature/sobremesas)
Author: KlismanAmiden <Wkklisman08@Gmail.com>
Date:   Fri Nov 20 19:26:15 2026 -0300

    Revert "arruma coisa"

    This reverts commit 34c3d9e77d5e1f86db68a119ebf26759d03dbea3.

 cardapio.txt | 6 +++++-
 1 file changed, 5 insertions(+), 1 deletion(-)

commit f0c1d55697bc6c6bbf8e44843421bd882542a765
Author: KlismanAmiden <Wkklisman08@Gmail.com>
Date:   Fri Nov 20 18:40:20 2026 -0300

    feat: adicionar sobremesas ao cardapio

 cardapio.txt | 6 +++++-
 1 file changed, 5 insertions(+), 1 deletion(-)

commit 3be57c093f3c516e4283285aa529c659e524caae
Author: KlismanAmiden <Wkklisman08@Gmail.com>
Date:   Fri Nov 20 18:43:20 2026 -0300

    feat: adicionar novo nomea lanchonete

 cardapio.txt | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git reset --hard HEAD~1
HEAD is now at f0c1d55 feat: adicionar sobremesas ao cardapio

C:\Users\Wkkli\lanchonete-beira-rio>git reflog
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{0}: reset: moving to HEAD~1
505a240 HEAD@{1}: checkout: moving from main to feature/sobremesas
e438c8d (main) HEAD@{2}: commit: chore: atualizar preco da agua
3be57c0 HEAD@{3}: checkout: moving from feature/sobremesas to main
505a240 HEAD@{4}: reset: moving to HEAD
505a240 HEAD@{5}: checkout: moving from main to feature/sobremesas
3be57c0 HEAD@{6}: checkout: moving from feature/sobremesas to main
505a240 HEAD@{7}: commit: Revert "arruma coisa"
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{8}: rebase (finish): returning to refs/heads/feature/sobremesas
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{9}: rebase (pick): feat: adicionar sobremesas ao cardapio
3be57c0 HEAD@{10}: rebase (start): checkout main
1bc6825 HEAD@{11}: checkout: moving from main to feature/sobremesas
3be57c0 HEAD@{12}: commit: feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) HEAD@{13}: checkout: moving from feature/sobremesas to main
1bc6825 HEAD@{14}: commit: feat: adicionar sobremesas ao cardapio
1b077e3 (origin/main) HEAD@{15}: checkout: moving from main to feature/sobremesas
1b077e3 (origin/main) HEAD@{16}: commit (merge): merge: resolver conflito de preco do lanche principal
f95befa (ajuste-preco-main) HEAD@{17}: merge ajuste-preco-main: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{18}: reset: moving to ab9322e
566be44 (ajuste-preco-feature) HEAD@{19}: checkout: moving from main to main
566be44 (ajuste-preco-feature) HEAD@{20}: merge ajuste-preco-freature: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{21}: checkout: moving from ajuste-preco-freature to main
566be44 (ajuste-preco-feature) HEAD@{22}: commit: fix: atualizar preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{23}: checkout: moving from main to ajuste-preco-freature
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{24}: checkout: moving from ajuste-preco-main to main
f95befa (ajuste-preco-main) HEAD@{25}: commit: fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{26}: checkout: moving from main to ajuste-preco-main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{27}: checkout: moving from main to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{28}: merge feature/cardapio-bebidas: Fast-forward
34c3d9e HEAD@{29}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{30}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{31}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{32}: commit: feat: adicionar secao de bebidas ao cardapio
34c3d9e HEAD@{33}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{34}: commit: arruma coisa
325fded HEAD@{35}: commit (initial): feat: adicionar cardapio inicial
(END)
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{8}: rebase (finish): returning to refs/heads/feature/sobremesas
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{9}: rebase (pick): feat: adicionar sobremesas ao cardapio
3be57c0 HEAD@{10}: rebase (start): checkout main
1bc6825 HEAD@{11}: checkout: moving from main to feature/sobremesas
3be57c0 HEAD@{12}: commit: feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) HEAD@{13}: checkout: moving from feature/sobremesas to main
1bc6825 HEAD@{14}: commit: feat: adicionar sobremesas ao cardapio
1b077e3 (origin/main) HEAD@{15}: checkout: moving from main to feature/sobremesas
1b077e3 (origin/main) HEAD@{16}: commit (merge): merge: resolver conflito de preco do lanche principal
f95befa (ajuste-preco-main) HEAD@{17}: merge ajuste-preco-main: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{18}: reset: moving to ab9322e
566be44 (ajuste-preco-feature) HEAD@{19}: checkout: moving from main to main
566be44 (ajuste-preco-feature) HEAD@{20}: merge ajuste-preco-freature: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{21}: checkout: moving from ajuste-preco-freature to main
566be44 (ajuste-preco-feature) HEAD@{22}: commit: fix: atualizar preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{23}: checkout: moving from main to ajuste-preco-freature
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{24}: checkout: moving from ajuste-preco-main to main
f95befa (ajuste-preco-main) HEAD@{25}: commit: fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{26}: checkout: moving from main to ajuste-preco-main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{27}: checkout: moving from main to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{28}: merge feature/cardapio-bebidas: Fast-forward
34c3d9e HEAD@{29}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{30}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{31}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{32}: commit: feat: adicionar secao de bebidas ao cardapio
34c3d9e HEAD@{33}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{34}: commit: arruma coisa
325fded HEAD@{35}: commit (initial): feat: adicionar cardapio inicial
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{8}: rebase (finish): returning to refs/heads/feature/sobremesas
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{9}: rebase (pick): feat: adicionar sobremesas ao cardapio
3be57c0 HEAD@{10}: rebase (start): checkout main
1bc6825 HEAD@{11}: checkout: moving from main to feature/sobremesas
3be57c0 HEAD@{12}: commit: feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) HEAD@{13}: checkout: moving from feature/sobremesas to main
1bc6825 HEAD@{14}: commit: feat: adicionar sobremesas ao cardapio
1b077e3 (origin/main) HEAD@{15}: checkout: moving from main to feature/sobremesas
1b077e3 (origin/main) HEAD@{16}: commit (merge): merge: resolver conflito de preco do lanche principal
f95befa (ajuste-preco-main) HEAD@{17}: merge ajuste-preco-main: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{18}: reset: moving to ab9322e
566be44 (ajuste-preco-feature) HEAD@{19}: checkout: moving from main to main
566be44 (ajuste-preco-feature) HEAD@{20}: merge ajuste-preco-freature: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{21}: checkout: moving from ajuste-preco-freature to main
566be44 (ajuste-preco-feature) HEAD@{22}: commit: fix: atualizar preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{23}: checkout: moving from main to ajuste-preco-freature
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{24}: checkout: moving from ajuste-preco-main to main
f95befa (ajuste-preco-main) HEAD@{25}: commit: fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{26}: checkout: moving from main to ajuste-preco-main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{27}: checkout: moving from main to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{28}: merge feature/cardapio-bebidas: Fast-forward
34c3d9e HEAD@{29}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{30}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{31}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{32}: commit: feat: adicionar secao de bebidas ao cardapio
34c3d9e HEAD@{33}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{34}: commit: arruma coisa
325fded HEAD@{35}: commit (initial): feat: adicionar cardapio inicial
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{8}: rebase (finish): returning to refs/heads/feature/sobremesas
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{9}: rebase (pick): feat: adicionar sobremesas ao cardapio
3be57c0 HEAD@{10}: rebase (start): checkout main
1bc6825 HEAD@{11}: checkout: moving from main to feature/sobremesas
3be57c0 HEAD@{12}: commit: feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) HEAD@{13}: checkout: moving from feature/sobremesas to main
1bc6825 HEAD@{14}: commit: feat: adicionar sobremesas ao cardapio
1b077e3 (origin/main) HEAD@{15}: checkout: moving from main to feature/sobremesas
1b077e3 (origin/main) HEAD@{16}: commit (merge): merge: resolver conflito de preco do lanche principal
f95befa (ajuste-preco-main) HEAD@{17}: merge ajuste-preco-main: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{18}: reset: moving to ab9322e
566be44 (ajuste-preco-feature) HEAD@{19}: checkout: moving from main to main
566be44 (ajuste-preco-feature) HEAD@{20}: merge ajuste-preco-freature: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{21}: checkout: moving from ajuste-preco-freature to main
566be44 (ajuste-preco-feature) HEAD@{22}: commit: fix: atualizar preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{23}: checkout: moving from main to ajuste-preco-freature
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{24}: checkout: moving from ajuste-preco-main to main
f95befa (ajuste-preco-main) HEAD@{25}: commit: fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{26}: checkout: moving from main to ajuste-preco-main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{27}: checkout: moving from main to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{28}: merge feature/cardapio-bebidas: Fast-forward
34c3d9e HEAD@{29}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{30}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{31}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{32}: commit: feat: adicionar secao de bebidas ao cardapio
34c3d9e HEAD@{33}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{34}: commit: arruma coisa
325fded HEAD@{35}: commit (initial): feat: adicionar cardapio inicial
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{8}: rebase (finish): returning to refs/heads/feature/sobremesas
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{9}: rebase (pick): feat: adicionar sobremesas ao cardapio
3be57c0 HEAD@{10}: rebase (start): checkout main
1bc6825 HEAD@{11}: checkout: moving from main to feature/sobremesas
3be57c0 HEAD@{12}: commit: feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) HEAD@{13}: checkout: moving from feature/sobremesas to main
1bc6825 HEAD@{14}: commit: feat: adicionar sobremesas ao cardapio
1b077e3 (origin/main) HEAD@{15}: checkout: moving from main to feature/sobremesas
1b077e3 (origin/main) HEAD@{16}: commit (merge): merge: resolver conflito de preco do lanche principal
f95befa (ajuste-preco-main) HEAD@{17}: merge ajuste-preco-main: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{18}: reset: moving to ab9322e
566be44 (ajuste-preco-feature) HEAD@{19}: checkout: moving from main to main
566be44 (ajuste-preco-feature) HEAD@{20}: merge ajuste-preco-freature: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{21}: checkout: moving from ajuste-preco-freature to main
566be44 (ajuste-preco-feature) HEAD@{22}: commit: fix: atualizar preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{23}: checkout: moving from main to ajuste-preco-freature
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{24}: checkout: moving from ajuste-preco-main to main
f95befa (ajuste-preco-main) HEAD@{25}: commit: fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{26}: checkout: moving from main to ajuste-preco-main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{27}: checkout: moving from main to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{28}: merge feature/cardapio-bebidas: Fast-forward
34c3d9e HEAD@{29}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{30}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{31}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{32}: commit: feat: adicionar secao de bebidas ao cardapio
34c3d9e HEAD@{33}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{34}: commit: arruma coisa
325fded HEAD@{35}: commit (initial): feat: adicionar cardapio inicial
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{8}: rebase (finish): returning to refs/heads/feature/sobremesas
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{9}: rebase (pick): feat: adicionar sobremesas ao cardapio
3be57c0 HEAD@{10}: rebase (start): checkout main
1bc6825 HEAD@{11}: checkout: moving from main to feature/sobremesas
3be57c0 HEAD@{12}: commit: feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) HEAD@{13}: checkout: moving from feature/sobremesas to main
1bc6825 HEAD@{14}: commit: feat: adicionar sobremesas ao cardapio
1b077e3 (origin/main) HEAD@{15}: checkout: moving from main to feature/sobremesas
1b077e3 (origin/main) HEAD@{16}: commit (merge): merge: resolver conflito de preco do lanche principal
f95befa (ajuste-preco-main) HEAD@{17}: merge ajuste-preco-main: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{18}: reset: moving to ab9322e
566be44 (ajuste-preco-feature) HEAD@{19}: checkout: moving from main to main
566be44 (ajuste-preco-feature) HEAD@{20}: merge ajuste-preco-freature: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{21}: checkout: moving from ajuste-preco-freature to main
566be44 (ajuste-preco-feature) HEAD@{22}: commit: fix: atualizar preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{23}: checkout: moving from main to ajuste-preco-freature
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{24}: checkout: moving from ajuste-preco-main to main
f95befa (ajuste-preco-main) HEAD@{25}: commit: fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{26}: checkout: moving from main to ajuste-preco-main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{27}: checkout: moving from main to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{28}: merge feature/cardapio-bebidas: Fast-forward
34c3d9e HEAD@{29}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{30}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{31}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{32}: commit: feat: adicionar secao de bebidas ao cardapio
34c3d9e HEAD@{33}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{34}: commit: arruma coisa
325fded HEAD@{35}: commit (initial): feat: adicionar cardapio inicial
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{8}: rebase (finish): returning to refs/heads/feature/sobremesas
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{9}: rebase (pick): feat: adicionar sobremesas ao cardapio
3be57c0 HEAD@{10}: rebase (start): checkout main
1bc6825 HEAD@{11}: checkout: moving from main to feature/sobremesas
3be57c0 HEAD@{12}: commit: feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) HEAD@{13}: checkout: moving from feature/sobremesas to main
1bc6825 HEAD@{14}: commit: feat: adicionar sobremesas ao cardapio
1b077e3 (origin/main) HEAD@{15}: checkout: moving from main to feature/sobremesas
1b077e3 (origin/main) HEAD@{16}: commit (merge): merge: resolver conflito de preco do lanche principal
f95befa (ajuste-preco-main) HEAD@{17}: merge ajuste-preco-main: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{18}: reset: moving to ab9322e
566be44 (ajuste-preco-feature) HEAD@{19}: checkout: moving from main to main
566be44 (ajuste-preco-feature) HEAD@{20}: merge ajuste-preco-freature: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{21}: checkout: moving from ajuste-preco-freature to main
566be44 (ajuste-preco-feature) HEAD@{22}: commit: fix: atualizar preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{23}: checkout: moving from main to ajuste-preco-freature
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{24}: checkout: moving from ajuste-preco-main to main
f95befa (ajuste-preco-main) HEAD@{25}: commit: fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{26}: checkout: moving from main to ajuste-preco-main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{27}: checkout: moving from main to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{28}: merge feature/cardapio-bebidas: Fast-forward
34c3d9e HEAD@{29}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{30}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{31}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{32}: commit: feat: adicionar secao de bebidas ao cardapio
34c3d9e HEAD@{33}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{34}: commit: arruma coisa
325fded HEAD@{35}: commit (initial): feat: adicionar cardapio inicial
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{8}: rebase (finish): returning to refs/heads/feature/sobremesas
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{9}: rebase (pick): feat: adicionar sobremesas ao cardapio
3be57c0 HEAD@{10}: rebase (start): checkout main
1bc6825 HEAD@{11}: checkout: moving from main to feature/sobremesas
3be57c0 HEAD@{12}: commit: feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) HEAD@{13}: checkout: moving from feature/sobremesas to main
1bc6825 HEAD@{14}: commit: feat: adicionar sobremesas ao cardapio
1b077e3 (origin/main) HEAD@{15}: checkout: moving from main to feature/sobremesas
1b077e3 (origin/main) HEAD@{16}: commit (merge): merge: resolver conflito de preco do lanche principal
f95befa (ajuste-preco-main) HEAD@{17}: merge ajuste-preco-main: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{18}: reset: moving to ab9322e
566be44 (ajuste-preco-feature) HEAD@{19}: checkout: moving from main to main
566be44 (ajuste-preco-feature) HEAD@{20}: merge ajuste-preco-freature: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{21}: checkout: moving from ajuste-preco-freature to main
566be44 (ajuste-preco-feature) HEAD@{22}: commit: fix: atualizar preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{23}: checkout: moving from main to ajuste-preco-freature
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{24}: checkout: moving from ajuste-preco-main to main
f95befa (ajuste-preco-main) HEAD@{25}: commit: fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{26}: checkout: moving from main to ajuste-preco-main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{27}: checkout: moving from main to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{28}: merge feature/cardapio-bebidas: Fast-forward
34c3d9e HEAD@{29}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{30}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{31}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{32}: commit: feat: adicionar secao de bebidas ao cardapio
34c3d9e HEAD@{33}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{34}: commit: arruma coisa
325fded HEAD@{35}: commit (initial): feat: adicionar cardapio inicial
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{8}: rebase (finish): returning to refs/heads/feature/sobremesas
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{9}: rebase (pick): feat: adicionar sobremesas ao cardapio
3be57c0 HEAD@{10}: rebase (start): checkout main
1bc6825 HEAD@{11}: checkout: moving from main to feature/sobremesas
3be57c0 HEAD@{12}: commit: feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) HEAD@{13}: checkout: moving from feature/sobremesas to main
1bc6825 HEAD@{14}: commit: feat: adicionar sobremesas ao cardapio
1b077e3 (origin/main) HEAD@{15}: checkout: moving from main to feature/sobremesas
1b077e3 (origin/main) HEAD@{16}: commit (merge): merge: resolver conflito de preco do lanche principal
f95befa (ajuste-preco-main) HEAD@{17}: merge ajuste-preco-main: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{18}: reset: moving to ab9322e
566be44 (ajuste-preco-feature) HEAD@{19}: checkout: moving from main to main
566be44 (ajuste-preco-feature) HEAD@{20}: merge ajuste-preco-freature: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{21}: checkout: moving from ajuste-preco-freature to main
566be44 (ajuste-preco-feature) HEAD@{22}: commit: fix: atualizar preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{23}: checkout: moving from main to ajuste-preco-freature
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{24}: checkout: moving from ajuste-preco-main to main
f95befa (ajuste-preco-main) HEAD@{25}: commit: fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{26}: checkout: moving from main to ajuste-preco-main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{27}: checkout: moving from main to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{28}: merge feature/cardapio-bebidas: Fast-forward
34c3d9e HEAD@{29}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{30}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{31}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{32}: commit: feat: adicionar secao de bebidas ao cardapio
34c3d9e HEAD@{33}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{34}: commit: arruma coisa
325fded HEAD@{35}: commit (initial): feat: adicionar cardapio inicial
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{8}: rebase (finish): returning to refs/heads/feature/sobremesas
f0c1d55 (HEAD -> feature/sobremesas) HEAD@{9}: rebase (pick): feat: adicionar sobremesas ao cardapio
3be57c0 HEAD@{10}: rebase (start): checkout main
1bc6825 HEAD@{11}: checkout: moving from main to feature/sobremesas
3be57c0 HEAD@{12}: commit: feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) HEAD@{13}: checkout: moving from feature/sobremesas to main
1bc6825 HEAD@{14}: commit: feat: adicionar sobremesas ao cardapio
1b077e3 (origin/main) HEAD@{15}: checkout: moving from main to feature/sobremesas
1b077e3 (origin/main) HEAD@{16}: commit (merge): merge: resolver conflito de preco do lanche principal
f95befa (ajuste-preco-main) HEAD@{17}: merge ajuste-preco-main: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{18}: reset: moving to ab9322e
566be44 (ajuste-preco-feature) HEAD@{19}: checkout: moving from main to main
566be44 (ajuste-preco-feature) HEAD@{20}: merge ajuste-preco-freature: Fast-forward
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{21}: checkout: moving from ajuste-preco-freature to main
566be44 (ajuste-preco-feature) HEAD@{22}: commit: fix: atualizar preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{23}: checkout: moving from main to ajuste-preco-freature
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{24}: checkout: moving from ajuste-preco-main to main
f95befa (ajuste-preco-main) HEAD@{25}: commit: fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{26}: checkout: moving from main to ajuste-preco-main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{27}: checkout: moving from main to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{28}: merge feature/cardapio-bebidas: Fast-forward
34c3d9e HEAD@{29}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{30}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{31}: checkout: moving from feature/cardapio-bebidas to main
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) HEAD@{32}: commit: feat: adicionar secao de bebidas ao cardapio
34c3d9e HEAD@{33}: checkout: moving from main to feature/cardapio-bebidas
34c3d9e HEAD@{34}: commit: arruma coisa
325fded HEAD@{35}: commit (initial): feat: adicionar cardapio inicial
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~

C:\Users\Wkkli\lanchonete-beira-rio>git reset --hard 505a240
HEAD is now at 505a240 Revert "arruma coisa"
                                    git log --oneline
505a240 (HEAD -> feature/sobremesas) Revert "arruma coisa"
f0c1d55 feat: adicionar sobremesas ao cardapio
3be57c0 feat: adicionar novo nomea lanchonete
1b077e3 (origin/main) merge: resolver conflito de preco do lanche principal
566be44 (ajuste-preco-feature) fix: atualizar preco do lanche principal
f95befa (ajuste-preco-main) fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) feat: adicionar secao de bebidas ao cardapio
34c3d9e arruma coisa
325fded feat: adicionar cardapio inicial

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)

C:\Users\Wkkli\lanchonete-beira-rio>git tag -a v1.0.0 -m "Lancamento oficial do cardapio"

C:\Users\Wkkli\lanchonete-beira-rio>git push origin v1.0.0
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 12 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (7/7), 718 bytes | 718.00 KiB/s, done.
Total 7 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), completed with 1 local object.
To https://github.com/KlismanAmiden/lanchonete-beira-rio.git
 * [new tag]         v1.0.0 -> v1.0.0

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Already on 'main'
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)

C:\Users\Wkkli\lanchonete-beira-rio>git branch feature/secao-contato

C:\Users\Wkkli\lanchonete-beira-rio>git switch feature/secao-contato
Switched to branch 'feature/secao-contato'

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "feat: adicionar contato ao cardapio"
[feature/secao-contato 59936a1] feat: adicionar contato ao cardapio
 1 file changed, 5 insertions(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git push -u origin feature/secao-contato
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 12 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 364 bytes | 364.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
remote:
remote: Create a pull request for 'feature/secao-contato' on GitHub by visiting:
remote:      https://github.com/KlismanAmiden/lanchonete-beira-rio/pull/new/feature/secao-contato
remote:
To https://github.com/KlismanAmiden/lanchonete-beira-rio.git
 * [new branch]      feature/secao-contato -> feature/secao-contato
branch 'feature/secao-contato' set up to track 'origin/feature/secao-contato'.

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)

C:\Users\Wkkli\lanchonete-beira-rio>git pull
remote: Enumerating objects: 1, done.
remote: Counting objects: 100% (1/1), done.
remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (1/1), 904 bytes | 301.00 KiB/s, done.
From https://github.com/KlismanAmiden/lanchonete-beira-rio
   1b077e3..ea99037  main       -> origin/main
Updating e438c8d..ea99037
Fast-forward
 cardapio.txt | 6 +++++-
 1 file changed, 5 insertions(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Already on 'main'
Your branch is up to date with 'origin/main'.

C:\Users\Wkkli\lanchonete-beira-rio>git branch develop

C:\Users\Wkkli\lanchonete-beira-rio>git switch develop
Switched to branch 'develop'

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "fix: corrigir preco incorreto de item critico"
[develop d47a007] fix: corrigir preco incorreto de item critico
 1 file changed, 1 insertion(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

C:\Users\Wkkli\lanchonete-beira-rio>git cherry-pick d47a007
[main e4eeb74] fix: corrigir preco incorreto de item critico
 Date: Fri Nov 20 20:31:20 2026 -0300
 1 file changed, 1 insertion(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git log --oneline
e4eeb74 (HEAD -> main) fix: corrigir preco incorreto de item critico
ea99037 (origin/main, origin/HEAD) Merge pull request #1 from KlismanAmiden/feature/secao-contato
59936a1 (origin/feature/secao-contato, feature/secao-contato) feat: adicionar contato ao cardapio
e438c8d (tag: v1.0.0) chore: atualizar preco da agua
3be57c0 feat: adicionar novo nomea lanchonete
1b077e3 merge: resolver conflito de preco do lanche principal
566be44 (ajuste-preco-feature) fix: atualizar preco do lanche principal
f95befa (ajuste-preco-main) fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) feat: adicionar secao de bebidas ao cardapio
34c3d9e arruma coisa
325fded feat: adicionar cardapio inicial

C:\Users\Wkkli\lanchonete-beira-rio>git switch develop
Switched to branch 'develop'

C:\Users\Wkkli\lanchonete-beira-rio>git log --oneline
d47a007 (HEAD -> develop) fix: corrigir preco incorreto de item critico
ea99037 (origin/main, origin/HEAD) Merge pull request #1 from KlismanAmiden/feature/secao-contato
59936a1 (origin/feature/secao-contato, feature/secao-contato) feat: adicionar contato ao cardapio
e438c8d (tag: v1.0.0) chore: atualizar preco da agua
3be57c0 feat: adicionar novo nomea lanchonete
1b077e3 merge: resolver conflito de preco do lanche principal
566be44 (ajuste-preco-feature) fix: atualizar preco do lanche principal
f95befa (ajuste-preco-main) fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) feat: adicionar secao de bebidas ao cardapio
34c3d9e arruma coisa
325fded feat: adicionar cardapio inicial

C:\Users\Wkkli\lanchonete-beira-rio>git switch main
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "chore: adicionar horariode funcionamento"
[main b29f938] chore: adicionar horario de funcionamento
 1 file changed, 3 insertions(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "chore: atualizar formas de pagamento"
[main cbf4a01] chore: atualizar formas de pagamento
 1 file changed, 3 insertions(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "feat: adicionar informacao de delivery"
[main 8df56d9] feat: adicionar informacao de delivery
 1 file changed, 3 insertions(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git bisect start
status: waiting for both 'good' and 'bad' commits

C:\Users\Wkkli\lanchonete-beira-rio>git bisect bad
status: waiting for 'good' commit(s), 'bad' commit known

C:\Users\Wkkli\lanchonete-beira-rio>git bisect goodgit commit -m "chore: adicionar informacao de delivery"

C:\Users\Wkkli\lanchonete-beira-rio>git bisect good 325fded
Bisecting: 6 revisions left to test after this (roughly 3 steps)
[3be57c093f3c516e4283285aa529c659e524caae] feat: adicionar novo nomea lanchonete

C:\Users\Wkkli\lanchonete-beira-rio>git bisect good
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[ea990370c9d0d7be436520019968d518a41aeb5b] Merge pull request #1 from KlismanAmiden/feature/secao-contato

C:\Users\Wkkli\lanchonete-beira-rio>git bissect good
git: 'bissect' is not a git command. See 'git --help'.

The most similar command is
        bisect

C:\Users\Wkkli\lanchonete-beira-rio>git bisect good
Bisecting: 1 revision left to test after this (roughly 1 step)
[b29f9385ac2843c0cf8d16477f24a3211d8e67d0] chore: adicionar horario de funcionamento

C:\Users\Wkkli\lanchonete-beira-rio>git bisect good
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[cbf4a017f6fda62a0c1c2b3e448ae93835cce7c4] chore: atualizar formas de pagamento

C:\Users\Wkkli\lanchonete-beira-rio>git bisect bad
cbf4a017f6fda62a0c1c2b3e448ae93835cce7c4 is the first 'bad' commit
commit cbf4a017f6fda62a0c1c2b3e448ae93835cce7c4 (HEAD)
Author: KlismanAmiden <Wkklisman08@Gmail.com>
Date:   Fri Nov 20 20:48:29 2026 -0300

    chore: atualizar formas de pagamento

 cardapio.txt | 4 +++-
 1 file changed, 3 insertions(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>git bisect reset
Previous HEAD position was cbf4a01 chore: atualizar formas de pagamento
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 4 commits.
  (use "git push" to publish your local commits)

C:\Users\Wkkli\lanchonete-beira-rio>git worktree add ../lanchonete-hotfix main
Preparing worktree (checking out 'main')
fatal: 'main' is already used by worktree at 'C:/Users/Wkkli/lanchonete-beira-rio'

C:\Users\Wkkli\lanchonete-beira-rio>cd ..\lanchonete-hotfix
O sistema não pode encontrar o caminho especificado.

C:\Users\Wkkli\lanchonete-beira-rio>git worktree add -b hotfix ../lanchonete-hotfix main
Preparing worktree (new branch 'hotfix')
HEAD is now at 8df56d9 feat: adicionar informacao de delivery

C:\Users\Wkkli\lanchonete-beira-rio>cd ..\lanchonete-hotfix

C:\Users\Wkkli\lanchonete-hotfix>git status
On branch hotfix
nothing to commit, working tree clean

C:\Users\Wkkli\lanchonete-hotfix>git add cardapio.txt

C:\Users\Wkkli\lanchonete-hotfix>git commit -m "feat: adicionar pepsi em bebidas"
On branch hotfix
nothing to commit, working tree clean

C:\Users\Wkkli\lanchonete-hotfix>cd ..\lanchonete-beira-rio

C:\Users\Wkkli\lanchonete-beira-rio>git log --oneline
8df56d9 (HEAD -> main, hotfix) feat: adicionar informacao de delivery
cbf4a01 chore: atualizar formas de pagamento
b29f938 chore: adicionar horario de funcionamento
e4eeb74 fix: corrigir preco incorreto de item critico
ea99037 (origin/main, origin/HEAD) Merge pull request #1 from KlismanAmiden/feature/secao-contato
59936a1 (origin/feature/secao-contato, feature/secao-contato) feat: adicionar contato ao cardapio
e438c8d (tag: v1.0.0) chore: atualizar preco da agua
3be57c0 feat: adicionar novo nomea lanchonete
1b077e3 merge: resolver conflito de preco do lanche principal
566be44 (ajuste-preco-feature) fix: atualizar preco do lanche principal
f95befa (ajuste-preco-main) fix: corrigir preco do lanche principal
ab9322e (origin/feature/cardapio-bebidas, feature/cardapio-bebidas) feat: adicionar secao de bebidas ao cardapio
34c3d9e arruma coisa
325fded feat: adicionar cardapio inicial

C:\Users\Wkkli\lanchonete-beira-rio>cd ..\lanchonete-hotfix

C:\Users\Wkkli\lanchonete-hotfix>git status
On branch hotfix
nothing to commit, working tree clean

C:\Users\Wkkli\lanchonete-hotfix>git status
On branch hotfix
nothing to commit, working tree clean

C:\Users\Wkkli\lanchonete-hotfix>cd ..\lanchonete-beira-rio

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "chore: atualizar cardapio"
Commit bloqueado: existe um TODO no que você está tentando commitar.

C:\Users\Wkkli\lanchonete-beira-rio>git add cardapio.txt

C:\Users\Wkkli\lanchonete-beira-rio>git commit -m "chore: atualizar cardapio"
[main b3f7816] chore: atualizar cardapio
 1 file changed, 3 insertions(+), 1 deletion(-)

C:\Users\Wkkli\lanchonete-beira-rio>
