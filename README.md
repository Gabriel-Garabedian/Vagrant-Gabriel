# Vagrant + Apache2

Provisionamento automatizado de uma VM Ubuntu com Apache2, usando Vagrant.

## Configurações do Vagrantfile

- **Máquina**: `ubuntu/jammy64` (Ubuntu 22.04), hostname `apache-vm`
- **Recursos (opcional)**: 1024 MB de RAM e 2 núcleos de CPU (provider VirtualBox)
- **Porta**: forward da porta 80 (guest) para a porta 8080 (host)
- **Provisionamento**: instala e inicia o Apache2 via shell provisioner, com uma página HTML de teste

## Pré-requisitos

- [VirtualBox](https://www.virtualbox.org/) instalado
- [Vagrant](https://www.vagrantup.com/) instalado

## Como usar

```bash
# Clonar o repositório
git clone https://github.com/Gabriel-Garabedian/Vagrant-Gabriel.git
cd Vagrant-Gabriel

# Subir a VM (baixa a box, cria a VM e roda o provisionamento)
vagrant up

# Acessar a VM via SSH (opcional)
vagrant ssh
```

## Teste

Com a VM em execução, abra no navegador:

```
http://localhost:8080
```

Deve aparecer a página "Apache2 rodando na VM via Vagrant", confirmando que o serviço foi instalado e iniciado corretamente.

## Encerrar / destruir a VM

```bash
vagrant halt      # desliga a VM
vagrant destroy   # remove a VM
```
