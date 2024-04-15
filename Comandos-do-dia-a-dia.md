**Comandos do dia a dia**

[Doc Controlling NGINX Processes at Runtime](https://docs.nginx.com/nginx/admin-guide/basic-functionality/runtime-control/) <br>
[Guia do iniciante processos](https://nginx.org/en/docs/beginners_guide.html) - Stop e Start <br>

Validar se as configurações do Nginx estão OK <br>
_nginx -t_

_reload - recarregando o arquivo de configuração sem precisar restartar ou desligar_ <br>
_stop - desligamento rápido_ <br>
_quit - desligamento normal_ <br>
_reopen - reabrindo os arquivos de log_ <br>

Exemplo: nginx -s reload <br>

Exibir todos os processos nginx em execução: <br>

_ps -ax | grep nginx_ <br>