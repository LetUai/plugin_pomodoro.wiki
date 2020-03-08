# CodeLab Pomodoro

> A ideia principal era criar um projeto que fosse de desenvolvimento rápido, e que pudesse acrescentar conhecimento no uso de plugins, html, css, e principalmente javascript. Partimos da ideia de um projeto que durasse no máximo de dois a três dias. 

As regras de negócio foram: 
* Criar um plugin de auxílio à organização temporal dos estudos 
* O temporizador teria três diferentes níveis:  flash, medium, e hard.
* O usuário poderia escolher quantas vezes gostaria de repetir o treino

## Considerações sobre a estrutura dos plugins para Google Chrome
> Existem basicamente tres escopos principais: 
![fluxo](https://trello-attachments.s3.amazonaws.com/5e62a2e0d40e8e754384a1c9/5e62a2e0d40e8e754384a1e6/51778c046748bb301d0c05a9b14cc9be/Codelab_Pomodoro.png)

O Content, roda dentro das páginas, ao passo que arquivos de popup funcionam apenas na página do plugin; o background por outro lado funciona no plano de fundo do navegador. 
Inicialmente escrevemos o projeto sem um content efetivo, o que mudou de figura quando começamos a perceber a necessidade de que o temporizador funcionasse ainda que a pagina de plugin fosse fechada. 
A primeira escolha foi passar informações do cron.js para o content, entretanto há de se considerar que uma melhor opção futura é rodar todo o temporizador no background. 

Optamos pela lib Sweetalert para estilizar os alerts do temporizador, e como estamos usando o Content, foi necessário o uso da lib Brownserify para que possamos inserir código node contendo o Sweetalert no Content. 

