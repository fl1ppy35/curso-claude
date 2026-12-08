# Claude 101 em português

Curso pessoal para aprender a usar o Claude, em português, seguindo a estrutura do
[Claude 101](https://academy.claude.com/courses/claude-101) da Anthropic Academy:
13 aulas em 4 módulos, mais um quiz final. O texto é original, não é tradução.

Alunos: Felipe, Arthur e Dayane, cada um com o próprio perfil.

## Onde está

| O quê | Endereço | Observação |
|---|---|---|
| Curso no ar | https://fl1ppy35.github.io/curso-claude/ | É o link de uso. Publicado pelo GitHub Pages. |
| Repositório | https://github.com/fl1ppy35/curso-claude | Público. Branch `main`, pasta raiz. |
| Cópia no Claude | https://claude.ai/artifact/6JaP3Z6gPf7J3Do7VHv4DJ | Privada, só o dono abre. Reserva. |

O progresso do site e o da cópia no Claude são separados. Para estudar, usar sempre o site.

## Estado em 8 de dezembro de 2026

Tudo publicado e conferido no ar.

- Conteúdo conferido com o curso oficial em dezembro de 2026.
- Quizzes com alternativas embaralhadas a cada tentativa e de tamanho equilibrado.
- Práticas com comprovação: o aluno cola o prompt que usou e confere três itens.
- Versão das práticas para o Arthur, com exemplos de escola, computador, jogos e jiu-jitsu.
- Aquecimento, treino com correção na hora, esquemas e glossário.
- Perfis fechados por código de acesso de 4 dígitos.
- Visual sóbrio e neutro, com painel do aluno e índice da aula.
- Link enviado por e-mail ao Felipe e ao Arthur.

Pendências de quem usa, não do código:

- Cada aluno cria o próprio código no primeiro acesso. Quem entra primeiro num perfil é quem
  define o código dele.
- A Dayane ainda não recebeu o link.

## Como cada aula funciona

1. Aquecimento: da aula 2 em diante, uma pergunta sorteada de aula anterior. Não conta nota.
2. Explicação: leitura de 3 a 6 minutos, com esquemas.
3. Treino: nas aulas 2 e 3, exercício de classificar com correção na hora.
4. Prática: exercício para fazer no Claude, no computador. O aluno cola o prompt que usou e
   confere três itens.
5. Quiz: três ou quatro perguntas, com correção e explicação na hora.
6. Conclusão: liberada depois do quiz. Com as 13 aulas concluídas e 70% no quiz final de
   15 perguntas, sai o certificado.

A aula 9, busca corporativa, é opcional para quem está começando: o recurso só existe nos
planos Team e Enterprise, e a prática é uma simulação com um projeto.

## Perfis e código de acesso

Cada aluno abre o próprio perfil com um código de 4 dígitos, criado no primeiro acesso.
Com o perfil fechado, a página não mostra progresso, respostas nem anotações de ninguém.

- O perfil continua aberto ao recarregar a página e fecha quando a aba é fechada.
- Cinco códigos errados seguidos bloqueiam o perfil por 30 segundos.
- Quem esquece o código só recupera o perfil apagando o progresso dele, digitando APAGAR.
  Isso também permite que um aluno apague o perfil de outro, sem conseguir ver nada.
- É uma trava de tela para uso em família. Os dados continuam no armazenamento do navegador,
  então não protege contra quem souber inspecioná-lo.
- O progresso fica no navegador em que o aluno estuda. Para levar a outro aparelho, usar
  "Progresso e código de acesso" no fim da tela inicial.

## Arquivos

- `index.html`: a página inteira. Visual, navegação, trava, quizzes e progresso.
- `curso.js`: o conteúdo. Aulas, práticas, quizzes, treinos, glossário e recados.
- `README.md`: este documento.

O conteúdo fica separado da página de propósito: para mudar texto de aula ou pergunta de
quiz, só o `curso.js` muda.

### O que existe dentro de `curso.js`

- `alunos`: os três perfis. `recado` é a mensagem que aparece na tela inicial do aluno.
- `modulos`: os quatro módulos e a conclusão.
- `aulas`: de 1 a 13. Cada uma tem `secoes` (o texto), `pratica`, `quiz` e, em algumas,
  `treino`.
- `pratica.arthur`: a versão da prática para o Arthur. Um bloco com outro nome de aluno
  funciona do mesmo jeito.
- `quizFinal`: as 15 perguntas e o mínimo para aprovar.
- `glossario`: os termos, com a aula em que cada um é explicado.
- `versaoQuiz`: aumentar em 1 sempre que as perguntas mudarem. Isso descarta as respostas
  já marcadas, sem apagar aulas concluídas nem anotações.

## Como publicar uma mudança

1. Alterar `curso.js` ou `index.html` nesta pasta e fazer o commit.
2. No GitHub Desktop, conferir que o repositório selecionado é `curso-claude`.
3. Clicar em "Push origin".
4. Esperar cerca de um minuto. O GitHub Pages atualiza o site sozinho.
5. Se a tela antiga continuar aparecendo, é cache do navegador. No Safari, Cmd+Option+E e
   recarregar.

A cópia no Claude não atualiza sozinha. Ela precisa ser republicada a cada mudança.

## Antes de mexer no texto das aulas

O curso oficial muda a cada poucos meses. Entre setembro e dezembro de 2026 mudaram os
planos em que cada recurso existe, os caminhos de menu e o nome de recursos.

- Reler as 13 aulas oficiais antes de alterar o conteúdo. As páginas abrem sem login.
- Os nomes de menu no curso são tradução do inglês e podem aparecer diferentes na tela.
- Preferir pergunta de conceito a pergunta sobre "em qual plano". A segunda envelhece rápido.
- Ao criar pergunta, manter as quatro alternativas com tamanho parecido.

## Histórico

| Data | O que entrou |
|---|---|
| 23/09/2026 | Primeira versão: 13 aulas, práticas, quizzes e progresso por aluno. |
| 24/09/2026 | Repositório público e GitHub Pages no ar. |
| 08/12/2026 | Quiz embaralhado e equilibrado. Conteúdo reconferido com o curso oficial. Quiz final com explicações. |
| 08/12/2026 | Didática: práticas do Arthur, aquecimento, treino, comprovação, esquemas e glossário. |
| 08/12/2026 | Trava por código de acesso em cada perfil. |
| 08/12/2026 | Visual sóbrio e neutro, painel do aluno e índice da aula. |
| 08/12/2026 | Cópia no Claude atualizada e link enviado por e-mail. |
