Trabalho da disciplina de Sistema Real e Embarcados.

Aluno: Filipe Fernandes Araujo <br />
RA: 21800169

# Como executar

Para executar os algoritmos do projeto é necessário ter o [node js ](https://nodejs.org/en/) instalado em sua máquina. <br />
Para verificar se você já possui o node js instalado, digite em um terminal: <br />
``` node --version``` <br />
Caso retorne algo como V14.15 ou semelhante, você já pode executar os algoritmos, caso contrário é necessário realizar a [instalação](https://nodejs.org/en/).

### Faça o clone
```git clone https://github.com/filipefer1/aulas-stre.git```

# Algoritmos
## SJF (Shortest Job First)
O SJF é um algoritmo de escalonamento onde o processo com o menor tempo de execução é escolhido para a próxima execução. <br />
As principais características desse algoritmo são: <br />
* Cada agendamento do algoritmo está associado à  um processo como uma unidade de tempo para ser concluído.
* Esse tipo de algoritmo é recomendado para sistemas onde o tempo de espera não é critica.
* É frequentemente utilizado para "long term scheduling".
* Pode causar um alto turnaround time ou starvation.

![Shortest Job First](https://prepinsta.com/wp-content/uploads/2019/01/Shortest-Job-First-SJF-Preemptive-in-Operating-System.png)
[image](https://prepinsta.com/wp-content/uploads/2019/01/Shortest-Job-First-SJF-Preemptive-in-Operating-System.png)

[Mais informações sobre esse algoritmo](https://www.guru99.com/shortest-job-first-sjf-scheduling.html)