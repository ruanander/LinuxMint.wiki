# 📘 Guia de Estudos – GNU/Linux, Git, GitHub e Virtualização

---

# 1. 🔐 Acesso e Materiais Principais

## Autenticação no GitHub
- Fazer login no GitHub no **Windows (Desktop SENAC)**  
- Fazer login no **Linux Mint**  
- Necessário para clonar repositórios e sincronizar atividades

## Materiais das Aulas – GNU/Linux Desktop
### GitHub
🔗 Repositório: **vaamonde/dell-linuxmint**

### Rede SENAC-TAT
📁 Caminho:  
`T:\Publica\!!!!!!!RobsonVaamonde\LinuxMint`

### Materiais Extras de Estudo
- Guia Foca  
- SS64  
- Aurelio  
- DistroWatch  
- LPI Learning  

---

# 2. 💿 Instalação e Configuração do Linux Mint

## Etapas Iniciais
1. Copiar a **ISO do Linux Mint 22.2** para o computador.
2. Criar máquina virtual no **VirtualBox**.
3. Seguir o **Guia de Instalação (VirtualBox 7.1)**.
4. Instalar o **Linux Mint 22.2 (Zara)**.
5. Atualizar o sistema via **MintUpdate**.
6. Instalar os **Guest Additions** (Convidados do VirtualBox).

---

# 3. 🐧 Conhecendo as Distribuições Linux

| Família (Ano)        | Exemplos                       | Gerenciador de Pacotes      | Extensão |
|----------------------|--------------------------------|------------------------------|----------|
| Debian (1993)        | Ubuntu (2004), Linux Mint (2006) | apt-get / apt / dpkg        | .deb     |
| Red Hat (1995)       | Fedora (2003)                  | dnf / yum / rpm              | .rpm     |

Links úteis:  
🔗 Debian  
🔗 Ubuntu  
🔗 Linux Mint  

---

# 4. 🌐 Instalação de Softwares no Linux Mint

## Navegadores Recomendados
- Firefox (padrão): firefox.com/pt-BR  
- Google Chrome: google.com/chrome  
- Chromium: chromium.org  
- Microsoft Edge: microsoft.com/edge  
- Brave: brave.com/linux  
- Vivaldi: vivaldi.com  
- Opera: opera.com  
- Falkon: flathub.org  
- Midori: astian.org/midori-browser  

## Alternativas ao Microsoft Office
- LibreOffice (padrão): libreoffice.org  
- WPS Office: br.wps.com  
- FreeOffice: freeoffice.com  
- OnlyOffice Desktop: onlyoffice.com  

---

# 5. 🖥️ Terminal Linux (Bash/Shell)

## Teclas de Atalho Importantes

| Atalho | Função |
|--------|--------|
| **Ctrl + Alt + T** | Abrir terminal |
| **Ctrl + D** | Fechar terminal |
| **Ctrl + Alt + Backspace** | Reiniciar ambiente gráfico |
| **Ctrl + Alt + F1–F6** | Terminais virtuais |
| **Ctrl + Alt + F7** | Voltar ao ambiente gráfico |
| **Ctrl + L** | Limpar tela (clear) |
| **TAB** | Autocompletar |
| **Ctrl + Alt + L** | Bloquear tela |

---

# 6. 🔄 Atualização e Limpeza do Sistema via Terminal

```bash
sudo -i                           # modo administrador
sudo apt update                   # atualiza lista de pacotes
sudo apt upgrade                  # atualiza programas
sudo apt full-upgrade             # atualização completa
sudo apt dist-upgrade             # atualiza kernel
sudo apt autoremove               # remove pacotes desnecessários
sudo apt autoclean                # limpa arquivos temporários
sudo apt clean && sudo apt update # limpa cache e atualiza
sudo reboot                       # reinicia sistema
poweroff                          # desliga máquina

---

---

# 📘 Guia Completo: Ubuntu 25.10, Manjaro 25.10, Winux/Wubuntu 11.25 e Instalação no VirtualBox

---

# 📑 SUMÁRIO
1. Ubuntu Linux Desktop 25.10  
   - O que é  
   - Para que serve  
   - Objetivo  

2. Manjaro Linux Desktop 25.10  
   - O que é  
   - Para que serve  
   - Objetivo  

3. Instalação no VirtualBox  
   - Instalação do Manjaro  
   - Instalação do Ubuntu  
   - Guest Additions  

4. Wubuntu / Winux 11.25  
   - O que é  
   - Características  
   - Controvérsias  
   - Instalação  

5. Softwares Importantes  
   - Wine  
   - PlayOnLinux  
   - Steam Proton  

---

# 1. 🟧 Ubuntu Linux Desktop 25.10

## 🐧 O que é
Ubuntu 25.10 é uma distribuição GNU/Linux baseada no Debian.  
Usa o ambiente gráfico **GNOME**, oferecendo estabilidade, segurança e facilidade de uso.

## 🎯 Para que serve
Ideal para:
- Estudos e navegação  
- Desenvolvimento e programação  
- Produtividade  
- Multimídia  
- Uso profissional e doméstico  

## 🎯 Objetivo
Fornecer uma plataforma simples e estável para qualquer usuário, incentivando o uso de software livre.

---

# 2. 🟩 Manjaro Linux Desktop 25.10

## 🖥️ O que é
Manjaro 25.10 é baseado no **Arch Linux**, porém com instalação simples.  
É uma distribuição *rolling release*, recebendo atualizações contínuas.

Ambientes disponíveis:
- XFCE  
- KDE Plasma  
- GNOME  

## 🎯 Para que serve
Perfeito para:
- Uso diário  
- Programação  
- Jogos  
- Estudos de TI  
- Usuários que querem softwares sempre atualizados  

## 🎯 Objetivo
Trazer o poder do Arch, mas de forma acessível e estável.

---

# 3. 📀 Instalação no VirtualBox

---

# 🟩 Instalação do Manjaro Linux 25.10

## 1. Baixar arquivos necessários
- Instalar Oracle VirtualBox  
- Baixar ISO oficial do Manjaro  

## 2. Criar a Máquina Virtual
**VirtualBox → Novo**

**Configurações iniciais**

### (1) Nome e Sistema
