**Potato: 1** é uma maquina Boot2Root disponível no Vulnhub. Esta maquina é classificada Fácil e boa para que esta começando a praticar!

Para descobrir o IP da maquina eu utilizei o comando: **netdiscover**

![image](https://github.com/Dogx0xx/Hacking-Studies/assets/142457462/9fdbe110-56d1-4c95-a3f7-39a53b0a7f8b)

**## Enumeração inicial:**

comecei a enumerar executando uma verificação completa nas portas tcp utilizando a ferramenta NMAP para procurar pelas portas abertas e serviços rodando na maquina alvo:

Comando: nmap -sV -sC -p- -Pn --open 192.168.1.8 -oA potato
explicação do comando:
-sVC -> traz as versões dos serviços rodando nas portas alarmadas
- -p- -> faz o scan em TODAS as portas do alvo
- -Pn -> informa ao nmap para não usar o protocolo icmp
- --open -> traz somente as portas abertas no alvo
- -oA coloca a saída em arquivos para que depois seja mais fácil construir um relatório

![image](https://github.com/Dogx0xx/Hacking-Studies/assets/142457462/421e93a5-0969-4d0f-96f4-76101ac528c0)

Podemos ver na imagem acima um servidor web Apache rodando na porta 80 e um serviço ProFTPD rodando na porta 2112. ao tentar enumerar o FTP descobri que o login anonymous é permitido.

![image](https://github.com/Dogx0xx/Hacking-Studies/assets/142457462/a54d5891-a267-4eaf-a57b-786448ed842c)

ao acessar o FTP encontramos dois arquivos:

![image](https://github.com/Dogx0xx/Hacking-Studies/assets/142457462/2cfe6f3b-9868-4591-aa41-6baaf8135189)

resolvi baixar os arquivos para ver qual era o conteúdo deles.

![image](https://github.com/Dogx0xx/Hacking-Studies/assets/142457462/bfe58c79-0a07-443b-8e65-1db3f2505c32)

seguindo a vertente do NMAP resolvi enumerar o servidor web do alvo utilizando a ferramenta gobuster:

![image](https://github.com/Dogx0xx/Hacking-Studies/assets/142457462/40b60016-8d93-469f-90cc-4ed3dee9c5c9)

Encontrei uma url de login no endereço potato.local/admin

![image](https://github.com/Dogx0xx/Hacking-Studies/assets/142457462/4bb30416-ad81-449d-a79e-b2a75a1326d0)




