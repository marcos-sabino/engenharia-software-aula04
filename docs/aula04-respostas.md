# Exercícios de Fixação – Aula 04: Gestão de Configuração (Git)

## 1. As três áreas do Git e os comandos de movimentação
* **Diretório de trabalho (*Working Directory*):** É a pasta local onde os arquivos do projeto são criados, editados ou excluídos no dia a dia.
* **Área de preparo (*Staging Area* / *Index*):** É a área intermediária onde ficam selecionadas as alterações que farão parte do próximo *commit*.
* **Repositório (pasta `.git`):** É o banco de dados local que armazena de forma permanente todo o histórico de versões e *commits* do projeto.

**Comandos que movem arquivos entre as áreas:**
* **Diretório de trabalho $\rightarrow$ Área de preparo:** `git add <arquivo>`
* **Área de preparo $\rightarrow$ Diretório de trabalho (desfazer seleção):** `git restore --staged <arquivo>`
* **Área de preparo $\rightarrow$ Repositório:** `git commit -m "mensagem"`
* **Repositório local $\rightarrow$ Repositório remoto (GitHub):** `git push`

---

## 2. Reescrita das mensagens de commit (Padrão Conventional Commits)
Para que o histórico seja claro, as mensagens devem usar prefixos convencionais (`feat:`, `fix:`, `docs:`, `refactor:`) e completar a frase *"Se aplicado, este commit vai..."*:
* **"ajustes"** $\rightarrow$ `refactor: melhora legibilidade e estrutura das funções de busca`
* **"agora foi"** $\rightarrow$ `fix: corrige cálculo de custo acumulado na expansão de nós`
* **"correções diversas"** $\rightarrow$ `fix: trata erro de chave inexistente no dicionário do mapa`

---

## 3. Por que não fazer um único commit por dia com tudo misturado?
Fazer um *commit* único com várias alterações diferentes transforma o histórico em um despejo difícil de auditar e entender. Cada *commit* deve ser uma **unidade lógica de sentido**, tratando de apenas um assunto ou tarefa por vez. Se um *bug* for introduzido em uma funcionalidade específica, um *commit* isolado permite reverter (`git revert`) apenas aquela mudança meses depois sem perder o restante do trabalho feito no mesmo dia.

---

## 4. Conflitos de merge: causa, delimitadores e resolução
* **Por que ocorre:** Ocorre quando dois ramos (*branches*) diferentes modificam a **mesma linha do mesmo arquivo** (ou quando um ramo apaga um arquivo modificado no outro) e o Git não consegue decidir sozinho qual versão deve prevalecer.
* **Significado dos três delimitadores:**
  1. `<<<<<<< HEAD`: Marca o início do trecho como está no seu **ramo atual** (onde você está executando o *merge*).
  2. `=======`: Linha divisória que separa as duas versões em conflito.
  3. `>>>>>>> nome-do-ramo`: Marca o fim do trecho que está vindo do **ramo que está sendo integrado**.
* **Passos para resolver:**
  1. Abrir o arquivo conflitante e decidir manualmente qual código manter (ou combinar ambos).
  2. Apagar completamente os três delimitadores (`<<<<<<<`, `=======`, `>>>>>>>`).
  3. Salvar o arquivo e executar os testes para garantir que nada quebrou.
  4. Registrar a resolução com `git add <arquivo>` e finalizar com `git commit`.

---

## 5. Cinco tipos de arquivo que não devem ser versionados (`.gitignore`)
1. **Senhas, tokens e chaves de API (`.env`):** Risco grave de segurança e vazamento de credenciais em repositórios públicos ou compartilhados.
2. **Caches gerados automaticamente (`__pycache__/`, `*.pyc`):** Poluem o histórico com arquivos binários temporários que mudam a cada execução e geram conflitos desnecessários.
3. **Ambientes virtuais (`venv/`, `.venv/`):** Contêm milhares de arquivos pesados e específicos do sistema operacional de cada máquina, tornando o repositório lento.
4. **Saídas de execução e logs temporários (`*.log`, `output/`):** São resultados derivados do código, não código-fonte; versioná-los infla o repositório sem agregar valor.
5. **Conjuntos de dados muito grandes ou dados pessoais de terceiros (`*.csv` massivos, dumps de banco):** Podem ultrapassar o limite de tamanho do Git/GitHub e violar leis de proteção de dados (LGPD).

---

## 6. Por que remover uma credencial no commit seguinte não basta?
Porque o histórico do Git é **imutável**: mesmo que a credencial seja apagada no *commit* mais recente, ela continua gravada permanentemente nos *commits* anteriores da pasta `.git` e pode ser visualizada por qualquer pessoa que acessar o histórico (`git log` ou cliques nos *commits* antigos no GitHub). **O que deve ser feito:** considerar a credencial imediatamente comprometida, revogá-la e gerar uma nova senha/chave de API no serviço correspondente.

---

## 7. Por que Gestão de Configuração é pré-requisito para testes e auditoria?
Sem gestão de configuração, não existe **reprodutibilidade**: não há como garantir que os testes automatizados estejam rodando exatamente sobre a mesma versão de código, dependências e dados que irá para produção. Da mesma forma, uma auditoria exige rastreabilidade completa — saber **quem** alterou o quê, **quando** alterou e **por qual motivo** — o que só é possível por meio de um histórico de versões íntegro e controlado.
```[cite: 67, 68, 69, 70]
