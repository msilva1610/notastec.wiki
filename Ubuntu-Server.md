# Principais comandos do Ubuntu Server

**Para desligar a máquina**

``` 
systemctl poweroff
```
### Instalação - Modo Especialista
O modo especialista  oferece mais opções
Para entrar no modo especialista, pressionar F6 na primeira tela.

Para saber o gerenciador do ubuntu. A partir da versão 16.04 é o systemd.
```
systemctl status
```
## Configuração do Servidor ssh
Por padrão o usuário root não tem permissão de autenticação.
Para habilitar a autenticação:
```
vim /etc/ssh/sshd_config
```
Na linha 28, PermitRootLogin, alterar para yes.
```
PermitRootLogin yes
```
Depois, reiniciar o serviço sshd
```
systemctl restart sshd
```
Por fim, para reiniciar o servidor.
```
systemctl poweroff
or
systemctl reboot
```
Após habilitar o serviço ssh que ficará ouvindo na porta 22, é necessário configurar o virtualbox.

Como a placa de rede está no modo NAT e não Bridge, teremos que fazer um redirecionamento de porta.

Em Network, Advanced, Port forwarding, configurar:
```
name: ssh
Protocol: tcp
Host ip: 127.0.0.1
Host port: 2222
Guest ip: <em branco>
Guest port: 22
```
Reiniciar o servidor.

Na linha de comando, digitar:
```
ssh root@127.0.0.1
```
### Configurando o time zone

Comandos para ver o formato de data do sistema

```
data
```

Resultado:
```
Dom Fev 10 11:11:36 -02 2019
```
Ver variável que controla o formato:
```
env | grep LANG
```
Resultado:
```
LANG=en_US.UTF-8
LANGUAGE=en_US:en
```

Usar o utilitário de configuração para definir o timezone do sistema.
```
dpkg-reconfigure tzdata
```
