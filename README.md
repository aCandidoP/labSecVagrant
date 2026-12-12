# Laboratório de ataque e defesa com Vagrant

Duas VMs para estudar em rede local. O Kali é a estação de testes e o Metasploitable 3 Linux é o alvo de treinamento. Os exercícios ficam restritos às VMs do laboratório.

## Pré-requisitos

- Vagrant e VirtualBox instalados em um computador `x86_64`, com virtualização habilitada.
- Pelo menos 5 GiB de RAM disponíveis para as VMs, além da memória usada pelo sistema anfitrião.
- Internet na primeira execução para baixar as boxes. As versões são resolvidas pelo catálogo do Vagrant.

| VM | Box | IP interno | Usuário | Senha |
| --- | --- | --- | --- | --- |
| `kali` | `kalilinux/rolling` | `172.28.77.10` | `vagrant` | `vagrant` |
| `alvo` | `rapid7/metasploitable3-ub1404` | `172.28.77.20` | `vagrant` | `vagrant` |

As credenciais são as das imagens públicas. Consulte a documentação das boxes para alterações em versões futuras. [Kali Linux](https://www.kali.org/docs/introduction/default-credentials/) · [Rapid7](https://github.com/rapid7/metasploitable3#quick-start)

## Subir e acessar

Na pasta que contém o `Vagrantfile`:

```bash
vagrant up --provider=virtualbox
vagrant status
vagrant ssh kali
```

Dentro do Kali, `ping -c 2 172.28.77.20` verifica a comunicação com o alvo. Use `exit` para voltar ao host. Para administrar o alvo e ler seus logs, execute `vagrant ssh alvo` a partir do host.

## Rede e verificação

As VMs usam uma rede interna do VirtualBox, com IPs fixos. O SSH de administração é encaminhado apenas para `127.0.0.1` no host. O projeto desativa a pasta compartilhada do Vagrant e não encaminha portas das aplicações do alvo.

O alvo mantém uma interface NAT para o Vagrant. No primeiro provisionamento, um firewall dentro do alvo restringe novas conexões de saída ao Kali, com exceções para o funcionamento local, DHCP e respostas ao SSH de administração. O Kali mantém seu acesso NAT. O firewall do alvo depende do provisionamento e de suas regras permanecerem ativas. Ele não oferece isolamento contra alguém com acesso administrativo à própria VM.

Após o primeiro `vagrant up`, confira:

1. `vagrant port kali` e `vagrant port alvo` devem mostrar apenas um encaminhamento para o SSH. No VirtualBox, confirme que o IP anfitrião de cada regra é `127.0.0.1`.
2. `vagrant ssh alvo -c 'ping -c 1 -W 2 1.1.1.1'` deve falhar. Em seguida, `vagrant ssh alvo -c 'sudo iptables -nvL VAGRANT_LAB_EGRESS'` deve mostrar tráfego na regra `REJECT`.
3. `vagrant reload alvo` deve preservar a comunicação com o Kali, o SSH de administração e o bloqueio de saída. Repita as verificações depois da reinicialização.

Não use rede em modo bridge para o alvo nem inicie o laboratório com `--no-provision` na primeira execução.

## Desligar e recriar

- `vagrant halt` desliga as VMs e preserva o estado.
- `vagrant destroy` apaga as VMs e os dados gravados nelas após pedir confirmação. Um novo `vagrant up --provider=virtualbox` recria o ambiente.
