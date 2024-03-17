**Comandos do dia a dia**

[Doc Controlling NGINX Processes at Runtime](https://docs.nginx.com/nginx/admin-guide/basic-functionality/runtime-control/) <br>
[Guia do iniciante processos](https://nginx.org/en/docs/beginners_guide.html) - Stop e Start <br>

Validar se as configurações do Nginx estão OK <br>
_nginx -t_

Aplicar configurações sem precisar reiniciar os serviços: <br>

_/etc/init.d/nginx reload_ <br>
_nginx -s reload_ <br>
_nginx -reload_

Exibir todos os processos nginx em execução: <br>

_ps -ax | grep nginx_ <br>