# Explicação da lógica por trás do site

## Na versão mobile, o site possui um menu sanduíche para possibilitar a navegação na página, para faze-lo funcionar, usamos um pouco de Javascript
## Essa primeira parte eu uso document.querySelector e document.getElementById para selecionar alguns elemnetos presentes no meu site
<img width="406" height="116" alt="image" src="https://github.com/user-attachments/assets/5e19ced6-d31d-44ef-99a4-bd2dcef09065" />

## Após a seleção de alguns elementos, eu adiciono um evento quando alguem clicar no "menu" que vai fazer varias coisas, trocando a classe de alguns objetos no CSS fazendo o menu aparecer, tambem troco o icone de abrir o menu para o de fechar menu e escureço a tela pra focar o usuário na navegação
<img width="450" height="157" alt="image" src="https://github.com/user-attachments/assets/2b8e8c26-393a-42bf-8eb7-812aaac7aebb" />

## Depois disso, pra arrumar um problema devido a navbar ter a posição fixada na tela crio uma função que aplica uma margem garantindo que o topo da seção não fique escondido atrás da navbar
<img width="545" height="230" alt="image" src="https://github.com/user-attachments/assets/b185d3b3-a17d-48cc-a27c-d8566df7efc4" />

## E por último, outro evento de clique, que quando alguem escolher alguma seção no menu pra navegar até ela, o menu se fecha
<img width="443" height="168" alt="image" src="https://github.com/user-attachments/assets/c7e38ee0-3c4d-42b5-b5d2-c5eb0214f59f" />
