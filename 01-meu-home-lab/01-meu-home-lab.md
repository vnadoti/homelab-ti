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
    - vCPU: 4 Rede NAT (NAT Networdk)

## 🛠️ Passo a passo

1. Primeiro passo\
   comando usado
2. Segundo passo
3. ...

## 📸 Evidências

!\[\[Lab 01 - Lab 01 · Meu home lab-1798373500241.webp\]\] !\[\[Lab 01 - Lab 01 · Meu home lab-1798373509054.webp\]\] !\[\[Lab 01 - Lab 01 · Meu home lab-1798373526011.webp\]\] !\[\[Lab 01 - Lab 01 · Meu home lab-1798387227821.webp\]\]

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
-

## 🔗 Referências

-
