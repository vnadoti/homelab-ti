- **Nível:** Suporte / Redes / Linux / Infraestrutura / Segurança
- **Data:** 12/2026
- **Tempo gasto:** 1 hora

## 🎯 Objetivo

Este laboratório tem a finalidade de servir como minhas máquinas virtuais para laboratórios futuros, incluindo uma máquina Windows e uma máquina Linux.

## 🖥️ Ambiente

- Máquinas virtuais (sistema, memória, rede)
- Ferramentas usadas
- Máquina Ubuntu (Linux)
    - Memória: 6gb
    - vCPU: 2
- Máquina Windows 11
    - Memória: 8gb
    - vCPU: 4
- Rede NAT (NAT Network)

## 🛠️ Passo a passo

**1. Criar a Rede NAT no VirtualBox (no host)**
Configuração feita pela interface gráfica; abaixo, os comandos equivalentes
```bash
VBoxManage natnetwork add --netname LabNAT --network "10.0.10.0/24" --enable --dhcp on
```

**2. Conectar as duas VMs na rede (com as VMs desligadas)**
Configuração feita pela interface gráfica; abaixo, os comandos equivalentes

```bash
VBoxManage modifyvm "Ubuntu" --nic1 natnetwork --nat-network1 LabNAT
VBoxManage modifyvm "Windows" --nic1 natnetwork --nat-network1 LabNAT
```

**3. Conferir o IP de cada VM**
```bash
ip a        # Ubuntu
ipconfig    # Windows
```

**4. Liberar o ping no firewall do Windows (PowerShell como administrador)**
Configuração feita pela interface gráfica; abaixo, os comandos equivalentes:
```powershell
New-NetFirewallRule -DisplayName "Permitir Ping" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
```

**5. Testar a comunicação entre as VMs**
```bash
ping -c 4 10.0.10.5    # no Ubuntu
ping 10.0.10.3         # no Windows
```

**6. Testar internet e DNS**
```bash
ping 8.8.8.8       # internet (no Ubuntu, Ctrl+C para parar)
ping google.com    # DNS
```

**7. Criar o snapshot de cada VM (no host)**
```bash
VBoxManage snapshot "Ubuntu" take "instalacao-limpa"
VBoxManage snapshot "Windows" take "instalacao-limpa"
```

## 📸 Evidências

![VM Windows](img/file-6169e85d8ffa891879a39df629520b6b.png)

![VM Ubuntu](img/file-416193b94f184d8d70752b1189a8e4a0.png)

![Ping do Windows para o Ubuntu](img/file-c0b8d2ed20f640b41f6d29980e0db201.png)

![VMs Funcionando](img/file-c1c68b32bdc40a73181308cb68a5c49e.png)

## 🧩 Problemas que tive e como resolvi

| Problema | Causa | Solução |
| --- | --- | --- |
| Ping para o Windows não respondia | Firewall bloqueia ICMP por padrão | Liberar a regra Echo Request (ICMPv4-In) |
| `term is not recognized` | Erro de digitação (`New-Ner...`) | Corrigir para `New-NetFirewallRule` |
| `positional parameter cannot be found` | Espaço entre `-` e `IcmpType` | Escrever `-IcmpType` junto |
| `Access is denied` (erro 5) | PowerShell sem privilégio de administrador | Executar como administrador |
| UAC sem o botão Yes | Usuário comum e nenhum administrador ativo | \[Modo de Segurança ou VM recriada\] |

## 📚 O que aprendi

- Aprendi o passo a passo para instalar o VirtualBox e também o passo a passo para subir e configurar as máquinas virtuais necessárias para o laboratório.
- Configurar uma rede NAT para que ambas as VM converse entre si
- Testar Comunicação entre as VMs/ Internet e DNS

## 🔗 Referências

-
