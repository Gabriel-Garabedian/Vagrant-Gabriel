Vagrant.configure("2") do |config|

  #Definição da máquina (box base)
  config.vm.box = "ubuntu/trusty64"
  config.vm.hostname  = "apache-vm"
  config.vm.box_version = "20191107.0.0"

  #Definição de memória e núcleos de CPU (opcional)
  config.vm.provider "virtualbox" do |vb|
    vb.name  = "vagrant-apache-vm"
    vb.memory = 1024
    vb.cpus  = 2
  end


  #Definição de porta (host -> guest)
  #Apache na porta 80 do guest, acessível em localhost:8080 no host
  config.vm.network "forwarded_port", guest: 80, host: 8080

  #Instalação e execução do Apache2 via provisionamento shell

  config.vm.provision "shell", inline <<-SHELL
    set -e
    apt-get update -y
    apt-get install -y apache2 


    #Página de teste simples para confirmar o funcionamento
    cat <<-HTML > /var/www/html/index.html
    <!DOCTYPE html>
    <html lang="pt-br">
    <head><title>Vagrant + Apache2</title></head>
    <body>
      <h1>Bem-vindo ao Vagrant + Apache2</h1>
      <p>Esta é uma página de teste para confirmar o funcionamento do Apache2.</p>
    </body>
    </html>
    HTML

    systemctl enable apache2
    systemctl restart apache2
   
  SHELL
  #Instalação do OpenJDK e Git via provisionamento shell
  config.vm.provision "shell", inline: <<-SHELL
    echo "atualizando lista de pacotes"
    apt-get update -y

    echo "instalando OpenJDK e Git"
    apt-get install -y openjdk-7-jdk git

    echo "instalação concluída"

    SHELL
end