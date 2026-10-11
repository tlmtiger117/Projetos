# 11/10/26

# Bridge Project

- Objetivo do Projeto: Permitir comunicação direta entre um dispositivo físico e um virtual na mesma rede.

- Topologia de Rede: Bridge. Permite adicionar um dispositivo virtual a uma rede real através da placa de rede do PC real (a VM se conecta à mesma rede do host físico usando sua placa de rede virtual).

- Dispositivos:

   - PC Físico: Utilizado para usar o virtualizador (VirtualBox) e hospedar a máquina virtual.
   - Ubuntu Server (VM): A máquina virtual utilizada para se comunicar com o notebook através do Bridge.
   - Roteador físico: Utilizado para repassar os dados do notebook para a VM na mesma rede.
   - Notebook: Utilizado para interagir com a máquina virtual numa rede real.

- Configurações de rede:

   - VirtualBox: VM em Bridge Adapter e placa de rede virtual padrão.

   - Ubuntu Server: Configurar seu arquivo de rede com DHCP4 e atribuição automática em "/etc/netplan/(seu arquivo)". Aplicar e testar.

- Dificuldades:

   - 1° VM — Metasploitable: Era para ser essa, mas, por problemas de configuração, tive que abandonar a ideia (sistema antigo demais).

   - 2° Configuração de rede no Ubuntu Server: O adaptador estava errado (Internal Network), ao invés de Bridge.
