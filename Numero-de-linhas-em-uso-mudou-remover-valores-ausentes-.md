Olá,

Fazendo a revisão de variaveis regressoras utilizando o comando "Step" do pacote "Stats" do Software R, deparei-me com o seguinte erro: echo "# Numero-de-linhas-em-uso-mudou-remover-valores-ausentes-"
Número de linhas em uso mudou: remover valores ausentes?

Não era problema no Script.
Meu banco de dados (Xlsx) apresentava linha em branco no final da planilha não distinguíveis para mim via o software que utilizei para editar.
só me foi perceptível quando salvei o arquivo em outro formato mais simples (CSV).

Retirando o excesso de linha, o algoritmo rodou perfeitamente.

Esse mesmo banco de dados não apresenta problema na função "lm" Linear Model do mesmo pacote, somente quanto solicitado o StepWise
