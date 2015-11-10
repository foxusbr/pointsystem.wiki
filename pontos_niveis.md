# Pontos e Níveis
O usuário ganha ou perde pontos de acordo com suas ações no Foxus, o que determinará seu nível.  
Não haverá mais o conceito de nível no mês, o progresso (ou regresso) será contínuo.
Para facilitar o engajamento inicial, a troca de níveis será facilitada nos primeiros dias.  
No primeiro dia o usuário já troca de nível sem grande esforço.  
Os pontos para cada nível, ganhados ou perdidos ainda estão sendo validados em um modelo matemático e feedbacks. Eles deverão sofrer alterações.

### Níveis
Os pontos necessários para cada nível estão listados a seguir:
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

Toda vez que usuário vencer a barreira de pontos do nível, ele será apresentado com uma mensagem informando que mudou de nível (para cima ou para baixo) e será apresentado à nova barra de pontos, para saber quantos precisa para subir para o próximo nível ou voltar para o nível que estava se perder pontos. 

## Pontos
###Barra de pontos
- Nível (Principal)  
O usuário será apresentado com a quantidade de pontos que ele precisa para o próximo nível, através de uma barra que começa na quantidade de pontos do nível anterior (zero para o nível 1) e termina na quantidade de pontos necessários para o nível seguinte.  
- Dia  
Mostra o número de pontos que usuário está fazendo / perdendo no dia (pode ficar positiva - verde, ou negativa - vermelha).  
- Barra unificada  
Estamos estudando uma maneira de unir as duas barras sem sobrecarregar o usuário com muitas informações. Provavelmente será somente uma barra contendo as 2 informações, com maiores detalhes numa tela adicional.

###Acumulo de pontos   
O acúmulo de pontos será feito no momento que o usuário executar uma tarefa que dá pontos, entretanto alguns tipos de pontos serão dados somente na virada do dia (pontos dependentes de datas). 
Cada ponto ganho deverá ser informado via Toast Message e atualizará a barra de níveis do usuário.
As maneiras de ganhar pontos serão: 
- Utilização do sistema
  - (1) ponto por utilização diária (se for na sequência, ganha pontos nos desafios)
  - Caso o usuário interaja com o sistema (faça um comentário, crie um job ou salve qualquer alteração em um job) ele ganhará um ponto por dia utilizado
- Pontos por job concluído
  - (1) ponto para cada job concluído
- Pontos por completar meta de jobs por dia
  - (2) pontos se completar 5 jobs ou mais por dia
- Pontos por planejamento diário
  - (1) pontos ao planejar 5 jobs
- Pontos por Up Week
  - (20) pontos se o usuário participar de uma programação do Up Week e este for cumprido 100% até o Domingo
  - (5) pontos se o usuário participar de uma programação do Up Week e este for cumprido 90% até o Domingo

###Perda de pontos
Caso o usuário perca pontos, ele só volta de nível de se estiver no nível 6 em diante. Se ele estiver nos níveis mais baixos, a perda de pontos não é aplicada. 

- Dias sem usar o Foxus  
  - (1) ponto por dia útil de não utilização a partir de 2 dias úteis seguidos (continua indefinidamente)
  - (5) pontos para não utilização aos 5 dias úteis seguidos sem usar (não soma com o diário)
  - (20) pontos para não utilização em 1 mês corrido (não soma com o diário)
- Atividades atrasadas
  - (1) ponto por dia para cada atividade atrasada
    - Um job se torna atrasado se não for reprogramado até o dia seguinte da sua data prevista de conclusão
    - Se o job for reprogramado, ele ficará no estado reprogramado e terá um símbolo ao lado da data, não perdendo pontos até que atrase de novo (entretanto será visível o número de reprogramações e a data inicial estará no histórico)
- Não responder uma delegação em 5 dias
  - (5) pontos por não responder a uma delegação
  - Além de perder 5 pontos, o job será recusado automaticamente e quem o delegou receberá uma notificação
- Perde 1 nível a cada mês (fora os pontos perdidos por dia) depois de ficar sem usar por mais de 3 meses corridos (até voltar para o nível 5)