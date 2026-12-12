# frozen_string_literal: true

lab_network = "vagrant-attack-defense"
kali_ip = "172.28.77.10"
target_ip = "172.28.77.20"

Vagrant.configure("2") do |config|
  config.vm.synced_folder ".", "/vagrant", disabled: true
  config.vm.network "forwarded_port", id: "ssh", guest: 22, host: 2222,
                    host_ip: "127.0.0.1", auto_correct: true

  config.vm.define "kali" do |kali|
    kali.vm.box = "kalilinux/rolling"
    kali.vm.network "private_network", ip: kali_ip, virtualbox__intnet: lab_network

    kali.vm.provider "virtualbox" do |virtualbox|
      virtualbox.memory = 3072
      virtualbox.cpus = 2
    end
  end

  config.vm.define "alvo" do |target|
    target.vm.box = "rapid7/metasploitable3-ub1404"
    target.ssh.username = "vagrant"
    target.ssh.password = "vagrant"
    target.vm.network "private_network", ip: target_ip, virtualbox__intnet: lab_network

    target.vm.provider "virtualbox" do |virtualbox|
      virtualbox.memory = 2048
      virtualbox.cpus = 1
    end

    # O NAT continua disponível para o SSH local usado pelo Vagrant.
    # O firewall permite tráfego iniciado pelo alvo apenas dentro do laboratório.
    target.vm.provision "shell", inline: <<~SHELL
      set -eu

      install -m 0755 /dev/stdin /etc/network/if-pre-up.d/vagrant-lab-egress <<'FIREWALL'
      #!/bin/sh
      set -eu

      chain=VAGRANT_LAB_EGRESS

      if ! iptables -C OUTPUT -j "$chain" 2>/dev/null; then
          iptables-restore --noflush <<'IPV4'
      *filter
      :VAGRANT_LAB_EGRESS - [0:0]
      -A VAGRANT_LAB_EGRESS -o lo -j ACCEPT
      -A VAGRANT_LAB_EGRESS -s #{target_ip} -d #{kali_ip} -j ACCEPT
      -A VAGRANT_LAB_EGRESS -p tcp --sport 22 -m conntrack --ctstate ESTABLISHED -j ACCEPT
      -A VAGRANT_LAB_EGRESS -p udp --sport 68 --dport 67 -d 255.255.255.255 -j ACCEPT
      -A VAGRANT_LAB_EGRESS -p udp --sport 68 --dport 67 -d 10.0.2.2 -j ACCEPT
      -A VAGRANT_LAB_EGRESS -j REJECT
      -I OUTPUT 1 -j VAGRANT_LAB_EGRESS
      COMMIT
      IPV4
      fi

      if ! ip6tables -C OUTPUT -j "$chain" 2>/dev/null; then
          ip6tables-restore --noflush <<'IPV6'
      *filter
      :VAGRANT_LAB_EGRESS - [0:0]
      -A VAGRANT_LAB_EGRESS -o lo -j ACCEPT
      -A VAGRANT_LAB_EGRESS -j REJECT
      -I OUTPUT 1 -j VAGRANT_LAB_EGRESS
      COMMIT
      IPV6
      fi
      FIREWALL

      /etc/network/if-pre-up.d/vagrant-lab-egress
    SHELL
  end
end
