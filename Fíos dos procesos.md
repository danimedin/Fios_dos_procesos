# Fíos dos procesos

- Un fío é unha unidade de execución dentro dun proceso.

- É unha subtarefa dentro dun proceso, que pode executarse de xeito **concurrente** con outros procesos.

- Todos os procesos comparten a mesma memoria e recursos (arquivos abertos, variables...) pero teñen un comportamento diferente.

  

## Comandos: Exemplo co firefox

- Obter o pid do firefox e ver os seus threads 



```bash
dani@teis-laptop02:~$ pidof firefox
32727 32525
dani@teis-laptop02:~$ cat /proc/32525/status| grep Threads
Threads:	125

```

- Ver con ps os fíos dun proceso (32525)

![Fios dos procesos - Comando ps](https://github.com/danimedin/Fios_dos_procesos/blob/main/Fios%20dos%20procesos%20-%20Comando%20ps.png?raw=true)

- Monitorizar os fíos dun proceso: top -p 32525 -H

  ![Fios dos procesos - Comando top](https://github.com/danimedin/Fios_dos_procesos/blob/main/Fios%20dos%20procesos%20-%20Comando%20top.png?raw=true)

- Abrín varias penstañas de Firefox con Youtube, Marca, Faro de Vigo...

![Fios dos procesos - Comando top con Carga](![Fios dos procesos - Comando top con Carga.png](https://github.com/danimedin/Fios_dos_procesos/blob/main/Fios%20dos%20procesos%20-%20Comando%20top%20con%20Carga.png?raw=true))

## A analoxía do restaurante

### O restaturante como proceso

Imaxina que un proceso é como un restaurante:

-  Ten a súa cociña (memoria)
- Ten os seus utensilios e alimentos (recursos do sistema)
- Ten os seus empregados (executores de tarefas)

### Os empregados como fíos

Os empregados traballan ao mesmo tempo 

- Un cociña.
- Outro atende as mesas.
- Outro pon as bebidas e cafés.

Cada empregado fai a sua tarefa de xeito independente (como un fío), pero todos comparten o mesmo no mesmo restaurante e comparten a cociña e os recursos.

## Exercicio

- [ ] Investiga que é apache2.
- [ ] Instala apache2 no teu anfitrión.
- [ ] Comproba co navegador que chegas o teu servidor web http://localhost. 
- [ ] Consulta os pids do apache2 con pidof.
- [ ] Monitoriza os fíos de apache2 en tempo real. Deberías ver algo similar a:



![Fios dos procesos - Top apache2](https://github.com/danimedin/Fios_dos_procesos/blob/main/Fios%20dos%20procesos%20-%20Top%20apache2.png?raw=true)



- [ ] Lanza dende outra terminal un con programa **ab**(Apache Bechmark) un bechmark. Observa como sube a carga dos fíos. Deberías ver algo similar a:

  

   ![Fios dos procesos - Comando ab](https://github.com/danimedin/Fios_dos_procesos/blob/main/Fios%20dos%20procesos%20-%20Comando%20ab.png?raw=true)

![Fios dos procesos - Top apache2 - Con carga](https://github.com/danimedin/Fios_dos_procesos/blob/main/Fios%20dos%20procesos%20-%20Top%20apache2%20-%20Con%20carga.png?raw=true)

- [ ] Busca como baixar o número de fíos na configuración do apache2. Cambia os valores de **ThreadsPerChild** e **MaxRequestWorkers** a 5.
- [ ] Reinicia o servizo apache2.
- [ ] Repite as probas de monitorización e de carda do servidor.



## Autor

Daniel Medina Méndez

## Licenza do documento

[![Creative Commons License](https://i.creativecommons.org/l/by-sa/4.0/88x31.png)](http://creativecommons.org/licenses/by-sa/4.0/)

This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)