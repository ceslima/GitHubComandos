# Guia de Vocabulário e Fluxos do GitHub

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)

Guia prático de referência rápida com os principais termos do **Git** e do **GitHub**, além dos fluxos mais usados no dia a dia para enviar alterações do computador para a plataforma online e baixar atualizações do GitHub para o seu PC.

---

## Sumário

- [Vocabulário do GitHub](#vocabulário-do-github)
  - [Fundamentos e Estrutura](#fundamentos-e-estrutura)
  - [Sincronização e Movimentação de Código](#sincronização-e-movimentação-de-código)
  - [Colaboração e Revisão de Código](#colaboração-e-revisão-de-código)
  - [Publicação, Automação e Comunidade](#publicação-automação-e-comunidade)
- [Do PC para o GitHub](#do-pc-para-o-github)
- [Do GitHub para o PC](#do-github-para-o-pc)
- [Resumo Rápido de Comandos](#resumo-rápido-de-comandos)

---

## Vocabulário do GitHub

### Fundamentos e Estrutura

| Termo | Significado |
| --- | --- |
| **Repository (Repo)** | Pasta ou espaço do projeto que armazena arquivos, histórico completo de alterações, issues e configurações. |
| **Branch** | Ramificação independente do código usada para desenvolver uma funcionalidade ou corrigir um erro sem mexer na versão principal. |
| **Main (antiga Master)** | Branch principal e estável do repositório, onde costuma ficar a versão oficial do projeto. |
| **Commit** | Ponto salvo no histórico que registra um conjunto específico de alterações, sempre acompanhado de uma mensagem descritiva. |
| **Staging Area (Index)** | Área intermediária onde você prepara e seleciona exatamente quais arquivos modificados entrarão no próximo commit. |
| **README (`README.md`)** | Arquivo em Markdown exibido na capa do repositório para explicar o propósito do projeto, como instalar e como usar. |
| **`.gitignore`** | Arquivo de configuração que indica quais arquivos e pastas o Git não deve rastrear, como senhas, arquivos temporários e dependências. |

### Sincronização e Movimentação de Código

| Termo | Significado |
| --- | --- |
| **Clone** | Baixar uma cópia completa de um repositório do GitHub para o seu computador, incluindo todo o histórico. |
| **Origin** | Nome padrão atribuído ao repositório remoto de origem de onde você clonou ou conectou o projeto. |
| **Upstream** | Referência ao repositório original de outro autor quando você trabalha em uma cópia sua (*fork*). |
| **Push** | Enviar os commits feitos no seu computador para o repositório remoto no GitHub. |
| **Fetch** | Baixar atualizações do repositório remoto para consulta local sem alterar automaticamente os arquivos em que você está trabalhando. |
| **Pull** | Baixar as novidades do repositório remoto e aplicá-las imediatamente à sua branch local (equivale a `fetch` seguido de `merge`). |
| **Fork** | Criar uma cópia independente de um repositório público na sua própria conta para modificar livremente ou propor melhorias depois. |

### Colaboração e Revisão de Código

| Termo | Significado |
| --- | --- |
| **Pull Request (PR)** | Solicitação para mesclar alterações de uma branch (ou fork) em outra, centralizando discussões, testes automáticos e aprovação da equipe. |
| **Merge** | Ação de unir as mudanças de uma branch dentro de outra. |
| **Merge Conflict** | Conflito que ocorre quando duas branches alteram a mesma parte de um arquivo e exigem escolha manual de qual versão manter. |
| **Rebase** | Reaplicar os commits da sua branch sobre a ponta de outra branch para manter um histórico linear, sem commits extras de merge. |
| **Issue** | Registro de tarefa, relato de bug, dúvida ou sugestão de melhoria acompanhado de etiquetas (*labels*) e responsáveis. |
| **Code Review** | Revisão de código feita por colegas dentro de um Pull Request, com comentários linha por linha, pedidos de ajuste ou aprovação. |
| **Stash** | Área temporária para guardar alterações inacabadas sem precisar criar um commit, permitindo trocar de branch com segurança. |
| **Cherry-pick** | Copiar um commit isolado de uma branch e aplicá-lo diretamente em outra. |
| **Blame** | Visualização que mostra, linha por linha de um arquivo, quem fez a última modificação e em qual commit ela aconteceu. |

### Publicação, Automação e Comunidade

| Termo | Significado |
| --- | --- |
| **Tag** | Marcador fixo apontando para um commit específico, muito usado para registrar versões como `v1.0.0`. |
| **Release** | Publicação oficial de uma versão pronta do projeto baseada em uma tag, acompanhada de notas de mudança e instaladores ou pacotes. |
| **GitHub Actions** | Ferramenta nativa para criar fluxos automatizados de testes, compilação e publicação via CI/CD. |
| **GitHub Pages** | Serviço gratuito para publicar sites estáticos diretamente a partir de uma branch do repositório. |
| **Gist** | Recurso leve para salvar e compartilhar trechos isolados de código ou anotações sem criar um repositório completo. |
| **Star / Watch** | **Star** salva o repositório nos seus favoritos; **Watch** ativa notificações sobre novas issues, PRs e atualizações. |

---

## Do PC para o GitHub

Exemplos práticos para enviar arquivos e alterações do seu computador (**Local**) para a plataforma online (**Remoto**).

### 1. Subir um projeto novo pela primeira vez

Use este fluxo quando os arquivos já existem no seu PC e você quer enviá-los para um repositório vazio recém-criado no GitHub:

```bash
# 1. Entre na pasta do seu projeto
cd caminho/do/meu-projeto

# 2. Inicialize o Git na pasta (cria o repositório local)
git init

# 3. Adicione todos os arquivos à Staging Area
git add .

# 4. Crie o primeiro Commit com uma mensagem descritiva
git commit -m "Commit inicial: estrutura básica do projeto"

# 5. Garanta que a branch principal se chame 'main'
git branch -M main

# 6. Conecte seu repositório local ao repositório online (Origin)
git remote add origin https://github.com/seu-usuario/seu-repositorio.git

# 7. Envie (Push) os commits para o GitHub
git push -u origin main
```

### 2. Enviar alterações do dia a dia (Branch + Pull Request)

Recomendado para criar funcionalidades ou correções sem modificar diretamente a branch `main`:

```bash
# 1. Crie e entre em uma nova branch para sua tarefa
git checkout -b feature/tela-login

# 2. Verifique o que foi modificado após editar os arquivos
git status

# 3. Envie os arquivos alterados para a Staging Area
git add .

# 4. Salve as mudanças em um Commit
git commit -m "Adiciona formulário e validação da tela de login"

# 5. Envie a nova branch do PC para o GitHub
git push -u origin feature/tela-login
```

> [!NOTE]
> Depois do `push`, abra o repositório no GitHub e clique em **Compare & pull request** para abrir um **Pull Request (PR)**, solicitar **Code Review** e fazer o **Merge** na `main`.

### 3. Publicar uma Tag de versão

Use para marcar versões estáveis e gerar uma **Release** no GitHub:

```bash
# 1. Crie a tag localmente
git tag -a v1.0.0 -m "Primeira versão estável"

# 2. Envie a tag para o GitHub
git push origin v1.0.0
```

---

## Do GitHub para o PC

Exemplos práticos para baixar projetos e sincronizar novidades da plataforma online (**Remoto**) para o seu computador (**Local**).

### 1. Baixar um repositório pela primeira vez (Clone)

```bash
# 1. Clone o repositório completo para uma nova pasta no seu PC
git clone https://github.com/usuario/nome-do-repositorio.git

# 2. Entre na pasta baixada
cd nome-do-repositorio
```

### 2. Atualizar seu PC com novidades do GitHub (Pull)

```bash
# 1. Garanta que você está na branch desejada
git checkout main

# 2. Baixe e aplique as atualizações imediatamente
git pull origin main
```

> [!TIP]
> Se você tiver alterações inacabadas no PC e precisar atualizar o código antes de fazer commit, use o **Stash**:

```bash
git stash            # Guarda suas alterações temporariamente
git pull origin main # Baixa as novidades do GitHub
git stash pop        # Devolve suas alterações sobre o código atualizado
```

### 3. Conferir novidades antes de aplicar ao código (Fetch)

```bash
# 1. Baixa o histórico novo sem alterar seus arquivos locais
git fetch origin

# 2. Compara sua branch local com a versão do GitHub
git diff main origin/main

# 3. Aplica as mudanças quando estiver tudo certo
git merge origin/main
```

### 4. Sincronizar um Fork com o repositório original (Upstream)

```bash
# 1. Cadastre o repositório original como 'upstream' (apenas uma vez)
git remote add upstream https://github.com/autor-original/repositorio.git

# 2. Baixe as novidades do repositório original
git fetch upstream

# 3. Vá para a sua branch main e faça o merge
git checkout main
git merge upstream/main

# 4. Atualize também o seu fork online no GitHub
git push origin main
```

---

## Resumo Rápido de Comandos

| Ação | Direção | Comando Principal |
| --- | --- | --- |
| Baixar projeto do zero | **GitHub → PC** | `git clone <url>` |
| Consultar novidades sem alterar arquivos | **GitHub → PC** | `git fetch origin` |
| Baixar e aplicar atualizações | **GitHub → PC** | `git pull origin main` |
| Preparar arquivos modificados | **Local (PC)** | `git add .` |
| Registrar alterações no histórico | **Local (PC)** | `git commit -m "mensagem"` |
| Enviar commits para a plataforma | **PC → GitHub** | `git push origin <branch>` |
