# Rede corporativa no Cisco Packet Tracer

Laboratório de uma empresa fictícia com **seis unidades, 63 dispositivos conectados e 63 enlaces**. O cenário tem seis roteadores Cisco 2911, seis switches Cisco 2960, 48 estações e três servidores. A rede de duas unidades foi o ponto de partida para aplicar conceitos do curso de Redes da Cisco.

Abra [rede-corporativa-6-unidades.pkt](rede-corporativa-6-unidades.pkt) no Packet Tracer 9.0.1 e use a aba **Logical**. A [versão inicial](rede-matriz-filial.pkt) também está nesta pasta.

## Topologia e endereçamento

```text
Brasília ────── Taguatinga ────── Ceilândia
    │                                │
Sobradinho ────── Gama ────── Samambaia
```

| Unidade | Área OSPF local | Prefixo da unidade | Serviço |
| --- | --- | --- | --- |
| Brasília (matriz) | 10 | `10.1.0.0/16` | Intranet em `10.1.50.10` |
| Taguatinga | 20 | `10.2.0.0/16` | |
| Ceilândia | 30 | `10.3.0.0/16` | Portal de suporte em `10.3.50.10` |
| Samambaia | 40 | `10.4.0.0/16` | |
| Gama | 50 | `10.5.0.0/16` | Portal de contingência em `10.5.50.10` |
| Sobradinho | 60 | `10.6.0.0/16` | |

O anel usa OSPF na área 0, com uma rede `/30` por enlace, de `10.255.0.0/30` a `10.255.0.20/30`. Cada roteador anuncia as sub-redes da sua unidade e usa subinterfaces 802.1Q para rotear entre as VLANs pelo tronco ligado ao switch.

| VLAN | Uso | Sub-rede da unidade N | Portas no switch |
| --- | --- | --- | --- |
| 10 | Administrativo | `10.N.10.0/24` | Fa0/1–3 |
| 20 | Operações | `10.N.20.0/24` | Fa0/4–6 |
| 40 | Visitantes | `10.N.40.0/24` | Fa0/7–8 |
| 50 | Serviços locais | `10.N.50.0/24` | Fa0/9 onde há servidor |

O gateway de cada VLAN termina em `.1`. Os três pools DHCP de cada roteador excluem `.1` a `.49`. As estações com sufixo `ADM3` usam DHCP e as demais usam IP fixo para facilitar os testes. A ACL `VISITANTES-IN` permite DHCP e ping ao próprio gateway e impede o acesso roteado às outras redes. As portas de acesso em uso têm PortFast e BPDU Guard. As portas livres ficam desativadas.

## Testes no simulador

| Teste executado | Resultado |
| --- | --- |
| Vizinhança OSPF de Taguatinga | Brasília e Ceilândia em `FULL` |
| Brasília → servidor em Ceilândia | 5 de 5 respostas após a convergência |
| Queda de `G0/1` em Brasília | OSPF mudou o próximo salto de `10.255.0.2` para `10.255.0.21`. O ping voltou a responder 5 de 5 pelo caminho alternativo. |
| `TAGUATINGA-ADM1` e `TAGUATINGA-ADM3` → intranet | Ambos alcançaram o servidor da matriz, incluindo a estação configurada para DHCP |
| DHCP e HTTP em `TAGUATINGA-ADM3` | Recebeu `10.2.10.50/24`, com gateway `10.2.10.1`, e abriu a página da intranet em `http://10.1.50.10` |
| `TAGUATINGA-VIS1` | Alcançou o gateway local e teve o acesso à intranet bloqueado |

### Como repetir

- **OSPF.** No roteador de Taguatinga, `show ip ospf neighbor` deve listar Brasília e Ceilândia em `FULL`. Use `show ip route ospf` para conferir as rotas remotas.
- **Acesso entre unidades.** No roteador de Brasília, execute `ping 10.3.50.10`. O destino é o servidor de suporte em Ceilândia. No primeiro teste pode haver perda enquanto a rede resolve os endereços por ARP.
- **Caminho alternativo.** No roteador de Brasília, confira `show ip route 10.3.50.10`, desligue temporariamente a `G0/1` e aguarde a convergência. Confira o próximo salto pela `G0/0` e repita o ping. Reative a `G0/1` com `no shutdown` ao terminar.
- **Visitantes.** No PC `TAGUATINGA-VIS1`, teste `10.2.40.1` e depois `10.1.50.10`. O primeiro é o gateway local. O segundo pertence à rede corporativa e deve ser bloqueado.
- **DHCP.** Abra `TAGUATINGA-ADM3` em **Desktop → IP Configuration**. A faixa do pool começa em `10.2.10.50`. Após abrir o arquivo, aguarde a convergência ou avance o relógio do simulador.

A versão de seis unidades foi gerada com auxílio de uma ferramenta de leitura e escrita de arquivos do Packet Tracer. [packet-tracer-pkt-format](https://github.com/aacanadaa/packet-tracer-pkt-format)
