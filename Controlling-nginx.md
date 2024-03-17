**Controlling nginx**

[Doc Controlling nginx](https://nginx.org/en/docs/control.html) <br>

**Comandos**

Exibir todos os processos/PID usados peplo Ngnx: <br>
_ps axw -o pid,ppid,user,%cpu,vsz,wchan,command | egrep '(nginx|PID)'_