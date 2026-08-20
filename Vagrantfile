Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/trusty64"
  config.vm.box_version = "20191107.0.0"

  config.vm.provision "shell", inline: <<-SHELL
    echo "atualizando lista de pacotes"
    apt-get update -y

    echo "instalando OpenJDK e Git"
    apt-get install -y openjdk-7-jdk git

    echo "instalação concluída"

    SHELL
end