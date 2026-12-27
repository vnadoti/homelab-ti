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

1. Primeiro passo\
   comando usado
2. Segundo passo
3. ...

## 📸 Evidências

!\[VM Windows\](img/file-6169e85d8ffa891879a39df629520b6b.png)

!\[VM Ubuntu\](img/file-416193b94f184d8d70752b1189a8e4a0.png)

!\[Ping do Windows para o Ubuntu\](img/file-c0b8d2ed20f640b41f6d29980e0db201.png)

!\[VMs Funcionando\](img/file-c1c68b32bdc40a73181308cb68a5c49e.png)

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

## 🔗 Referências

-
