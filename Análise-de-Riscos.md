# ANÁLISE DE RISCOS
## 1.Listagem de Riscos:
### R1 - Um integrante fica indisponível (Equipe):
Um dos membros do grupo não consegue continuar contribuindo por um período (doença, problema pessoal, sobrecarga com outras disciplinas) ou até desiste do curso/projeto, deixando suas tarefas sem responsável. 

### R2 - Divisão de tarefas desbalanceada (Equipe):
As tarefas do projeto são distribuídas de forma desigual entre os membros - alguém fica sobrecarregado com partes muito complexas enquanto outro fica com pouco trabalho, gerando atraso e desmotivação. 

### R3 - Integração tardia do código de diferentes membros (Processo):
Cada integrante desenvolve sua parte isoladamente e só tenta juntar tudo próximo do prazo final, quando surgem conflitos de código, incompatibilidades entre módulos e bugs difíceis de rastrear. 

### R4 - Requisitos mal entendidos entre os membros do grupo (Requisitos):
Diferentes integrantes interpretam um mesmo requisito da ERS de formas distintas (ex: como o Roque deve validar as casas atacadas), resultando em partes do sistema que não se encaixam ou comportamentos inconsistentes.

### R5 - Dependência de uma única pessoa que entende uma parte crítica do sistema (Equipe):
Apenas um membro do grupo compreende profundamente um módulo importante (ex: a engine de regras ou a IA), criando um gargalo: se essa pessoa falhar ou sair, ninguém mais consegue dar manutenção naquela parte.
 
### R6 - Falta de testes até o fim, entrega com bugs visíveis na apresentação (Qualidade):
O tempo reservado para testar o sistema é insuficiente ou inexistente, fazendo com que erros só apareçam durante a demonstração para o professor, prejudicando a nota e a credibilidade do trabalho.
 
### R7 - Bugs sutis na lógica de regras especiais (Técnico):
Erros difíceis de perceber em regras pouco comuns do xadrez (Roque, En Passant, Promoção, detecção de xeque-mate, detecção de empate, etc.), que só se manifestam em situações específicas do tabuleiro e passam despercebidos em testes superficiais. 

### R8 - Estouro de prazo do projeto (Gerencial):
O volume de requisitos é maior do que a equipe consegue entregar dentro do tempo disponível no semestre, resultando em atraso na entrega final ou em entrega incompleta. 

## 2.Matriz Probabilidade:

| Riscos | Descrição | Probabilidade | Impacto | Exposição |
| :--- | :--- | :---: | :---: | :---: |
| **R1** | Integrante indisponível | 20% | 0,6 | 0,12 |
| **R2** | Divisão de tarefas desbalanceada | 60% | 0,4 | 0,24 |
| **R3** | Integração tardia do código | 60% | 1,0 | 0,60 |
| **R4** | Requisitos mal entendidos | 40% | 0,8 | 0,32 |
| **R5** | Dependência de uma única pessoa | 40% | 0,6 | 0,24 |
| **R6** | Falta de testes até o fim | 40% | 0,6 | 0,24 |
| **R7** | Bugs sutis em regras especiais | 80% | 1,0 | 0,80 |
| **R8** | Estouro de prazo | 80% | 1,0 | 0,80 |

## 3.Prioridade por exposição:

### Prioridade Alta( ≥ 0,40): *R3, R7 e R8*
### Prioridade Média(0,20-0,40): *R2, R4,R5 e R6*
### Prioridade Baixa(≤ 0,20): *R1*

## 4.Prioridade por exposição:

R1 - Integrante indisponível
- **Contenção:** documentar decisões e progresso em local acessível a todos, evitando que o conhecimento fique só na cabeça de uma pessoa.
- **Contingência:** mapear desde o início quem poderia assumir cada módulo em caso de ausência de outro membro.

### R2 - Divisão de tarefas desbalanceada
- **Contenção:** distribuir tarefas por complexidade estimada e revisar a divisão a cada iteração.
- **Contingência:** se perceber desequilíbrio, redistribuir tarefas nas iterações seguintes em vez de manter a mesma divisão até o fim.

### R3 - Integração tardia do código
- **Contenção:** integrar o código com frequência (a cada poucos dias), não só perto do prazo final; usar repositório compartilhado desde o início do projeto.
- **Contingência:** se a integração final revelar muitos conflitos, dedicar um membro exclusivamente a resolvê-los enquanto os demais seguem trabalhando em partes menores e já integradas.

### R4 - Requisitos mal entendidos
- **Contenção:** revisar a ERS em grupo antes de começar a codificar, alinhando interpreTação de cada requisito.
- **Contingência:** se surgir divergência durante o desenvolvimento, resolver perguntando aos outros membros em vez de cada um assumir uma interpretação diferente.

### R5 - Dependência de uma única pessoa
- **Contenção:** evitar que só um membro mexa numa parte crítica do sistema; fazer revisões cruzadas de código.
- **Contingência:** se a pessoa ficar indisponível, outro membro assume com base na documentação deixada.

### R6 - Falta de testes até o fim
- **Contenção:** exigir que todo pull request só seja aprovado se vier acompanhado dos testes correspondentes à funcionalidade (ex: sem teste, sem merge).
- **Contingência:** se faltar tempo perto da entrega, priorizar testes nos requisitos Must have, que são os que mais pesam na avaliação.

### R7 - Bugs sutis em regras especiais
- **Contenção:** usar os cenários BDD já descritos na ERS (Roque, Promoção, Undo) como testes escritos antes de implementar cada regra; validar cada Épico do backlog isoladamente antes de integrar.
- **Contingência:** manter suíte de regressão rodando a cada mudança, se um bug aparecer perto da entrega, isolar o requisito afetado em vez de arriscar quebrar o restante do sistema.

### R8 - Estouro de prazo
- **Contenção:** planejar entregas em etapas curtas, fazendo primeiro o que é essencial para o jogo funcionar e só depois os extras (que já estão marcados por prioridade na especificação); acompanhar o progresso a cada semana para perceber atraso cedo..
- **Contingência:** se o prazo apertar, cortar primeiro os requisitos de menor prioridade (os marcados como "desejável" na especificação) e depois os de prioridade média, mantendo funcionando só o que é indispensável para o jogo rodar.

