🎮 Sistema de Missões Estratégicas — Jogo de Territórios (HTML + CSS + JS)

Este projeto é uma implementação em HTML + CSS + JavaScript dos requisitos de um sistema de missões estratégicas individuais para jogadores, inspirado no enunciado originalmente proposto em linguagem C.
O objetivo é simular um pequeno jogo de estratégia com territórios, batalhas e missões secretas, preservando os conceitos de ponteiros, modularização, alocação dinâmica e verificação de condições de vitória.

🚀 Funcionalidades Principais

✔️ Sorteio automático de missão para cada jogador no início do jogo
✔️ Missões secretas, exibidas apenas uma vez para cada jogador
✔️ Estrutura de territórios, incluindo nome, cor e quantidade de tropas
✔️ Simulação de batalhas com rolagem de dados (1–6), semelhante ao rand()
✔️ Troca de controle de territórios ao vencer batalhas
✔️ Verificação contínua e silenciosa de cumprimento da missão
✔️ Declaração automática do vencedor
✔️ Interface gráfica totalmente funcional, sem necessidade de back-end
✔️ Simulação de alocação dinâmica e ponteiros, adaptados para JS

📌 Objetivo do Trabalho

Reproduzir, no ambiente web, os principais conceitos exigidos no enunciado original da versão em C:

Vetor de missões predefinidas (strings)

Atribuição dinâmica de missões

Uso modular de funções

Sistema de ataque e defesa com rolagem aleatória

Gerenciamento de “memória”

Verificação da missão por referência (conceito adaptado)

Atualização de estado do jogo por turnos

🛠 Tecnologias Utilizadas

HTML5 — Estrutura da interface

CSS3 — Estilização inspirada em temas escuros modernos

JavaScript — Lógica completa do jogo e simulação das funções do enunciado em C

Não utiliza bibliotecas externas, garantindo compatibilidade com qualquer navegador moderno.

🧩 Arquitetura do Código

O código está dividido em funções equivalentes às pedidas no enunciado:

🔹 atribuirMissao(jogador, missoes, totalMissoes)

Sorteia e atribui uma missão ao jogador (simula strcpy).

🔹 exibirMissao(jogadorIndex)

Mostra a missão uma única vez, simulando exibição controlada.

🔹 verificarMissao(missao, mapa, corJogador)

Verifica se o jogador já cumpriu os objetivos.

🔹 atacar(atacante, defensor)

Função de ataque com rolagem de dados (1–6), alterando tropas e cores.

🔹 criarMapa() / criarJogadores()

Inicializam estruturas equivalentes a malloc/calloc.

🔹 liberarMemoria()

Remove referências (simulando free()).

🗺 Estrutura dos Territórios

Cada território possui:

{
  nome: "Território Norte",
  cor: "Azul",
  tropas: 5
}


Assim como a struct Territorio do enunciado:

struct Territorio {
  char nome[30];
  char cor[10];
  int tropas;
};

🎲 Batalhas

O sistema usa Math.random() para gerar valores entre 1 e 6:

Se o atacante vence:

O território defensor muda de cor

Recebe metade das tropas do atacante

Se o defensor vence:

O atacante perde 1 tropa

🧠 Missões Disponíveis

O vetor de missões contém:

Conquistar 3 territórios

Controlar todo o mapa

Ter 15+ tropas totais

Reduzir um inimigo a 0 tropas

Dominar um território de cor inimiga

🔄 Turnos

O jogo alterna automaticamente entre jogador 1 e jogador 2:

Cada ataque ocorre no turno do jogador ativo

A verificação de missão ocorre silenciosamente

Ao final do turno, basta clicar em "Encerrar turno"

🏆 Condições de Vitória

A qualquer momento, após jogadas, o sistema verifica:

➡️ Se a missão secreta foi cumprida
➡️ O jogo é finalizado e o vencedor é anunciado

📂 Estrutura de Arquivos
/
├── index.html   # código completo HTML, CSS e JS em uma página única
├── README.md    # documentação do projeto

▶️ Como Executar

Basta abrir o arquivo index.html em qualquer navegador moderno.

Nenhuma instalação é necessária!

📸 Screenshots (opcional)

Você pode incluir depois capturas do jogo para deixar o README mais visual.

📜 Licença

Este projeto pode ser utilizado livremente para fins educacionais.

💬 Observações finais

Este projeto foi desenvolvido com o propósito de transpor os conceitos de programação em C para o ambiente web, mantendo a lógica de ponteiros, modularização, verificação e estrutura de dados, mas adaptando tudo para JavaScript.

Caso queira uma versão 100% fiel ao C, também posso gerá-la para você.
