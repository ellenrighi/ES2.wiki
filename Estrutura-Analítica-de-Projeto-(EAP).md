# 1. Gerenciamento do projeto
## 1.1 Requisitos
### 1.1.1 Requisitos funcionais e não funcionais
### 1.1.2 Documento de especificação de requisitos
## 1.2 EAP (Estrutura Analítica do Projeto)
## 1.3 Estimativas de Esforço
### 1.3.1 Estimativa via Análise de Pontos de Função (APF)
### 1.3.2 Estimativa via Planning Poker (pacotes de trabalho da EAP)
## 1.4 Custo e Orçamento
### 1.4.1 Cálculo de custos do projeto
### 1.4.2 Definição do orçamento (linha de base)
## 1.5 Cronograma de Desenvolvimento
### 1.5.1 Sequenciamento das atividades
### 1.5.2 Gráfico de Gantt
### 1.5.3 Reuniões de equipe
## 1.6 Análise de Riscos
### 1.6.1 Listagem de riscos
### 1.6.2 Probabilidade x Impacto e priorização por exposição
### 1.6.3 Planos de contenção e contingência
## 1.7 Monitoramento e Controle
### 1.7.1 Burndown Chart (por iteração)
### 1.7.2 Análise de Valor Agregado (ao final de cada iteração)
## 1.8 Apresentações
# 2. Arquitetura e ambiente
## 2.1 Repositório de código
### 2.1.1 Inicialização e estruturação do projeto
Criar repositório base, definir estrutura modular de pastas e configurar arquivos essenciais (.gitignore, README e gerenciador de dependências)
### 2.1.2 Definição do fluxo de versionamento (GitFlow)
Padronizar branches por escopo (engine, gui, ai), convenção de commits e templates de Pull Request
### 2.1.3 Regras de proteção de branches
Bloquear direct push nas branches principais (main/develop) e exigir aprovação via Pull Request
## 2.2 Pipeline de CI/CD
### 2.2.1 Configuração do ambiente de CI
Configurar GitHub Actions com runner de execução e cache de dependências
### 2.2.2 Automação de build e compilação
Validar sintaxe e integridade do projeto automaticamente a cada Pull Request
### 2.2.3 Execução automatizada de testes unitários
Rodar suíte de testes do motor de jogo no pipeline, bloqueando merges com falhas
### 2.2.4 Verificação de qualidade e linting
Executar análise estática de código e checagem de formatação padronizada
### 2.2.5 Empacotamento do executável e release (CD)
Compilar o executável Python (PyInstaller), publicar no GitHub Releases e integrar o link de download com a landing page na Vercel
## 2.3 Modelagem e Representação de Dados
### 2.3.1 Escolha da representação do tabuleiro 
### 2.3.2 Representação das peças 
### 2.3.3 Informações do estado da partida 
## 2.4 Definição de Linguagens e Protocolos de Comunicação
### 2.4.1 Escolha das tecnologias utilizadas 
### 2.4.2 Comunicação entre motor , IA e interface 
# 3. Motor do jogo
## 3.1 Implementar regras de movimentação das peças
### 3.1.0 Estudar regras de movimentação das peças, xeque, xeque mate e empate
### 3.1.1 Desenvolver validador de limites do tabuleiro e movimentos proibidos
Nenhuma peça pode apontar para fora da matriz do tabuleiro (8x8)
Não podem haver movimentos que resultem em xeque do próprio rei
### 3.1.2 Desenvolver validor de colisão de peças e fogo amigo
Impedir movimento para casas já ocupadas por peças da mesma cor
### 3.1.3 Regras de movimentação do peão
Avanço de uma casa, opção de avanço duplo no primeiro movimento e captura na diagonal
### 3.1.4 Regras de movimentação do cavalo
movimento em "L" e permissão exclusiva para pular outras peças
### 3.1.5 Regras de movimentação do bispo
movimentação diagonal e bloqueio de caminho por outras peças
### 3.1.6 Regras de movimentação da torre
movimentação em linhas/colunas e bloqueio de caminho
### 3.1.7 Regras de movimentação da rainha
combinação das regras da Torre e do Bispo
### 3.1.8 Regras de movimentação do rei
uma casa em qualquer direção
### 3.1.9 Regras de promoção do peão
Detectar quando o peão alcança a 8ª ou 1ª fileira (dependendo da cor) e permitir a promoção para qualquer peça (exceto rei)
### 3.1.10 Regras do Roque
Criar flag de "primeiro movimento" para o Rei e para as Torres.
Validar se o caminho entre o Rei e a Torre está vazio
Executar a movimentação simultânea (Rei e Torre) para o Roque
### 3.1.11 Regras de captura en passant
Registrar o último movimento do peão adversário e permitir a captura en passant apenas no movimento imediatamente seguinte
## 3.2 Implementar validador de xeque, xeque mate e empate
### 3.2.1 Desenvolver validador de xeque
### 3.2.2 Desenvolver validador de xeque mate
### 3.2.3 Desenvolver validador de empate
## 3.3 Implementação dos estados do jogo
### 3.3.1 implementação da representação do tabuleiro 
### 3.3.2 implementação da representação das peças 
### 3.3.3 implementação do estado da partida
### 3.3.4 implementação dos turnos
# 4. Inteligência Artificial
## 4.1 Infraestrutura do agente de IA
### 4.1.1 Interface do agente
### 4.1.2 Integração com estado do jogo
### 4.1.3 Representação de movimentos
### 4.1.4 Validação de movimentos

## 4.2 Agente de movimentos aleatórios (para Demo?)
### 4.2.1 Geração de movimentos
### 4.2.2 Seleção aleatória
### 4.2.3 Execução da jogada
### 4.2.4 Integração com interface
### 4.2.5 Testes

## 4.3 Definição da representação do estado e movimentos
Como o estado do jogo será representado, importante pra aplicar o algoritmo de busca.
### 4.3.1 Representação do estado (conversa com a 4.1)
### 4.3.2 Cópia do estado
### 4.3.3 Aplicação de movimentos
### 4.3.4 Reversão de movimentos
### 4.3.5 Geração de sucessores

## 4.4 Função de avaliação
Critérios para o algoritmo decidir a sua jogada.
### 4.4.1 Avaliação material
### 4.4.2 Avaliação posicional
### 4.4.3 Mobilidade e controle do centro
### 4.4.4 Estados terminais
### 4.4.5 Composição da avaliação

## 4.5 Minimax
Algoritmo de busca mais comumente usado
### 4.5.1 Estrutura recursiva
### 4.5.2 Expansão da árvore
Representado como árvore mas não precisa ser estruturalmente uma árvore vai depender do 4.3
### 4.5.3 Avaliação dos nós
### 4.5.4 Propagação dos valores
### 4.5.5 Seleção da jogada
### 4.5.6 Controle de profundidade
### 4.5.7 Testes

## 4.6 Alpha-Beta Pruning 
É uma otimização do Minimax (Para a dificuldade e desempenho da IA #opicional#)
### 4.6.1 Implementação de Alpha
### 4.6.2 Implementação de Beta
### 4.6.3 Condição de poda
### 4.6.4 Ordenação de movimentos
### 4.6.5 Configuração
### 4.6.6 Testes de desempenho

## 4.7 Níveis de dificuldade
dificuldade básica item 4.2
### 4.7.1 Definição dos níveis
### 4.7.2 Configuração da profundidade
### 4.7.3 Configuração da estratégia
### 4.7.4 Integração com interface

## 4.8 Integração da IA
### 4.8.1 Fluxo de turnos
### 4.8.2 Jogador × IA
### 4.8.3 IA × IA
### 4.8.4 Integração com interface

## 4.9 Testes e avaliação
### 4.9.1 Testes funcionais
### 4.9.2 Testes de integração
### 4.9.3 Testes de desempenho
### 4.9.4 Testes de qualidade das decisões

# 5. Interface Gráfica
## 5.1 Estrutura da interface
### 5.1.1 Definição da biblioteca gráfica
### 5.1.2 Organização das telas

## 5.2 Tabuleiro e peças
### 5.2.1 Renderização do tabuleiro
### 5.2.2 Renderização das peças
### 5.2.3 Atualização após jogadas

## 5.3 Interação do jogador
### 5.3.1 Seleção de peças e casas
### 5.3.2 Envio da jogada para validação
### 5.3.3 Feedback de jogadas inválidas

## 5.4 Informações da partida
### 5.4.1 Indicação do turno
### 5.4.2 Destaque de movimentos
### 5.4.3 Indicação de xeque

## 5.5 Menu e configuração
### 5.5.1 Tela inicial
### 5.5.2 Configuração da partida
### 5.5.3 Início de nova partida

## 5.6 Integração com motor e IA
### 5.6.1 Integração GUI × Motor
### 5.6.2 Integração GUI × IA

## 5.7 Movimentações especiais
### 5.7.1 Promoção do peão
### 5.7.2 Atualização visual de roque e en passant

## 5.8 Fim de jogo
### 5.8.1 Exibição do resultado
### 5.8.2 Reinício ou retorno ao menu

## 5.9 Testes da interface
### 5.9.1 Testes de interação
### 5.9.2 Testes de integração


