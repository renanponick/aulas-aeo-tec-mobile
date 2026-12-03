# AEO – Desenvolvimento de Jogos de Cartas para Dispositivos Móveis

## 1. Contextualização

Com a evolução dos dispositivos móveis, os jogos digitais tornaram-se uma das principais formas de entretenimento, permitindo que pessoas interajam e compartilhem experiências independentemente de sua localização.

O desenvolvimento de jogos para dispositivos móveis envolve diversos conhecimentos relacionados à programação, comunicação visual, organização de interfaces, arquitetura de software, interatividade, usabilidade e acessibilidade.

Nesta Atividade de Ensino Orientada (AEO), as equipes serão desafiadas a transformar um jogo de cartas tradicional em uma experiência digital, aplicando os conhecimentos desenvolvidos ao longo da unidade curricular e realizando pesquisas complementares de forma autônoma.

## 2. Desafio

Cada equipe deverá escolher um dos seguintes jogos de cartas para desenvolver uma versão digital voltada para dispositivos móveis:

- UNO;
- TRUCO.

O aplicativo deverá possibilitar a realização de partidas tanto no modo online quanto no modo offline, respeitando as principais regras do jogo escolhido e proporcionando uma experiência intuitiva aos jogadores.

As equipes terão liberdade para definir a identidade visual, a organização das telas, os elementos gráficos, os recursos de interação e as tecnologias utilizadas, desde que respeitem os requisitos mínimos estabelecidos.

O desenvolvimento deverá ocorrer de maneira incremental ao longo da unidade curricular, por meio de atividades extraclasse, pesquisas, experimentações e entregas parciais acompanhadas pelos docentes.

## 3. Requisitos mínimos

### Interface gráfica

- Tela inicial do jogo.
- Tela de seleção do modo de jogo.
- Tela de instruções e regras.
- Tela principal da partida.
- Tela ou componente de apresentação dos resultados.
- Identidade visual própria.
- Interface responsiva, priorizando dispositivos móveis.
- Elementos gráficos adequados à interação por toque.

### Funcionalidades

- Iniciar uma nova partida.
- Distribuir e organizar as cartas.
- Controlar a ordem dos jogadores.
- Permitir a realização de jogadas.
- Validar as jogadas conforme as regras definidas.
- Controlar a pontuação ou as condições de vitória.
- Informar ao jogador quando é sua vez de jogar.
- Apresentar mensagens de feedback.
- Identificar o vencedor.
- Reiniciar ou encerrar uma partida.

### Modos de jogo

**Modo offline:** possibilitar a realização de partidas sem conexão com a internet, podendo utilizar o compartilhamento do mesmo dispositivo entre jogadores ou adversários controlados por uma lógica automatizada simples.

**Modo online:** possibilitar que jogadores utilizando dispositivos diferentes participem de uma mesma partida por meio de uma conexão de rede ou internet.

Não será obrigatória a implementação de inteligência artificial avançada, sistemas de autenticação, rankings globais, sistemas de amizades ou outras funcionalidades que ultrapassem o escopo inicial do projeto.

## 4. Etapas de desenvolvimento

O projeto será dividido em entregas progressivas. Cada etapa deverá ser apresentada ao professor para validação, identificação de dificuldades e definição dos próximos passos.

### Entrega 1: Pesquisa e definição do projeto

A equipe deverá:

- Escolher o jogo que será desenvolvido.
- Pesquisar e documentar suas principais regras.
- Definir qual variação das regras será utilizada.
- Pesquisar pelo menos dois jogos digitais semelhantes.
- Identificar características positivas e negativas das interfaces pesquisadas.
- Pesquisar as diferenças entre aplicativos nativos, híbridos e Progressive Web Apps (PWA).
- Definir as funcionalidades iniciais do projeto.

**Entregável:** documento contendo a proposta do projeto, regras do jogo, referências pesquisadas e funcionalidades previstas.

**Validação do professor:**

- Clareza na definição das regras.
- Compreensão da proposta.
- Qualidade das pesquisas realizadas.
- Viabilidade técnica do projeto.

### Entrega 2: Prototipação e comunicação visual

A equipe deverá:

- Definir a identidade visual do jogo.
- Escolher cores, tipografia, ícones e elementos gráficos.
- Elaborar a representação visual das cartas.
- Desenvolver os protótipos das telas.
- Definir os fluxos de navegação.
- Pesquisar princípios de usabilidade e acessibilidade para dispositivos móveis.

Os protótipos poderão ser desenvolvidos em papel ou utilizando ferramentas digitais.

**Entregável:** protótipo das interfaces e fluxo de navegação do aplicativo.

**Validação do professor:**

- Organização dos elementos gráficos.
- Coerência da identidade visual.
- Legibilidade das informações.
- Facilidade de navegação.
- Adequação das interfaces aos dispositivos móveis.

### Entrega 3: Implementação da interface gráfica

A equipe deverá:

- Configurar o ambiente de desenvolvimento.
- Implementar as telas planejadas.
- Desenvolver os componentes visuais das cartas.
- Implementar a navegação entre as telas.
- Adaptar os elementos gráficos para diferentes tamanhos de dispositivos.
- Otimizar os recursos visuais utilizados.
- Pesquisar boas práticas de desenvolvimento e padrões recomendados pelo W3C.

Nesta etapa, não será necessário que as regras do jogo estejam implementadas.

**Entregável:** primeira versão executável do aplicativo, com as interfaces gráficas e a navegação implementadas.

**Validação do professor:**

- Correspondência entre protótipo e implementação.
- Organização do código-fonte.
- Responsividade.
- Funcionamento da navegação.
- Qualidade dos elementos visuais.

### Entrega 4: Implementação da lógica do jogo

A equipe deverá:

- Definir como as cartas serão representadas na programação.
- Implementar a criação e o embaralhamento do baralho.
- Implementar a distribuição das cartas.
- Controlar a ordem das jogadas.
- Implementar as regras básicas do jogo escolhido.
- Validar as ações dos jogadores.
- Controlar as condições de vitória.
- Pesquisar conceitos de arquitetura em camadas e Model View Controller (MVC).
- Separar, de maneira introdutória, a lógica do jogo de sua representação visual.

**Entregável:** versão do aplicativo que permita executar as principais ações de uma partida.

**Validação do professor:**

- Funcionamento da distribuição de cartas.
- Controle adequado dos turnos.
- Validação das jogadas.
- Aplicação das regras definidas.
- Organização das responsabilidades do código.
- Compreensão da lógica implementada pelos integrantes.

### Entrega 5: Modo offline

A equipe deverá:

- Implementar uma partida completa sem depender de conexão com a internet.
- Definir como os jogadores realizarão suas ações.
- Garantir que as cartas privadas de cada jogador não sejam exibidas indevidamente.
- Implementar mensagens de feedback.
- Permitir o encerramento e reinício das partidas.
- Pesquisar mecanismos que possibilitem a execução offline do aplicativo.

**Entregável:** versão funcional do jogo no modo offline.

**Validação do professor:**

- Funcionamento sem conexão com a internet.
- Possibilidade de iniciar e finalizar uma partida.
- Aplicação adequada das regras.
- Controle das informações de cada jogador.
- Interatividade da interface.

### Entrega 6: Modo online

A equipe deverá:

- Pesquisar formas de comunicação entre dispositivos.
- Definir uma estratégia para conexão entre jogadores.
- Implementar um mecanismo simples de criação ou ingresso em partidas.
- Permitir a troca de informações relacionadas às jogadas.
- Sincronizar o estado da partida entre os dispositivos.
- Pesquisar formas de identificar e tratar problemas de conexão.

A tecnologia utilizada poderá ser definida pela equipe em conjunto com o professor, priorizando alternativas que reduzam a complexidade de implementação.

**Entregável:** versão do jogo que permita a participação de jogadores utilizando dispositivos diferentes.

**Validação do professor:**

- Conexão entre os dispositivos.
- Sincronização das jogadas.
- Consistência das informações da partida.
- Controle dos turnos.
- Privacidade das cartas dos jogadores.
- Compreensão da estratégia de comunicação utilizada.

### Entrega 7: Testes de usabilidade e acessibilidade

A equipe deverá:

- Testar o aplicativo em diferentes tamanhos de tela.
- Utilizar dispositivos físicos ou ambientes de emulação.
- Verificar a interação por toque.
- Avaliar contraste, legibilidade e posicionamento dos elementos.
- Verificar o funcionamento das regras.
- Testar os modos online e offline.
- Solicitar que integrantes de outras equipes utilizem o aplicativo.
- Registrar problemas identificados.
- Implementar melhorias e correções.

**Entregável:** relatório simplificado dos testes realizados e versão corrigida do aplicativo.

**Validação do professor:**

- Evidências dos testes realizados.
- Identificação de problemas de usabilidade.
- Aplicação de princípios de acessibilidade.
- Correção dos problemas encontrados.
- Funcionamento em dispositivos móveis.

### Entrega 8: Apresentação final

Cada equipe deverá apresentar:

- O jogo escolhido.
- As regras implementadas.
- As pesquisas realizadas.
- As tecnologias utilizadas.
- A organização do código-fonte.
- Uma demonstração do modo offline.
- Uma demonstração do modo online.
- As dificuldades encontradas durante o desenvolvimento.
- As soluções adotadas.
- Os resultados dos testes.
- Possíveis melhorias futuras.

Todos os integrantes deverão participar da apresentação e demonstrar conhecimento sobre o projeto desenvolvido.

**Entregável:** aplicativo funcional, código-fonte completo e documentação das etapas de desenvolvimento.

## 5. Orientações gerais

O desenvolvimento deverá ocorrer de forma colaborativa, garantindo que todos os integrantes participem das atividades de pesquisa, planejamento, programação e testes.

As equipes deverão manter um registro das atividades realizadas, das dificuldades encontradas, das pesquisas efetuadas e das orientações recebidas pelos professores.

A utilização de materiais disponíveis na internet, bibliotecas, ferramentas de inteligência artificial e outros recursos de apoio será permitida, desde que os alunos compreendam as soluções utilizadas, consigam explicar seu funcionamento e respeitem os direitos de propriedade intelectual.

Não será avaliada somente a qualidade do produto final, mas também a evolução da equipe, a capacidade de pesquisar, a resolução de problemas, a autonomia e a participação individual ao longo do desenvolvimento.

## 6. Critérios de avaliação

- Interpretação dos requisitos do projeto.
- Estruturação do leiaute para dispositivos móveis.
- Organização dos elementos gráficos e textuais.
- Implementação da interface gráfica.
- Implementação da lógica e interatividade do jogo.
- Organização e compreensão do código-fonte.
- Funcionamento dos modos online e offline.
- Aplicação de princípios de usabilidade e acessibilidade.
- Realização e documentação dos testes.
- Cumprimento das entregas intermediárias.
- Iniciativa, proatividade e autonomia.
- Colaboração no desenvolvimento do trabalho em equipe.
- Respeito aos direitos de propriedade intelectual e ao tratamento de dados e informações.
