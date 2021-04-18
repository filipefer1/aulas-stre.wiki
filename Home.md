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

### Execute os algoritmos

Dentro do diretório, abra o terminal e execute o seguinte comando: <br />
```node nome_do_arquivo.js``` <br />
Exemplo: <br />
```node rr.js```

# Algoritmos
## SJF (Shortest Job First)
O SJF é um algoritmo de escalonamento onde o processo com o menor tempo de execução é escolhido para a próxima execução. <br />
As principais características desse algoritmo são: <br />
* Cada agendamento do algoritmo está associado à  um processo como uma unidade de tempo para ser concluído.
* Esse tipo de algoritmo é recomendado para sistemas onde o tempo de espera não é critica.
* É frequentemente utilizado para "long term scheduling".
* Pode causar um alto turnaround time ou starvation.

![Shortest Job First](https://prepinsta.com/wp-content/uploads/2019/01/Shortest-Job-First-SJF-Preemptive-in-Operating-System.png) <br />
[image](https://prepinsta.com/wp-content/uploads/2019/01/Shortest-Job-First-SJF-Preemptive-in-Operating-System.png)

[Mais informações sobre esse algoritmo](https://www.guru99.com/shortest-job-first-sjf-scheduling.html) <br />

## EDF (Earliest Deadline First)
O Edf é um algoritmo de escalonamento dinâmico utilizado em sistema de tempo real. Ele atribui a prioridade do processo baseado em seu "deadline" e então executa os processos nessa ordem, porém essa atribuição ocorre de forma dinâmica durante a execução dos processos, fazendo com que a utilização da cpu fique em 100% até a finalização dos processos. Os principais problemas que esse algoritmo enfrenta são: problema de sobrecarga transitória, compartilhamento de recursos e implementação eficiente. 

![Earliest Deadline First](https://media.geeksforgeeks.org/wp-content/uploads/20191227020034/gfg_earliest_deadline_first.png) <br />
[image](image)

[Mais informações sobre esse algoritmo](https://www.geeksforgeeks.org/earliest-deadline-first-edf-cpu-scheduling-algorithm/) <br />

## FCFS (First Come First Serve)
O FCFS é um algoritmo de escalonamento em que a execução dos processos se baseará no tempo de chegada dos processos. É a forma mais simples de escalonar um processo, porém a performance cai bastante comparada com outros algoritmos, além de ter um tempo de espera muito alto, já que um processo com tempo de chegada baixo, mas tempo de processamento alto vai ocupar a cpu durante todo o tempo de processamento e somente quando finalizar um outro processo poderá ser executado.
![First Come First Serve](https://www.tutorialspoint.com/operating_system/images/fcfs.jpg) <br />
[image](https://www.tutorialspoint.com/operating_system/images/fcfs.jpg)

[Mais informações sobre esse algoritmo](https://www.guru99.com/fcfs-scheduling.html) <br />

## RR (Round-Robin)
O RR é um algoritmo de escalonamento utilizado principalmente em sistemas operacionais multitarefas. Ele segue a ideia de que cada processo utilize a cpu de forma igualitária. Nesse algoritmo nenhum processo possui prioridade, o que vai definir a execução é a ordem em que os processos chegam na cpu e o quantum (fatia de tempo em que cada processo pode utilizar o processamento da máquina). Por esse motivo, o rr impede a formação de starvation, porém, gasta bastante tempo nas trocas de processos, por isso, a definição do quantum é bastante importante para a melhora na performance desse algoritmo.
![Round-Robin](https://prepinsta.com/wp-content/uploads/2019/01/Round-Robin-Algorithm-Operating-System.png) <br />
[image](https://prepinsta.com/wp-content/uploads/2019/01/Round-Robin-Algorithm-Operating-System.png) <br />

[Mais informações sobre esse algoritmo](https://www.guru99.com/round-robin-scheduling-example.html) <br />