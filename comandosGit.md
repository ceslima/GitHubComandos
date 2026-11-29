# Guia Completo de Comandos Git (Com Exemplos Práticos)

---

## 1. Configuração e Ajuda

### `git config`
- **O que faz:** Define configurações do Git (nome, e-mail, editor padrão, apelidos) no nível do sistema, global (usuário) ou local (repositório).
- **Exemplo prático:**
  ```bash
  git config --global user.name "Ana Silva"
  git config --global user.email "ana.silva@exemplo.com"
  git config --global init.defaultBranch main
  ```
- **Explicação do exemplo:** Registra o nome e o e-mail que aparecerão como autor em todos os commits da máquina (`--global`) e define `main` como o nome padrão da branch inicial em novos repositórios.

### `git help`
- **O que faz:** Exibe a documentação oficial e as opções disponíveis para qualquer comando do Git.
- **Exemplo prático:**
  ```bash
  git help commit
  ```
- **Explicação do exemplo:** Abre o manual detalhado do comando `commit`, listando todas as flags (como `-m`, `-a`, `--amend`) e exemplos de uso.

---

## 2. Criação e Clonagem de Repositórios

### `git init`
- **O que faz:** Inicializa um novo repositório Git vazio dentro da pasta atual, criando o diretório oculto `.git`.
- **Exemplo prático:**
  ```bash
  mkdir meu-projeto && cd meu-projeto
  git init
  ```
- **Explicação do exemplo:** Cria a pasta `meu-projeto`, entra nela e ativa o controle de versão Git, permitindo rastrear arquivos a partir daquele momento.

### `git clone`
- **O que faz:** Copia um repositório remoto inteiro (arquivos, histórico de commits e branches) para a máquina local.
- **Exemplo prático:**
  ```bash
  git clone [https://github.com/usuario/api-vendas.git](https://github.com/usuario/api-vendas.git)
  ```
- **Explicação do exemplo:** Baixa o repositório `api-vendas` do GitHub, cria automaticamente uma pasta local com o mesmo nome e configura o endereço remoto como `origin`.

---

## 3. Ciclo Básico (Área de Preparação e Commits)

### `git status`
- **O que faz:** Mostra o estado atual do diretório de trabalho e da área de preparação (*staging area*), indicando arquivos novos, modificados ou prontos para commit.
- **Exemplo prático:**
  ```bash
  git status -s
  ```
- **Explicação do exemplo:** Lista os arquivos alterados em formato resumido (`-s`), usando códigos curtos como `M` (modificado), `A` (adicionado) e `??` (não rastreado).

### `git add`
- **O que faz:** Move alterações do diretório de trabalho para a área de preparação (*staging area*), selecionando exatamente o que entrará no próximo commit.
- **Exemplo prático:**
  ```bash
  git add app.py
  git add .
  ```
- **Explicação do exemplo:** O primeiro comando prepara apenas o arquivo `app.py`; o segundo prepara todas as alterações novas e modificadas dentro da pasta atual e subpastas.

### `git commit`
- **O que faz:** Grava definitivamente no histórico local todas as alterações que estão na área de preparação, criando um ponto de restauração (snapshot).
- **Exemplo prático:**
  ```bash
  git commit -m "feat: adiciona calculo de desconto no carrinho"
  ```
- **Explicação do exemplo:** Registra as mudanças preparadas com uma mensagem descritiva direta (`-m`), evitando abrir o editor de texto padrão.

### `git commit --amend`
- **O que faz:** Modifica o último commit realizado, permitindo corrigir a mensagem ou incluir arquivos esquecidos sem criar um novo commit.
- **Exemplo prático:**
  ```bash
  git add README.md
  git commit --amend --no-edit
  ```
- **Explicação do exemplo:** Adiciona o `README.md` esquecido ao último commit mantendo exatamente a mesma mensagem anterior (`--no-edit`).

### `git rm`
- **O que faz:** Remove arquivos do diretório de trabalho e já registra a exclusão na área de preparação para o próximo commit.
- **Exemplo prático:**
  ```bash
  git rm --cached .env
  ```
- **Explicação do exemplo:** Remove o arquivo sensível `.env` apenas do rastreamento do Git (`--cached`), mantendo o arquivo físico intacto no seu computador.

### `git mv`
- **O que faz:** Move ou renomeia um arquivo mantendo o histórico de alterações vinculado a ele no Git.
- **Exemplo prático:**
  ```bash
  git mv relatorio_old.py relatorio_vendas.py
  ```
- **Explicação do exemplo:** Renomeia `relatorio_old.py` para `relatorio_vendas.py` e já deixa a mudança pronta na área de preparação.

---

## 4. Histórico e Inspeção

### `git log`
- **O que faz:** Exibe o histórico de commits do repositório em ordem cronológica inversa (do mais recente para o mais antigo).
- **Exemplo prático:**
  ```bash
  git log --oneline --graph --all -n 10
  ```
- **Explicação do exemplo:** Mostra os últimos 10 commits (`-n 10`) de todas as branches (`--all`) em uma linha por commit (`--oneline`), desenhando o grafo de ramificações e merges (`--graph`).

### `git diff`
- **O que faz:** Mostra, linha por linha, as diferenças entre arquivos modificados, área de preparação, commits ou branches.
- **Exemplo prático:**
  ```bash
  git diff --staged
  ```
- **Explicação do exemplo:** Exibe exatamente o que foi adicionado (`+`) ou removido (`-`) nos arquivos que já passaram pelo `git add`, permitindo revisar tudo antes do commit.

### `git show`
- **O que faz:** Exibe metadados (autor, data, mensagem) e as alterações completas de um commit, tag ou objeto específico.
- **Exemplo prático:**
  ```bash
  git show a1b2c3d
  ```
- **Explicação do exemplo:** Mostra os detalhes e o código exato alterado no commit identificado pelo hash `a1b2c3d`.

### `git blame`
- **O que faz:** Indica, linha por linha de um arquivo, quem fez a última modificação, em qual commit e em qual data.
- **Exemplo prático:**
  ```bash
  git blame -L 10,25 app.py
  ```
- **Explicação do exemplo:** Inspeciona apenas da linha 10 até a linha 25 (`-L 10,25`) do arquivo `app.py` para descobrir a origem de um trecho específico de código.

### `git shortlog`
- **O que faz:** Agrupa o histórico de commits por autor, útil para gerar resumos de contribuições ou notas de versão.
- **Exemplo prático:**
  ```bash
  git shortlog -sn
  ```
- **Explicação do exemplo:** Exibe uma lista resumida (`-s`) ordenada por quantidade de commits (`-n`) mostrando quantos commits cada colaborador fez.

### `git reflog`
- **O que faz:** Registra todos os movimentos do ponteiro `HEAD` localmente (inclusive resets, rebases e commits "perdidos"), servindo como rede de segurança.
- **Exemplo prático:**
  ```bash
  git reflog -n 5
  ```
- **Explicação do exemplo:** Lista as últimas 5 ações feitas no repositório local com códigos como `HEAD@{2}`, permitindo recuperar um commit apagado por engano.

---

## 5. Branches, Mesclagem e Reorganização

### `git branch`
- **O que faz:** Lista, cria, renomeia ou exclui ramificações (*branches*) do projeto.
- **Exemplo prático:**
  ```bash
  git branch feature/login
  git branch -d feature/antiga
  ```
- **Explicação do exemplo:** O primeiro comando cria a branch `feature/login` sem sair da branch atual; o segundo exclui com segurança (`-d`) a branch `feature/antiga` já mesclada.

### `git switch`
- **O que faz:** Comando moderno dedicado exclusivamente a trocar de branch ou criar uma nova branch e entrar nela.
- **Exemplo prático:**
  ```bash
  git switch -c fix/erro-calculo
  ```
- **Explicação do exemplo:** Cria a nova branch `fix/erro-calculo` (`-c`) a partir do ponto atual e muda imediatamente para ela.

### `git checkout`
- **O que faz:** Comando clássico usado para trocar de branch, inspecionar commits antigos ou restaurar arquivos (hoje dividido entre `switch` e `restore`).
- **Exemplo prático:**
  ```bash
  git checkout -b feature/relatorio
  ```
- **Explicação do exemplo:** Cria a branch `feature/relatorio` (`-b`) e muda o ambiente de trabalho para ela em uma única etapa.

### `git merge`
- **O que faz:** Une o histórico de outra branch dentro da branch em que você está atualmente.
- **Exemplo prático:**
  ```bash
  git switch main
  git merge feature/login
  ```
- **Explicação do exemplo:** Alterna para a branch principal `main` e incorpora todas as alterações desenvolvidas em `feature/login`.

### `git rebase`
- **O que faz:** Reaplica os commits da sua branch atual sobre o topo de outra branch, mantendo o histórico linear e sem commits extras de merge.
- **Exemplo prático:**
  ```bash
  git switch feature/login
  git rebase main
  ```
- **Explicação do exemplo:** Pega os commits de `feature/login` e os posiciona em sequência após o último commit mais recente de `main`.

### `git cherry-pick`
- **O que faz:** Copia um commit específico de uma branch e o aplica isoladamente na branch atual, sem trazer o restante da branch de origem.
- **Exemplo prático:**
  ```bash
  git cherry-pick 9f8e7d6
  ```
- **Explicação do exemplo:** Aplica na branch atual apenas a correção contida no commit `9f8e7d6` (por exemplo, puxar um hotfix urgente para `main`).

---

## 6. Repositórios Remotos e Sincronização

### `git remote`
- **O que faz:** Gerencia os apelidos e URLs dos repositórios remotos conectados ao repositório local.
- **Exemplo prático:**
  ```bash
  git remote add origin [https://github.com/usuario/projeto.git](https://github.com/usuario/projeto.git)
  git remote -v
  ```
- **Explicação do exemplo:** Vincula a URL do GitHub ao apelido padrão `origin` e depois lista (`-v`) os endereços configurados para leitura (*fetch*) e envio (*push*).

### `git fetch`
- **O que faz:** Baixa atualizações (novos commits e branches) do repositório remoto para o cache local **sem** alterar seus arquivos de trabalho atuais.
- **Exemplo prático:**
  ```bash
  git fetch origin
  ```
- **Explicação do exemplo:** Consulta o remoto `origin` e atualiza as referências locais (como `origin/main`), permitindo inspecionar novidades com `git diff main origin/main` antes de mesclar.

### `git pull`
- **O que faz:** Baixa as atualizações do repositório remoto e já integra automaticamente na sua branch atual (equivalente a `git fetch` + `git merge`).
- **Exemplo prático:**
  ```bash
  git pull --rebase origin main
  ```
- **Explicação do exemplo:** Busca os commits novos de `main` no remoto e reaplica seus commits locais por cima deles (`--rebase`), evitando commits automáticos de merge desnecessários.

### `git push`
- **O que faz:** Envia os commits da sua branch local para o repositório remoto.
- **Exemplo prático:**
  ```bash
  git push -u origin main
  ```
- **Explicação do exemplo:** Envia a branch `main` para `origin` e define o vínculo de rastreamento (`-u`), permitindo usar apenas `git push` e `git pull` nas próximas vezes.

---

## 7. Desfazer Alterações, Limpeza e Depuração

### `git restore`
- **O que faz:** Comando moderno para descartar alterações não commitadas em arquivos ou retirar arquivos da área de preparação (*unstage*).
- **Exemplo prático:**
  ```bash
  git restore --staged app.py
  git restore app.py
  ```
- **Explicação do exemplo:** O primeiro comando remove `app.py` da área de preparação sem perder o código editado; o segundo descarta definitivamente as edições locais e volta `app.py` ao estado do último commit.

### `git reset`
- **O que faz:** Move o ponteiro da branch atual para um commit anterior, podendo manter ou descartar as alterações conforme o modo escolhido (`--soft`, `--mixed` ou `--hard`).
- **Exemplo prático:**
  ```bash
  git reset --soft HEAD~1
  ```
- **Explicação do exemplo:** Desfaz o último commit (`HEAD~1`), mas mantém todos os arquivos alterados prontos na área de preparação (`--soft`) para refazer o commit.

> [!CAUTION]
> O comando `git reset --hard <commit>` apaga permanentemente alterações locais não salvas. Use apenas quando tiver certeza de que deseja descartar tudo.

### `git revert`
- **O que faz:** Desfaz um commit antigo criando um **novo commit** com as alterações inversas, sendo o método seguro para branches já publicadas em equipe.
- **Exemplo prático:**
  ```bash
  git revert c4d5e6f
  ```
- **Explicação do exemplo:** Gera um novo commit que anula exatamente o que foi introduzido em `c4d5e6f`, preservando o histórico compartilhado intacto.

### `git clean`
- **O que faz:** Remove arquivos e pastas não rastreados (*untracked*) do diretório de trabalho.
- **Exemplo prático:**
  ```bash
  git clean -fdn
  git clean -fd
  ```
- **Explicação do exemplo:** O primeiro comando simula a limpeza (`-n`, *dry run*) mostrando quais arquivos e diretórios (`-d`) seriam apagados; o segundo executa a remoção forçada (`-f`).

### `git bisect`
- **O que faz:** Usa busca binária no histórico de commits para descobrir exatamente qual commit introduziu um bug.
- **Exemplo prático:**
  ```bash
  git bisect start
  git bisect bad
  git bisect good v1.0
  ```
- **Explicação do exemplo:** Inicia a busca informando que o commit atual tem o bug (`bad`) e que a versão `v1.0` funcionava (`good`); o Git então alterna automaticamente para o commit do meio até isolar o culpado.

---

## 8. Stash (Gaveta Temporária)

### `git stash`
- **O que faz:** Salva temporariamente alterações locais não commitadas em uma pilha oculta e deixa o diretório de trabalho limpo para trocar de tarefa.
- **Exemplo prático:**
  ```bash
  git stash push -m "wip: ajuste no layout do menu"
  ```
- **Explicação do exemplo:** Guarda o trabalho em andamento com uma etiqueta descritiva (`-m`), permitindo mudar para outra branch sem precisar fazer um commit incompleto.

### `git stash list`
- **O que faz:** Lista todos os itens salvos na pilha do stash.
- **Exemplo prático:**
  ```bash
  git stash list
  ```
- **Explicação do exemplo:** Exibe registros numerados como `stash@{0}: On feature/menu: wip: ajuste no layout do menu`.

### `git stash pop` / `git stash apply`
- **O que faz:** Recupera as alterações salvas no stash de volta para o diretório de trabalho (`pop` remove da lista após aplicar; `apply` mantém uma cópia no stash).
- **Exemplo prático:**
  ```bash
  git stash pop stash@{0}
  ```
- **Explicação do exemplo:** Restaura as alterações do item mais recente (`stash@{0}`) na branch atual e o remove da pilha de stash.

### `git stash drop` / `git stash clear`
- **O que faz:** Apaga um item específico (`drop`) ou limpa todos os itens (`clear`) da pilha de stash.
- **Exemplo prático:**
  ```bash
  git stash drop stash@{1}
  ```
- **Explicação do exemplo:** Exclui permanentemente o segundo item armazenado no stash sem aplicá-lo ao projeto.

---

## 9. Tags e Controle de Versões

### `git tag`
- **O que faz:** Cria marcadores permanentes em commits específicos, geralmente usados para marcar versões de lançamento (*releases*).
- **Exemplo prático:**
  ```bash
  git tag -a v1.2.0 -m "Release 1.2.0 com modulo de relatorios"
  git push origin v1.2.0
  ```
- **Explicação do exemplo:** Cria uma tag anotada (`-a`) com autor, data e mensagem no commit atual e a envia explicitamente para o repositório remoto `origin`.

### `git describe`
- **O que faz:** Gera um identificador legível para o commit atual baseado na tag anotada mais próxima no histórico.
- **Exemplo prático:**
  ```bash
  git describe --tags
  ```
- **Explicação do exemplo:** Retorna algo como `v1.2.0-4-g8a9b1c2`, indicando que o projeto está 4 commits à frente da tag `v1.2.0`.

---

## 10. Recursos Avançados e Manutenção

### `git grep`
- **O que faz:** Pesquisa rapidamente palavras ou expressões regulares dentro dos arquivos rastreados pelo repositório.
- **Exemplo prático:**
  ```bash
  git grep -n "calcular_imposto"
  ```
- **Explicação do exemplo:** Procura todas as ocorrências da função `calcular_imposto` no projeto e exibe o nome do arquivo junto com o número exato da linha (`-n`).

### `git worktree`
- **O que faz:** Permite manter múltiplas branches abertas simultaneamente em pastas separadas, vinculadas ao mesmo repositório Git.
- **Exemplo prático:**
  ```bash
  git worktree add ../projeto-hotfix hotfix/urgente
  ```
- **Explicação do exemplo:** Cria a pasta paralela `../projeto-hotfix` já posicionada na branch `hotfix/urgente`, permitindo corrigir um erro urgente sem interromper nem dar stash na branch principal.

### `git submodule`
- **O que faz:** Incorpora um repositório Git externo dentro de uma subpasta do repositório atual, mantendo seus históricos independentes.
- **Exemplo prático:**
  ```bash
  git submodule add [https://github.com/org/lib-comum.git](https://github.com/org/lib-comum.git) libs/comum
  ```
- **Explicação do exemplo:** Clona o repositório `lib-comum` dentro de
