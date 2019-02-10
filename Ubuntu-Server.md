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
