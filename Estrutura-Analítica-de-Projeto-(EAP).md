# 1. Gerenciamento do projeto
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
### 3.2.0 Estudar regras de xeque, xeque mate e empate
### 3.2.1 Desenvolver validador de xeque
### 3.2.2 Desenvolver validador de xeque mate
### 3.2.3 Desenvolver validador de empate
# 4. Inteligencia artificial
# 5. Interface Gráfica