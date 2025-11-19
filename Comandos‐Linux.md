# Autenticação GitHub no Linux (Git)

## Configuração Inicial do Git
Esses comandos servem para configurar sua identidade no Git (necessário para enviar códigos ao GitHub):

´´´´´bash
git config --global user.name "seu nome"

git config --global user.email seuemail@gmail.com

git config --global core.editor vim

git config --global merge.tool vimdiff

git config --global color.ui true


## git push (enviar ao github)

Comandos | Função
-- | --
sudo -i | modo administrador
sudo apt update | atualiza a lista de pacotes
sudo apt upgrade | atualiza os programas
sudo apt full-upgrade | atualização completa
sudo apt dist-upgrade | atualiza o kernel
sudo apt autoremove | remove pacotes desnecessários
sudo apt autoclean | limpa arquivos temporários
sudo apt clean && sudo apt update | limpa cache e atualiza
sudo reboot | reinicia o sistema
poweroff | desliga o sistema
sudo uname -a | ver a versão