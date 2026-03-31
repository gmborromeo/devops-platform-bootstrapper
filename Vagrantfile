# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|

    # Base box - Ubuntu 22.04
    config.vm.box = "ubuntu/jammy64"

    # Disable default shared folder
    config.vm.synced_folder ".", "/vagrant", disabled: true

    # -- APP SERVER ---------------------------
    config.vm.define "app-server" do |app|
        app.vm.hostname = "app-server"
        app.vm.network "private_network", ip: "192.168.56.10"
        app.vm.network "forwarded_port", guest: 22, host: 2222,
            host_ip: "0.0.0.0", id: "ssh", auto_correct: true

        app.vm.provider "virtualbox" do |vb|
            vb.name = "app-server"
            vb.memory = "1024"
            vb.cpus = 1
        end
    end

    # -- MONITORING SERVER --------------------
    config.vm.define "monitoring-server" do |mon|
        mon.vm.hostname = "monitoring-server"
        mon.vm.network "private_network", ip: "192.168.56.20"
        mon.vm.network "forwarded_port", guest: 22, host: 2200,
            host_ip: "0.0.0.0", id: "ssh", auto_correct: true

        mon.vm.provider "virtualbox" do |vb|
            vb.name = "monitoring-server"
            vb.memory = "1024"
            vb.cpus = 1
        end
    end

    # -- PROXY SERVER --------------------
    config.vm.define "proxy-server" do |proxy|
        proxy.vm.hostname = "proxy-server"
        proxy.vm.network "private_network", ip: "192.168.56.30"
        proxy.vm.network "forwarded_port", guest: 22, host: 2200,
            host_ip: "0.0.0.0", id: "ssh", auto_correct: true

        proxy.vm.provider "virtualbox" do |vb|
            vb.name = "proxy-server"
            vb.memory = "512"
            vb.cpus = 1
        end
    end

end