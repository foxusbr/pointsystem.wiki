# Pontos e Níveis
O usuário ganha ou perde pontos de acordo com suas ações no Foxus, o que determinará seu nível.
Não haverá mais o conceito de nível no mês, o progresso (ou regresso) será contínuo.
Para facilitar o engajamento inicial, a troca de níveis será facilitada nos primeiros dias.  
No primeiro dia o usuário já troca de nível sem grande esforço.

### Níveis
Os pontos necessários para cada nível estão listados a seguir (os pontos para cada nível ainda estão sendo validados em um modelo matemático e deverão sofrer alterações):
- Nível 01 - 3 pontos
- Nível 02 - 10 pontos
- Nível 03 - 15 pontos
- Nível 04 - 30 pontos
- Nível 05 - 50 pontos
- Nível 06 - 75 pontos
- Nível 07 - 100 pontos
- Nível 08 - 150 pontos
- Nível 09 - 300 pontos
- Nível 10 - 500 pontos
- Nível 11 - 1.000 pontos   
- Nível 12 - 5.000 pontos  
- Nível 13 - 10.000 pontos
- Nível 14 - 20.000 pontos
- Nivel 15 - 30.000 pontos
- Nível 16 - 40.000 pontos
- Nível 17 - 50.000 pontos
- Nível 18 - 100.000 pontos

Toda vez que usuário vencer a barreira de pontos do nível, ele será apresentado com uma mensagem informando que mudou de nível (para cima ou para baixo) e será apresentado à nova barra de pontos, para saber quantos precisa para subir para o próximo nível ou voltar para o nível que estava se voltar um nível.  

## Pontos
###Barra de pontos
- Nível (Principal)  
O usuário será apresentado com a quantidade de pontos que ele precisa para o próximo nível, através de uma barra que começa na quantidade de pontos do nível anterior (zero para o nível 1) e termina na quantidade de pontos necessários para o nível seguinte.  
- Dia  
Mostra o número de pontos que usuário está fazendo / perdendo no dia (pode ficar positiva - verde, ou negativa - vermelha).
Ela mostra o total (pontos ganhos - pontos perdidos), e ao clicar na barra mostra o detalhamento numa outra tela:
  - Perda de pontos
    - Se o usuário for perder algum ponto no dia, o total negativo é apresentado desdobrado pelos tipos
  - Acumulo de pontos feitos
    - Desdobra como o usuário ganhou os pontos até agora
    - Desdobra como o usuário pode ganhar pontos no dia

###Acumulo de pontos   
O acúmulo de pontos será feito no momento que o usuário executar uma tarefa que dá pontos, entretanto alguns tipos de pontos serão dados somente na virada do dia (pontos dependentes de datas). 
Cada ponto ganho deverá ser informado via Toast Message e atualizará a barra de níveis do usuário.
As maneiras de ganhar pontos serão: 
- Utilização do sistema
  - (1) ponto por utilização diária (se for na sequência, ganha pontos nos desafios) - Talvez retirar essa, porque já perde pontos se não usar
  - Caso o usuário interaja com o sistema (faça um comentário, crie um job ou salve qualquer alteração em um job) ele ganhará um ponto por dia utilizado
- Pontos por job concluído
  - (1) ponto para cada job concluído
- Pontos por completar meta de jobs por dia
  - (2) pontos se completar 5 jobs ou mais por dia
- Pontos por planejamento diário
  - (1) pontos ao planejar 5 jobs (mesma forma de hoje ou não conta se não tiver no up next?)
- Pontos por Up Week
  - (20) pontos se o usuário participar de uma programação do Up Week e este for cumprido 100% até o Domingo
  - (5) pontos se o usuário participar de uma programação do Up Week e este for cumprido 90% até o Domingo

###Acumulo de pontos (futuro)
- Pontos por desafios
  - (x) pontos de acordo com desafios cumpridos (ver "Desafios")
- Pontos por jobs planejados
  - Data de previsão definida com 12h de antecedência e no prazo.
- Pontos por planejamento diário
  - (1) pontos para planejamento de 5 jobs
  - Se o usuário planejar 5 ou mais jobs até o meio-dia, ele ganhará 1 ponto neste dia (ou seja, se eu planejar 5 jobs para o dia seguinte, eu só ganharei este ponto no dia seguinte)
- Mais pontos por jobs de peso mais alto (?)
- Mais pontos por jobs de prioridade maior (?)
- Colaborar com jobs de outros (subjobs de outros)
  - Se alguém tem jobs ociosos, mandar msg para todos da lista ajudarem. Quem ajudar ganha pontos
- Feedback para jobs concluídos
- Conclusão de jobs com x likes

###Perda de pontos
Caso o usuário perca pontos, ele só volta de nível de se estiver no nível 6 em diante. Se ele estiver nos níveis mais baixos, a perda de pontos não é aplicada. Desta forma, o usuário não saberá que perde pontos até chegar no nível 6, e caso ele chegue no 6 e volte para o nível 5, a perda de pontos é cessada.

- Dias sem usar o Foxus  
  - (1) ponto por dia útil de não utilização a partir de 2 dias úteis seguidos (continua indefinidamente)
  - (5) pontos para não utilização aos 5 dias úteis seguidos sem usar (não soma com o diário)
  - (20) pontos para não utilização em 1 mês corrido (não soma com o diário)
- Atividades atrasadas
  - (1) ponto por dia para cada atividade atrasada
    - Um job se torna atrasado se não for reprogramado até o dia seguinte da sua data prevista de conclusão
    - Se o job for reprogramado, ele ficará neste estado e terá um símbolo ao lado da data, não perdendo pontos até que atrase de novo
- Não responder uma delegação em 5 dias
  - (5) pontos por não responder a uma delegação
  - No 5o dia aparecerá uma notificação avisando o usuário que ele precisa responder ou perderá 5 pontos
  - Além de perder 5 pontos, o job será recusado automaticamente e quem o delegou receberá uma notificação

###Perda de pontos (futuro)
- Atividades ociosas sem data
- Job fica por mais de x dias no Up Next
- Perde 1 nível a cada mês (fora os pontos perdidos por dia) depois de ficar sem usar por mais de 3 meses corridos (até voltar para o nível 5)
- Atividades atrasadas e ociosas
  - (1) ponto por dia para cada atividade ociosa atrasada
    - Caso um job fique atrasado e sem comentários ou qualquer alteração, ela se torna ociosa.
    - Depois de 10 dias atrasado e ocioso, o job é arquivado e para de perder pontos. Todos os seguidores recebem notificações que isso aconteceu.
- Atividades atrasadas por mais de 15 dias corridos
  - (1) ponto por dia para cada atividade atrasada
    - Mesmo que a atividade não fique ociosa, ela passa a perder 1 ponto por dia a partir do 15o dia de atraso.
    - Este job não será arquivado por não estar ocioso, logo poderá penalizar em 1 ponto por dia indefinidamente.