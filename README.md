# Práctica de Ansible con Docker

## Objetivo

En esta práctica levanté dos contenedores con Ubuntu 24.04 y los administré usando Ansible. La idea era comprobar la conexión con los servidores y ejecutar varias tareas desde un playbook, como crear archivos y directorios y mostrar información de cada host.

## Cómo ejecutar la práctica

Primero hay que iniciar los dos contenedores:

```bash
docker compose up -d
docker ps
```

Después se instala Python 3 dentro de cada uno, ya que Ansible lo necesita para ejecutar sus módulos:

```bash
docker exec server1 bash -c "apt update && apt install -y python3"
docker exec server2 bash -c "apt update && apt install -y python3"
```

Para comprobar que Ansible puede conectarse a los contenedores se usa:

```bash
ansible docker -i inventory.ini -m ping
```

Si los dos servidores responden con `pong`, se puede ejecutar el playbook:

```bash
ansible-playbook -i inventory.ini playbook.yml
```

## Qué hace el playbook

El playbook se ejecuta en `server1` y `server2`. Muestra el nombre y el sistema operativo de cada servidor, crea la carpeta `/tmp/ansible-demo`, guarda los datos del host en `info.txt` y crea las carpetas `logs`, `backup` y `config` mediante un loop. También muestra un mensaje cuando detecta que el sistema operativo es Ubuntu.

## Resultado

Esta es la salida que obtuve al ejecutar el playbook. En el resumen final se puede ver que los dos servidores terminaron con `failed=0`.

![Ejecución exitosa del playbook](images/playbook-exitoso.png)

Para detener y eliminar los contenedores al terminar:

```bash
docker compose down
```
