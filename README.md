# Simulating-Password-Brute-Force-Attack-
Projeto prático de cibersegurança utilizando Kali Linux, Medusa e ambientes vulneráveis para simulação de ataques de força bruta em FTP, DVWA e SMB. Inclui configuração de laboratório virtual, documentação dos testes, validação de acessos e estratégias de mitigação.

# Ferramentas utilizadas:
- Oracle VirtualBox
- Kali Linux
- Metasploitable 2

#Configuração do laboratório 

1. Realizar a instalação das ferramentas:
   Oracle VirtualBox - https://www.virtualbox.org/wiki/Downloads (selecionar VirtualBox Platform Packages de acordo com seu Sisterma Operacional)
   Kali Linux - https://www.kali.org/get-kali/#kali-virtual-machines (selecionar o VirtualBox - necessário 14/15 GB livres)
   Metasploitable 2 - https://sourceforge.net/projects/metasploitable2/ (pesquisar no google "metasploitable 2 sourceforge")

2. Criando as máquinas virtuais do Kali Linux e do Metasploitable 2
   Kali Linux:
   Selecione "Novo" no Oracle VirtualBox - escolha um nome para a MV
   Vá em "Utilizar um disco rígido virtual existente" - selecione o kali linux instalado
   Finalizar

   Metasploitable 2
   Selecione "Novo" no Oracle VirtualBox - escolha um nome para a MV
   Vá em "Utilizar um disco rígido virtual existente" - selecione o Metasploitable instalado
   Finalizar

   Observação: as configurações restantes da MV são de sua preferencia.

3. Configurando as máquinas virtuais do Kali Linux e do Metasploitable 2
   O procedimento abaixo é seguido em ambas as MV´s:
   Selecione a MV -> Abara as configurações -> vá em "Rede" -> Procure o "Ligado a:" ou "Conectado a:" -> selecione "Placa de Rede Exclusiva de Hospedeiro (host-only)" -> salvar alteração

4. Cenários de teste
   FTP: simular um servidor antigo que pode estar com falhas de segurança. O objetivo é verificar se ele está exposto e vulnerável ou não
   
