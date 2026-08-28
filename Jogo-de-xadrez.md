**ESPECIFICAÇÃO DE REQUISITOS DE SOFTWARE**

Projeto: Jogo de Xadrez Single Player (Humano vs IA)

| IDENTIFICAÇÃO DO PROJETO E DISCIPLINA Disciplina: Engenharia de Software II | Curso: Ciência da Computação |
| :---- |

# **1\. Introdução e Visão Geral do Produto**

O presente documento estabelece a especificação de requisitos de software (ERS) para o desenvolvimento de um jogo de xadrez single-player (Jogador Humano vs Inteligência Artificial).

A solução incorpora persistência de dados em SGBD relacional estruturado na Terceira Forma Normal (3FN), possibilitando gravação de partidas, replay interativo lance a lance, métricas de desempenho e exportação/importação em notações internacionais (PGN e FEN).

## **1.1. Metodologia de Priorização e Elicitação**

Os requisitos funcionais foram priorizados utilizando a técnica MoSCoW:

**• Must have (Essencial):** Requisitos indispensáveis para o funcionamento do motor de regras e ciclo de jogo.

**• Should have (Importante):** Funcionalidades de alto valor agregado (ex: Replay, Desfazer Jogada, Relógio de Partida).

**• Could have (Desejável):** Recursos complementares (ex: Dicas de IA, Livro de Aberturas, Customização de Temas).

**• Won't have (Fora do Escopo Atual):** Multiplayer online em tempo real (reservado para versões futuras).

# **2\. Catálogo Detalhado de Requisitos Funcionais (RF)**

## **2.1. Módulo 1: Engine de Regras e Tabuleiro**

| ID | Nome do Requisito | Descrição Detalhada do Comportamento | Prioridade |
| :---- | :---- | :---- | :---- |
| **RF01** | Movimentação Legal Básica | Validar a movimentação estrita das 6 peças (Peão, Torre, Cavalo, Bispo, Dama e Rei), considerando obstáculos, limites do tabuleiro 8x8 e captura de peças adversárias. | **Must** |
| **RF02** | Movimento Especial: Roque | Implementar Roque Menor (O-O) e Roque Maior (O-O-O), validando se o Rei/Torre já se moveram, se as casas intermediárias estão livres e se o Rei passa por casas sob ataque. | **Must** |
| **RF03** | Movimento Especial: En Passant | Permitir a captura 'na passagem' por um peão caso o peão adversário tenha avançado duas casas no lance imediatamente anterior. | **Must** |
| **RF04** | Promoção de Peão e Subpromoção | Ao atingir a 8ª fileira (brancas) ou 1ª fileira (pretas), o peão deve ser promovido obrigatoriamente para Dama, Torre, Bispo ou Cavalo, conforme escolha do jogador. | **Must** |
| **RF05** | Detecção de Xeque | Identificar quando o Rei está sob ataque direto de uma ou mais peças adversárias, restringindo lances legais apenas àqueles que eliminam a ameaça. | **Must** |
| **RF06** | Detecção de Xeque-mate | Identificar quando o Rei está em xeque e não existe nenhum lance legal que elimine o ataque, declarando fim de jogo com vitória do atacante. | **Must** |
| **RF07** | Empate por Afogamento (Stalemate) | Encerrar a partida em empate caso o jogador do turno não esteja em xeque, porém não possua nenhum movimento legal restante. | **Must** |
| **RF08** | Empate por Material Insuficiente | Detectar automaticamente posições onde a vitória é matematicamente impossível (Rei vs Rei; Rei+Bispo vs Rei; Rei+Cavalo vs Rei; Rei+Bispo vs Rei+Bispo de mesma cor). | Should |
| **RF09** | Empate pela Regra dos 50 Lances | Declarar empate caso ocorram 50 lances consecutivos de ambos os lados sem nenhuma movimentação de peão e sem nenhuma captura. | Should |
| **RF10** | Empate por Repetição Tripla | Identificar quando a mesma posição exata de tabuleiro (mesmas peças, direitos de roque e en passant) se repete pela terceira vez na partida. | Should |

## **2.2. Módulo 2: Inteligência Artificial e Modos de Jogo**

| ID | Nome do Requisito | Descrição Detalhada do Comportamento | Prioridade |
| :---- | :---- | :---- | :---- |
| **RF11** | Níveis de Dificuldade da IA | Disponibilizar 3 níveis: Fácil (movimentação com avaliação material imediata depth=1), Médio (Minimax com Piece-Square Tables depth=2-3) e Difícil (Minimax \+ Poda Alfa-Beta depth=4+). | **Must** |
| **RF12** | Seleção de Cor do Jogador | Permitir ao usuário escolher jogar com as Brancas (iniciando a partida) ou com as Pretas (onde a IA executa o primeiro lance e o tabuleiro é invertido). | **Must** |
| **RF13** | Processamento Assíncrono da IA | O cálculo da jogada da IA deve ocorrer em thread de segundo plano (Worker Thread), impedindo o congelamento da interface gráfica durante o processamento. | **Must** |
| **RF14** | Livro de Aberturas (Opening Book) | Integrar uma base de aberturas consagradas (Ruy Lopez, Defesa Siciliana, Gambito da Dama) para respostas instantâneas nos primeiros 4 a 8 lances da IA. | Could |
| **RF15** | Sistema de Dica de Lance (Hint) | Disponibilizar funcionalidade onde o jogador pode solicitar uma sugestão do melhor lance para a posição atual, calculada pela engine de avaliação. | Could |

## **2.3. Módulo 3: Dinâmica da Partida e Usabilidade**

| ID | Nome do Requisito | Descrição Detalhada do Comportamento | Prioridade |
| :---- | :---- | :---- | :---- |
| **RF16** | Desfazer Jogada (Undo) | Permitir ao jogador desfazer seu último lance. O sistema deve reverter tanto a jogada da IA quanto a do jogador, restaurando o estado exato anterior. | Should |
| **RF17** | Desistir da Partida (Resign) | Permitir ao usuário abandonar a partida a qualquer momento, computando derrota e gravando o motivo no histórico. | **Must** |
| **RF18** | Oferta e Acordo de Empate | Disponibilizar botão de solicitação de empate, onde a IA decide aceitar ou recusar baseando-se na pontuação estática da posição. | Could |
| **RF19** | Controle de Tempo / Relógio | Permitir configuração de relógio: Sem Tempo, Partida Rápida (10 min), Blitz (5 min \+ 3s de incremento) e Personalizado, disparando derrota por tempo (Flag). | Should |
| **RF20** | Reiniciar Partida (Reset) | Permitir recomeçar o jogo imediatamente a partir da posição inicial sem necessidade de reiniciar a aplicação. | **Must** |

## **2.4. Módulo 4: Persistência de Dados e Banco Relacional**

| ID | Nome do Requisito | Descrição Detalhada do Comportamento | Prioridade |
| :---- | :---- | :---- | :---- |
| **RF21** | Cadastro/Perfil do Jogador | Permitir o registro e identificação de perfil com nome, avatar e histórico de pontuação para personalização das estatísticas. | **Must** |
| **RF22** | Gravação Automática de Partidas | Persistir no banco de dados relacional todas as partidas finalizadas (ID, jogadores, data/hora, resultado, motivo de término, FEN final e texto PGN). | **Must** |
| **RF23** | Persistência Lance a Lance | Registrar na tabela de lances cada jogada executada com notação SAN, UCI, snapshot FEN após o lance e tempo gasto em milissegundos. | **Must** |
| **RF24** | Consulta de Histórico com Filtros | Exibir tela de partidas anteriores permitindo filtrar por data, nível de IA enfrentado, resultado (Vitória/Derrota/Empate) e duração. | **Must** |
| **RF25** | Replay Interativo de Partidas | Permitir carregar qualquer partida do banco e reproduzi-la interativamente através de botões: Primeiro Lance, Anterior, Próximo, Último e Auto-Play. | Should |
| **RF26** | Exportação e Importação PGN | Permitir exportar a partida em arquivo de texto .pgn compatível com Lichess/Chess.com e importar partidas externas para análise. | Should |
| **RF27** | Carga e Exportação de FEN | Permitir iniciar uma partida ou tabuleiro de treino a partir de uma string FEN válida inserida pelo usuário. | Could |
| **RF28** | Dashboard de Estatísticas | Exibir métricas consolidadas: total de jogos, taxa de vitória com brancas/pretas, taxa de vitória por nível de IA e tempo médio por partida. | Should |

## **2.5. Módulo 5: Interface Gráfica e Feedback Visual**

| ID | Nome do Requisito | Descrição Detalhada do Comportamento | Prioridade |
| :---- | :---- | :---- | :---- |
| **RF29** | Feedback de Casas Legais | Ao selecionar uma peça, destacar com marcadores visuais no tabuleiro todas as casas de destino legais para onde ela pode se mover. | **Must** |
| **RF30** | Destaque de Xeque e Último Lance | Realçar visualmente em vermelho a casa do Rei sob xeque e destacar em tom suave as casas de origem e destino da última jogada efetuada. | **Must** |
| **RF31** | Histórico Lateral em Notação SAN | Exibir em painel lateral a lista de lances em notação algébrica padrão (ex: 1\. e4 e5 2\. Nf3 Nc6), com rolagem automática para o último lance. | **Must** |
| **RF32** | Efeitos Sonoros e Temas Visuais | Emitir sons para lances normais, capturas, xeques e fim de partida, permitindo habilitar/desabilitar áudio e escolher temas de tabuleiro. | Should |

# **3\. Catálogo Detalhado de Requisitos Não-Funcionais (RNF) — ISO/IEC 25010**

Os requisitos não-funcionais especificam restrições de qualidade, desempenho, manutenibilidade e segurança, mapeados de acordo com a norma internacional ISO/IEC 25010\.

| ID | Característica ISO 25010 | Subcaracterística | Descrição e Critério Técnico de Aceitação | Métrica / Alvo Mensurável |
| :---- | :---- | :---- | :---- | :---- |
| **RNF01** | Eficiência de Desempenho | Comportamento Temporal | O tempo total para validação de qualquer jogada pelo motor de regras não deve ultrapassar 30 ms em hardware padrão. | Latência \< 30 ms |
| **RNF02** | Eficiência de Desempenho | Comportamento Temporal | O cálculo de lances pela IA não deve exceder 1.5s nos níveis Fácil/Médio e 3.5s no nível Difícil (com Alpha-Beta). | Tempo IA \<= 3.5 s |
| **RNF03** | Eficiência de Desempenho | Utilização de Recursos | O consumo de memória da aplicação em tempo de execução não deve exceder 150 MB de Heap RAM. | RAM \<= 150 MB |
| **RNF04** | Eficiência de Desempenho | Capacidade / Fluidez | A interface gráfica deve responder a interações do usuário e renderizar movimentos a uma taxa mínima estável de 60 quadros por segundo. | Taxa \>= 60 FPS |
| **RNF05** | Manutenibilidade | Modularidade | O Domínio puro (regras de xadrez) não deve possuir dependências externas de bibliotecas de interface gráfica ou drivers de banco (Clean Architecture). | Acoplamento Ce \= 0 |
| **RNF06** | Manutenibilidade | Testabilidade | A cobertura de testes automatizados unitários e de integração deve atingir no mínimo 85% das linhas e branches do módulo de regras. | Cobertura \>= 85% |
| **RNF07** | Manutenibilidade | Modificabilidade | Nenhum método das classes do domínio ou da engine de validação deve ultrapassar a complexidade ciclomática de McCabe igual a 10\. | **v(G) \<= 10 por método** |
| **RNF08** | Manutenibilidade | Conformidade | O código-fonte deve aderir a convenções de nomenclatura e estilo oficiais (Java Code Conventions / Clean Code), documentado via Javadoc. | Zero avisos críticos |
| **RNF09** | Confiabilidade | Maturidade & Robustez | O sistema deve possuir invariantes de domínio defensivas, garantindo taxa de falha zero na validação e transição de estados de partida. | 0 estados ilegais |
| **RNF10** | Confiabilidade | Tolerância a Falhas | Se o cálculo da IA atingir o tempo limite (timeout), o algoritmo deve retornar o melhor lance computado até a profundidade anterior sem travar. | Fallback Gracioso |
| **RNF11** | Confiabilidade | Recuperabilidade | As operações de gravação de partidas no banco relacional devem ser transacionais (ACID), evitando registros corrompidos em caso de falha. | Rollback Automático |
| **RNF12** | Segurança | Integridade de Dados | O acesso ao banco de dados relacional deve utilizar exclusivamente Prepared Statements / ORM seguro, prevenindo vulnerabilidades de SQL Injection. | Zero SQL Injection |
| **RNF13** | Segurança | Não Repúdio & Parser | O parser de importação de arquivos PGN e strings FEN deve conter validação sintática estrita antes de instanciar o tabuleiro em memória. | Parser Sanitizado |
| **RNF14** | Usabilidade | Reconhecimento Visual | Ao clicar em uma peça, a iluminação das casas legais de destino deve ser exibida ao usuário em tempo inferior a 16 milissegundos. | Render \< 16 ms |
| **RNF15** | Usabilidade | Acessibilidade | O contraste de cores entre as peças, tabuleiro e indicadores deve atender à diretriz WCAG 2.1 AA (mínimo de 4.5:1 para elementos de texto e UI). | Contraste \>= 4.5:1 |
| **RNF16** | Portabilidade | Adaptabilidade | O sistema deve ser compilável e executável de maneira uniforme nos sistemas operacionais Windows 10/11 e distribuições Linux x64. | Multiplataforma |

# **4\. Caso de uso**

## **4.1. UC01: Execução de Roque Menor e Maior**

**Como:** Jogador de xadrez

**Eu quero:** Realizar a jogada de Roque quando as condições forem favoráveis

**Para:** Proteger o meu Rei e conectar as Torres rapidamente na abertura.

| CENÁRIO BDD: Roque Menor Válido das Brancas Dado que o Rei Branco está na casa "e1" e a torrebBranca está na casa "h1" e nenhuma dessas duas peças foi movida anteriormente na partida e as casas "f1" e "g1" estão completamente desocupadas e o rei branco NÃO está em xeque no momento e as casas "f1" e "g1" NÃO estão sob ataque de nenhuma peça preta quando o jogador move o Rei de "e1" para "g1" então o movimento deve ser aprovado como VÁLIDO e o Rei Branco deve ser posicionado na casa "g1" e a torre branca deve ser movida automaticamente de "h1" para "f1" e o lance deve ser registrado na notação SAN como "O-O" |
| :---- |

## **4.2. UC02: Promoção de Peão com Subpromoção Tática**

**Como:** Jogador em final de partida

**Eu quero:** Escolher qual peça meu peão se tornará ao alcançar a oitava fileira

**Para:** Maximizar a vantagem ou evitar empate por afogamento (promovendo para Torre ou Cavalo).

| CENÁRIO BDD: Subpromoção para Cavalo com Xeque Dado que o peão Branco está na casa "c7" e a casa "c8" está livre, quando o jogador move o peão para a casa "c8" então o sistema deve exibir a janela de diálogo para seleção de peça (Dama, Torre, Bispo, Cavalo) e o jogador seleciona a peça "CAVALO" então o peão em "c8" é substituído por um Cavalo Branco e o lance deve ser registrado como "c8=N+" caso coloque o Rei Preto em xeque imediato |
| :---- |

## **4.3. UC03: Reversão de Lance (Undo) em Partida Single Player**

**Como:** Jogador de xadrez jogando contra a IA

**Eu quero:** Desfazer minha última jogada equivocada

**Para:** Explorar variantes táticas e aprender com meus erros.

| CENÁRIO BDD: Desfazer Jogada Reverte Turno Completo Dado que o jogador humano jogou "e2-e4" e a IA respondeu imediatamente com "e7-e5", quando o jogador clica no botão "Desfazer Jogada" então o lance da IA ("e7-e5") deve ser desfeito do tabuleiro e do banco e o lance do jogador ("e2-e4") deve ser desfeito em seguida e o tabuleiro deve retornar ao estado e turno imediatamente anteriores ao lance "e2-e4" e o turno ativo deve retornar para o jogador |
| :---- |

# **6\. Regras de Negócio**

| Código | Nome da Regra | Definição Rigorosa da Invariante |
| :---- | :---- | :---- |
| **RN01** | Invariante de Auto-Xeque | Nenhum jogador pode executar um lance que resulte ou mantenha o seu próprio Rei na condição de Xeque. |
| **RN02** | Exclusividade de Turno | O jogo alterna estritamente entre Brancas e Pretas. A IA não pode agir fora de seu turno e o jogador não pode intervir durante o cálculo da máquina. |
| **RN03** | Atomicidade do Lance | Um lance é considerado indivisível. A movimentação gráfica, atualização do snapshot FEN, registro no histórico e disparo de som devem ocorrer sincronizadamente. |
| **RN04** | Irreversibilidade de Fim de Jogo | Uma vez detectado Xeque-mate, Afogamento ou Resignação, o estado da partida é congelado no banco e nenhuma nova jogada é aceita. |
| **RN05** | Validação FEN | Toda string FEN carregada deve conter os 6 campos obrigatórios: disposição das peças, jogador da vez, direitos de roque, casa en passant, relógio de meio-lances e número do lance. |

# **7\. Referências Bibliográficas e Normativas**

1\. SOMMERVILLE, Ian. Software Engineering. 10\. ed. Boston: Pearson, 2016\.

2\. PRESSMAN, Roger S.; MAXIM, Bruce R. Software Engineering: A Practitioner's Approach. 9\. ed. New York: McGraw-Hill, 2020\.

## É**PICO 1: Movimentação Básica das Peças (Move Generation)**

Dica de Poker: Quebrar por peça permite estimar complexidades diferentes (ex: Cavalo não calcula obstrução, Dama/Torre calculam raios).

### **US-01: Movimento Básico do Peão**

* Descrição: Validar avanço de 1 casa para frente, avanço de 2 casas no primeiro movimento e capturas diagonais de 1 casa.

* Critérios de Aceite:

  * Não mover para trás ou para os lados.

  * Bloqueado se houver peça à frente (não captura para frente).

  * Avanço duplo só permitido na fileira inicial (2ª para brancas, 7ª para pretas) se as duas casas estiverem livres.

### **US-02: Movimentação e Captura da Torre**

* Descrição: Validar movimentação ortogonal (linhas e colunas) em qualquer distância.

* Critérios de Aceite:

  * Interromper movimento no limite do tabuleiro ou no obstáculo.

  * Não saltar peças (amigas ou inimigas).

  * Permitir captura substituindo a primeira peça adversária no trajeto.

### **US-03: Movimentação e Captura do Bispo**

* Descrição: Validar movimentação diagonal em qualquer distância.

* Critérios de Aceite:

  * Manter-se sempre nas casas da mesma cor de origem.

  * Não saltar peças.

  * Permitir captura substituindo a primeira peça adversária no trajeto diagonal.

### **US-04: Movimentação e Captura do Cavalo**

* Descrição: Validar movimentação em "L" (2 casas em um eixo e 1 no perpendicular).

* Critérios de Aceite:

  * Saltar sobre quaisquer peças intermediárias.

  * Permitir captura se a casa de destino estiver ocupada por peça adversária.

  * Impedir destino ocupado por peça amiga.

### **US-05: Movimentação e Captura da Dama**

* Descrição: Validar movimentação combinada (linhas, colunas e diagonais) em qualquer distância.

* Critérios de Aceite:

  * Reutilizar/aplicar regras de Torre e Bispo.

  * Não saltar peças.

  * Capturar na primeira peça adversária do trajeto.

### **US-06: Movimentação Básica do Rei**

* Descrição: Validar movimentação de 1 casa em qualquer direção (ortogonal ou diagonal).

* Critérios de Aceite:

  * Restrito a exatamente 1 casa adjacente.

  * Captura permitida se casa de destino tiver peça adversária.

  * (Nota: restrição de xeque é estimada em história separada).

---

## **📦 ÉPICO 2: Movimentos Especiais**

### **US-07: Movimento Especial – Roque Menor (O-O)**

* Descrição: Implementar e validar o roque do lado do Rei.

* Critérios de Aceite:

  * Rei e Torre H não podem ter se movido anteriormente.

  * Casas intermediárias (f1/g1 ou f8/g8) devem estar desocupadas.

  * Rei não pode estar em xeque, nem passar por casas atacadas, nem terminar em casa atacada.

  * Move o Rei 2 casas para a ala do Rei e a Torre para a casa adjacente interna.

### **US-08: Movimento Especial – Roque Maior (O-O-O)**

* Descrição: Implementar e validar o roque do lado da Dama.

* Critérios de Aceite:

  * Rei e Torre A não podem ter se movido anteriormente.

  * As 3 casas intermediárias (b1/c1/d1 ou b8/c8/d8) devem estar desocupadas.

  * Rei não pode estar em xeque, nem passar por c1/d1 (ou c8/d8) se estiverem atacadas.

  * Move o Rei 2 casas para a ala da Dama e a Torre para a casa adjacente interna.

### **US-09: Estado e Detecção de En Passant**

* Descrição: Registrar a casa alvo de En Passant quando um peão faz avanço duplo.

* Critérios de Aceite:

  * Registrar a coordenada da casa "pulada" no histórico/estado do turno.

  * Invalidar o direito de En Passant imediatamente no próximo turno se não for executado.

### **US-10: Execução da Captura En Passant**

* Descrição: Permitir que o peão adjacente capture o peão adversário na diagonal para a casa vazia registrada.

* Critérios de Aceite:

  * Peão capturante move-se para a casa atrás do peão adversário.

  * Peão adversário é removido do tabuleiro.

### **US-11: Promoção de Peão (Dama)**

* Descrição: Ao atingir a 8ª/1ª fileira, transformar o peão em Dama.

* Critérios de Aceite:

  * Identificar quando o destino do peão é a última fileira.

  * Substituir a peça peão por Dama no estado do tabuleiro.

### **US-12: Subpromoção de Peão (Torre, Bispo, Cavalo)**

* Descrição: Permitir a escolha de peças alternativas na promoção.

* Critérios de Aceite:

  * Permitir que o jogador selecione explicitamente entre: Torre, Bispo ou Cavalo.

  * Impedir promoção para outro Rei ou manutenção como Peão.

---

## **📦 ÉPICO 3: Validação de Xeque e Legalidade Estrita**

### **US-13: Identificação de Casas Atacadas (Attack Map)**

* Descrição: Algoritmo para mapear todas as casas controladas/ameaçadas pelas peças adversárias.

* Critérios de Aceite:

  * Considerar raios de ataque de peões (apenas diagonais) e peças de longo alcance.

  * Servir de base para validação de xeque e roque.

### **US-14: Detecção de Xeque**

* Descrição: Identificar se o Rei está sob ataque direto no início ou término de um lance.

* Critérios de Aceite:

  * Retornar true se a posição do Rei estiver contida no mapa de ataque inimigo.

  * Identificar quais peças estão dando o xeque (simples ou duplo).

### **US-15: Restrição de Lances Ilegais (Auto-Xeque / Peças Cravadas)**

* Descrição: Impedir qualquer movimento que deixe ou coloque o próprio Rei em xeque.

* Critérios de Aceite:

  * O Rei não pode se mover para casas sob ataque.

  * Peças cravadas não podem sair da linha de ataque se expuserem o Rei.

  * Simular o lance antes de confirmar: se o Rei ficar em xeque, o lance é rejeitado.

### **US-16: Filtragem de Resposta ao Xeque**

* Descrição: Quando em xeque, limitar lances válidos apenas aos que anulam a ameaça.

* Critérios de Aceite:

  * Permitir apenas: mover o Rei para casa segura, capturar a peça agressora ou interpor uma peça na linha de ataque.

  * Em caso de xeque duplo, forçar exclusivamente o movimento do Rei.

---

## **📦 ÉPICO 4: Condições de Vitória e Fim de Partida**

### **US-17: Detecção de Xeque-Mate**

* Descrição: Declarar fim de jogo com vitória quando o Rei estiver em xeque e não houver lance legal.

* Critérios de Aceite:

  * Condição: Rei em Xeque \== true E Total de Lances Legais Disponíveis \== 0\.

  * Encerrar o jogo e definir o jogador do turno como derrotado.

---

## **📦 ÉPICO 5: Condições de Empate (Draws)**

### **US-18: Empate por Afogamento (Stalemate)**

* Descrição: Declarar empate se o jogador da vez não tiver movimentos legais e não estiver em xeque.

* Critérios de Aceite:

  * Condição: Rei em Xeque \== false E Total de Lances Legais Disponíveis \== 0\.

  * Declarar empate imediato.

### **US-19: Empate por Material Insuficiente (Casos Simples)**

* Descrição: Detectar fim de jogo automático quando restar apenas:

  * Rei vs Rei

  * Rei \+ Bispo vs Rei

  * Rei \+ Cavalo vs Rei

* Critérios de Aceite:

  * Fim de jogo e empate imediato ao atingir qualquer uma dessas configurações.

### **US-20: Empate por Material Insuficiente (Bispos de Mesma Cor)**

* Descrição: Detectar empate quando restarem apenas Rei \+ Bispo vs Rei \+ Bispo com ambos os bispos em casas da mesma cor.

* Critérios de Aceite:

  * Validar a cor da casa de ambos os bispos (ex: ambos em casas claras ou ambos em escuras).

  * Não disparar empate se os bispos forem de cores opostas.

### **US-21: Contador de Meios-Lances (Regra dos 50 Lances)**

* Descrição: Manter um contador de lances sem captura e sem avanço de peão (Halfmove Clock).

* Critérios de Aceite:

  * Incrementar \+1 a cada lance de qualquer peça que não seja peão e não gere captura.

  * Zerar o contador imediatamente se houver avanço de peão ou qualquer captura.

### **US-22: Declaração de Empate pela Regra dos 50 Lances**

* Descrição: Declarar/oferecer empate quando o contador atingir 100 meios-lances (50 lances completos de ambos os lados).

* Critérios de Aceite:

  * Disparar evento de empate quando o contador atingir 100\.

### **US-23: Snapshot de Posição para Histórico (Base para Repetição)**

* Descrição: Gerar um identificador único/hash do estado atual do tabuleiro (ex: notação FEN ou Zobrist Hashing).

* Critérios de Aceite:

  * O estado deve incluir: disposição de peças, vez de jogar, direitos de roque ativos e casa de en passant disponível.

  * Salvar em uma lista/mapa de histórico da partida.

### **US-24: Empate por Repetição Tripla**

* Descrição: Detectar quando a mesma posição exata ocorrer pela 3ª vez na partida.

* Critérios de Aceite:

  * Consultar o mapa de snapshots a cada turno.

  * Se a contagem do mesmo hash/estado for igual a 3, declarar ou habilitar reivindicação de empate.

---

