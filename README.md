# Rede corporativa no Packet Tracer

Comecei com uma matriz e uma filial pra colocar em prática o que aprendi no curso de Redes da Cisco. O laboratório cresceu pra seis unidades no DF, com 63 dispositivos conectados, incluindo 48 PCs e três servidores.

Usei OSPF pra ligar as unidades em anel, VLANs pra separar os setores e DHCP pra distribuir IPs. No simulador, derrubei o enlace entre Brasília e Taguatinga e, depois de alguns segundos, o tráfego voltou por Sobradinho. Também conferi que um PC da filial abriu a intranet da matriz e que a rede de visitantes ficou sem acesso a ela.

Pra testar, abra o [projeto de seis unidades](rede-corporativa-6-unidades.pkt) no Packet Tracer 9.0.1. A [primeira versão](rede-matriz-filial.pkt) também está aqui.

Usei o [packet-tracer-pkt-format](https://github.com/aacanadaa/packet-tracer-pkt-format) pra automatizar parte da montagem.
