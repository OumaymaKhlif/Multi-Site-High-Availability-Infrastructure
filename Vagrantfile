# Les 6 VMs : nom => IP, RAM (Mo), CPU, port SSH fixe sur le PC
MACHINES = {
  "haproxy1"   => { ip: "10.30.30.10", ram: 512,  cpu: 1, ssh: 2222 },  # HAProxy + Keepalived (MASTER)
  "haproxy2"   => { ip: "10.30.30.11", ram: 512,  cpu: 1, ssh: 2200 },  # HAProxy + Keepalived (BACKUP)
  "web"        => { ip: "10.30.30.7",  ram: 768,  cpu: 1, ssh: 2201 },  # Nginx + PHP
  "mysql"      => { ip: "10.30.30.8",  ram: 1024, cpu: 1, ssh: 2202 },  # Base de données
  "k3s-master" => { ip: "10.30.30.12", ram: 2048, cpu: 2, ssh: 2203 },  # k3s : control plane
  "k3s-worker" => { ip: "10.30.30.13", ram: 2048, cpu: 2, ssh: 2204 }   # k3s : worker
}

Vagrant.configure("2") do |config|                          # début de la configuration (version 2)
  config.vm.box = "debian/bookworm64"                       # image Debian 12 légère, sans interface graphique
  config.vm.box_check_update = false                        # ne cherche pas de mise à jour de l'image
  config.vm.boot_timeout = 600                              # attend jusqu'à 10 min le démarrage
  config.vm.synced_folder ".", "/vagrant", disabled: true   # désactive le dossier partagé (inutile, source d'erreurs sous WSL)

  MACHINES.each do |name, m|                                # boucle : crée une VM par entrée
    config.vm.define name do |node|                         # déclare la VM
      node.vm.hostname = name                               # nom d'hôte de la VM

      # Port SSH fixe : port 22 de la VM => port m[:ssh] du PC (id "ssh" remplace celui de Vagrant)
      node.vm.network "forwarded_port", guest: 22, host: m[:ssh], id: "ssh", auto_correct: false

      node.vm.provider "virtualbox" do |vb|                 # réglages propres à VirtualBox
        vb.name   = "siteC-#{name}"                         # nom affiché dans VirtualBox
        vb.memory = m[:ram]                                 # RAM allouée
        vb.cpus   = m[:cpu]                                 # nombre de CPU
        # Carte 2 = NAT Network siteC-lan (la carte 1 NAT est la carte provisoire de Vagrant)
        vb.customize ["modifyvm", :id, "--nic2", "natnetwork", "--nat-network2", "siteC-lan"]
      end

      node.vm.provision "shell", inline: <<-SHELL           # script exécuté dans la VM au 1er démarrage
        # IP statique sur eth1 (siteC-lan), sans DHCP
        printf 'auto eth1\niface eth1 inet static\n  address #{m[:ip]}\n  netmask 255.255.255.0\n' > /etc/network/interfaces.d/eth1
        # Active la carte 2 immédiatement
        ifup eth1
      SHELL
    end
  end
end