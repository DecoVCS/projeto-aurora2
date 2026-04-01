# projeto-aurora2
Vou explicar passo a passo como eu pensei na lógica desse script em Python para garantir a segurança da nossa missão. Para não me perder, eu dividi o problema do foguete em 4 partes principais:
1. Lendo os sensores (A Telemetria) Para começar, eu precisava "ensinar" ao computador como ler os sensores do foguete
. Para isso, criei um dicionário no Python chamado telemetria
. Pense nele como a tela do painel da nave, guardando os valores exatos de temperatura, porcentagem da bateria, pressão dos tanques e a integridade estrutural
.
2. Fazendo as contas (Análise Energética) No espaço, não dá para ficar sem bateria. Então, fiz o código calcular automaticamente quanta energia a nave teria depois de decolar
. O Python pega a capacidade total (5000 kWh), calcula a porcentagem atual da bateria (85%) e subtrai tudo o que o foguete vai gastar para vencer a gravidade (450 de consumo e 50 de perdas)
.
3. A trava de segurança (Lógica Booleana) Aqui é onde a automação acontece. Eu criei uma variável chamada decolagem_autorizada e usei o operador lógico and para checar todos os sensores de uma vez só
. A regra que eu defini é bem rígida: a nave SÓ recebe a permissão para voar se todas as condições forem atendidas ao mesmo tempo
 (como a temperatura estar entre 15°C e 35°C e a energia acima de 80%)
. Se um único sensor acusar anomalia, a missão toda se torna Falsa (False).
4. A decisão autônoma (If e Else) Por fim, usei uma estrutura de decisão if/else para o código dar o veredito final
. Se a variável de autorização que criei ali em cima for verdadeira, o código dá um print autorizando o lançamento ("PRONTO PARA DECOLAR")
. Se algo der errado, ele cai no else e aborta a missão na mesma hora ("DECOLAGEM ABORTADA"), salvando o foguete e a tripulação
<img width="1333" height="682" alt="image" src="https://github.com/user-attachments/assets/a7b93413-8664-4ab9-a091-bf240e59c571" />
<img width="1329" height="679" alt="image" src="https://github.com/user-attachments/assets/e7b9492d-5403-46a5-a497-6c9421ce4c8d" />

