# Laboratorio de Ansible con Docker

## Objetivo de la práctica

Configurar dos servidores Ubuntu 24.04 ejecutados como contenedores Docker y administrarlos desde Ansible. El playbook muestra información de cada host, crea archivos y directorios, utiliza un loop y ejecuta una tarea condicional para Ubuntu.

## Requisitos

- Docker Desktop con Docker Compose.
- Ansible con la coleccion `community.docker`.
- En Windows, una distribucion de WSL con Ansible y acceso al motor de Docker Desktop.

## Iniciar los contenedores

Desde la carpeta `ansible-lab`, ejecutar:

```bash
docker compose up -d
docker ps
```

Instalar Python 3 en ambos contenedores:

```bash
docker exec server1 bash -c "apt update && apt install -y python3"
docker exec server2 bash -c "apt update && apt install -y python3"
```

## Comprobar la conexión

```bash
ansible docker -i inventory.ini -m ping
```

## Ejecutar el playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

## Ejecución exitosa

La captura debe mostrar el resumen `PLAY RECAP` con `failed=0` para ambos servidores.

![Ejecucion exitosa del playbook](images/playbook-exitoso.png)

## Detener el laboratorio

```bash
docker compose down
```
