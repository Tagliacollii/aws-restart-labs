# Lab 01 - Introdução ao Amazon EC2

## O que eu fiz
Neste lab eu iniciei, monitorei, redimensionei e encerrei uma instância EC2 com um servidor web Apache.

## Arquitetura
EC2 (t3.micro -> t3.small) + Grupo de Segurança + Volume EBS (8 GiB -> 10 GiB) + Apache (httpd) na porta 80

## Tarefa 1 - Iniciar a instância EC2
- Nome: `Web Server`
- AMI: Amazon Linux 2023
- Tipo: `t3.micro` (2 vCPU, 1 GiB RAM)
- Par de chaves: Prosseguir sem um par de chaves
- VPC: Lab VPC
- Grupo de segurança: `Web Server security group`
- Descrição: `Security group for my web server`
- Removi a regra de SSH (porta 22)
- Armazenamento: 8 GiB (padrão)
- Proteção contra término: Ativada
- Dados do usuário (User Data):

```bash
#!/bin/bash
yum -y install httpd
systemctl enable httpd
systemctl start httpd
echo '<html><h1>Olá do seu servidor web!</h1></html>' > /var/www/html/index.html
...

## Prints
![Print 01](01.png)
![Print 02](02.png)
![Print 03](03.png)
![Print 04](04.png)
![Print 05](05.png)
![Print 06](06.png)
![Print 07](07.png)
![Print 08](08.png)
![Print 09](09.png)
