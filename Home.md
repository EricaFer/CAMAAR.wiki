## Alunos
- Davi Paturi - 200016784
- Erica da Cunha Ferreira - 221038417
- Maria Clara Mendes Gonçalves - 190100168 
- Maria Eduarda Carvalho - 190092556

<hr>

### Quem ficou responsável por cada funcionalidade?

- Teste (Remover a relação questionário): Maria Clara
- Teste (Armazenar quais questionários o usuário respondeu): Davi
- Teste (Tirar da view): Maria Eduarda
- Wiki e documentação: Erica

## Sprint 3
|                                               | Pré-refatoração   | Pós-refatoração |
|-----------------------------------------------|-------------------|-----------------|
| Complexidade ciclomática                      |      X      |    96.03%       |
| ABC Score                                     |         X        |        95.87%      |
| Cobertura dos testes (RSpec)                  |     16.29%        |        24.43%   |
| Happy Path e Sad Path nas features do Cucumber|         X         |        X        |

<hr>

## Sprint 2
### Quem ficou responsável por cada funcionalidade?

- Remover a relação questionário: Maria Clara
- Armazenar quais questionários o usuário respondeu - Davi
- Tirar da view - Maria Eduarda
- Testes (RSpec) - Erica
- Kanban - Erica
- Wiki - Erica

<hr>

## Sprint 1
### Quem fez o papel de Scrum Master? E de Product Owner? 
- Erica da Cunha Ferreira - Scrum Master   
- Davi Paturi - Product Owner   

### Quais funcionalidades serão desenvolvidas? Quais serão as regras de negócio para cada funcionalidade?  

**_1. Remover a relação questionário_**

Agora, no banco de dados, o usuário está relacionado as suas respostas no questionário. Isto possibilita saber o que acada usuário respondeu, o que não é desejado, uma vez que o questionário deveria ser anônimo.

**_2. Armazenar quais questionários o usuário respondeu_**<br>

  Atualmente, as respostas dos questionários não são anônimas. A tarefa do grupo é fazer com que não seja possível identificar qual aluno respondeu cada questionário, sem permitir, no entanto, que um aluno possa responder duas vezes o mesmo questionário. 

**_3. Tirar da view_**<br>

Atualmente, um professor ou coordenador, ao acessar a página de relatório de um questionário, consegue visualizar quem respondeu o questionário e quais foram suas respostas.

 ### Quem ficou responsável por cada funcionalidade?

**_2. Armazenar quais questionários o usuário respondeu_**<br>

- Cenário Triste: Maria Clara Mendes Gonçalves
- Cenário Feliz: Erica da Cunha Ferreira

**_3. Tirar da view_**<br>

- Cenário Triste: Maria Eduarda Carvalho
- Cenário Feliz: Davi Paturi
 
### Qual a política de branching utilizada pelo grupo? 

Foi decidido que seria criado um branch por feature que depois seria feito um pull request para a branch da sprint (branch `sprint-1`).