# Atendimento – Servidor e parte das máquinas sem rede após queda de energia

| Campo | Valor |
|---|---|
| Data | 16/12/2026 |
| Comunicado por | Lucas, às 08:00 (WhatsApp) |
| Atendimento | Remoto: TeamViewer na máquina do Lucas e, depois, no servidor · Lucas executando comandos no servidor |
| Duração | ~1h10 (08:00 → 09:10) |
| Cobrança | **Não cobrado** (cortesia, avisado no grupo). A visita presencial para configurar o roteador do Wi-Fi será cobrada, se for feita (aguardando o ok do escritório) |
| Status | 🟡 Servidor normalizado · falta corrigir o roteador do Wi-Fi e algumas estações |

## Sintoma

O servidor ficou sem internet e sem rede. Parte das estações tinha internet e outra parte não.
As estações sem rede não acessavam as pastas do servidor.

## Causa

De madrugada (~02:05), o **roteador do Wi-Fi** (reserva "Roteador" no ER605, MAC
WAN `38-6B-1C-55-9C-0E` / LAN `38-6B-1C-55-9C-0D`) passou a entregar IPs **192.168.1.x** na rede
do escritório, com ele mesmo (192.168.1.1) como gateway e **sem internet**. A rede passou a ter
**dois servidores DHCP**: o ER605 (192.168.100.x, correto) e esse roteador.

Cada máquina que pediu IP depois disso ficou com o primeiro que respondeu. O servidor pegou
`192.168.1.101` às 02:05 e ficou isolado: sem internet e fora da faixa das estações que estavam
no ER605.

**Confirmado pelo Angelo (09:40):** o roteador do Wi-Fi (**Mercury**) saiu do modo AP e **voltou à
configuração de fábrica**. Ele não responde nem no IP de fábrica nem no configurado, e precisa ser
reconfigurado presencialmente. A senha é a mesma do ER605 [VER COFRE]. Pelo mapa do Angelo, ele não
aparece no desenho porque deveria ser "transparente" na rede, em modo AP.

**Não foi uma queda longa de energia.** O nobreak (SMS, monitorado pelo portal Alerta 24H) **não
registrou nenhum evento em 16/12**: o último foi em 15/12, às 19:30. A explicação mais provável é
que o roteador do Wi-Fi e o ER605 **não estejam ligados no nobreak** e tenham reiniciado por uma
oscilação curta, ou que tenham sido religados manualmente. O ER605 foi religado às ~07:52.
[VERIFICAR no local o que está ligado no nobreak]

Oscilações registradas pelo nobreak nos dias anteriores, todas seguradas por ele:

| Data | Hora | Duração |
|---|---|---|
| 13/12 | 11:07 | < 1 min |
| 13/12 | 18:06 | < 1 min |
| 14/12 | 17:50 | < 1 min |
| 15/12 | 06:59 | < 1 min |
| 15/12 | 19:29 → 19:30 | ~1 min |

A energia do escritório oscila quase todo dia. Qualquer aparelho fora do nobreak reinicia a cada
oscilação.

## Topologia levantada

Mapa oficial do Angelo: `00-cliente/mapa-rede-2026-12.pdf`.

```
Modem Claro (bridge) ──────┐
                           ├─ TP-Link ER605 (192.168.100.1) ── Switch 24 portas (quadro de energia)
Modem NetCintra (bridge) ──┘                                     ├─ Sala da Frente: Lucas, Mauro (+ impressora), Debora, Brother .152
                                                                 ├─ Sala do Meio: Luciana (+ Epson USB), Luci
                                                                 ├─ Sala do Fundo: Thais, Natalia, Brother .151
                                                                 └─ (fora do mapa) servidor .200, DVR .100, alarme .150,
                                                                    ponto .199, roteador Wi-Fi Mercury em modo AP (.250)
```

- **ER605** (Omada, firmware 2.2.5): gateway `192.168.100.1`, DHCP ligado, **reserva de IP para
  todos os aparelhos**, configurada pelo Angelo. O servidor (`AC-SERVIDOR`, MAC `A4-BB-6D-7C-22-74`)
  está reservado em **192.168.100.200**.
- Duas internets: WAN (Claro, IP dinâmico) e WAN/LAN1 (PPPoE, outra operadora). As duas ficaram
  no ar o tempo todo. Não houve falha das operadoras.
- A faixa antiga (192.168.0.x, gateway 192.168.0.1, registrada na ficha em out/2026) era o próprio
  ER605. O servidor ainda tinha uma entrada ARP estática `192.168.0.1 → MAC do ER605`. O Angelo
  migrou para 100.x mantendo o final dos IPs (ex.: alarme .150, servidor .200). Data da migração:
  [VERIFICAR com o Angelo]

## Linha do tempo

| Hora | Evento |
|---|---|
| 15/12 19:30 | Último evento do nobreak (energia recuperada depois de ~1 min em bateria) |
| ~02:05 | O roteador do Wi-Fi reinicia e passa a entregar IPs. O servidor recebe `192.168.1.101` dele. O nobreak não registra nada |
| 06:47 | O PC do Lucas recebe IP do ER605 (100.107) |
| ~07:52 | O ER605 é religado (log sem data, "2018-01-01", até 07:59 · 22 min ligado às 08:16) |
| 07:59 | O ER605 recusa o pedido do servidor para manter o IP 1.101 |
| 08:00 | O Lucas avisa no WhatsApp |
| 08:06 | Acesso remoto à máquina do Lucas |
| 08:15–08:42 | Diagnóstico no ER605: status, log, lista ARP e reservas |
| 08:48 | Pergunta no grupo de TI sobre a faixa correta. Complemento enviado depois de encontrar as reservas |
| ~08:58 | No servidor, `ipconfig /release` + `/renew` → **192.168.100.200** |
| 09:01 | Acesso ao servidor: internet ok, rede `Private` confirmada, `arp -a` identifica o 192.168.1.1 |
| 09:08 | Aviso no grupo com causa e pendências. A Luciana já estava funcionando |

## O que foi feito

1. Diagnóstico na máquina do Lucas: `ipconfig /all`, histórico de redes do Windows (registro
   `NetworkList`), `arp -a` e varredura da faixa 100.x.
2. ER605: status (duas WANs no ar), log do sistema, lista ARP (Firewall → Anti ARP Spoofing →
   ARP List) e reservas (Network → LAN → Address Reservation).
3. Servidor: `ipconfig /release` e `/renew` → IP reservado 192.168.100.200. Rede confirmada como
   `Private` (`Set-NetConnectionProfile`). Internet testada (`ping 8.8.8.8`).
4. Estações: `ipconfig /release` e `/renew` na Luciana (ok).
5. Nada foi alterado no ER605.

## Pendências

| # | Pendência | Responsável |
|---|---|---|
| 1 | **Roteador do Wi-Fi (Mercury):** voltou à configuração de fábrica (confirmado pelo Angelo). Reconfigurar presencialmente em **modo AP, sem DHCP**. Até lá, **desligá-lo da tomada** evita que as máquinas peguem 192.168.1.x de novo, mas derruba o Wi-Fi | Artur presencial (aguardando ok) |
| 2 | Estações ainda em 192.168.1.x: Debora (ficou sem IP depois do renew; conferir o cabo), AC-LUCI (`d0-94-66-ab-3b-80`) e uma máquina sem reserva (`b8-85-84-b7-84-8e`, identificar) | Lucas, com `ipconfig /release` + `/renew` |
| 3 | Testar a folha (Folhamatic) numa estação. Se recusar a conexão, conferir se o `pg_hba.conf` libera `192.168.100.0/24` | Artur |
| 4 | Apagar a entrada ARP estática antiga no servidor (`arp -d 192.168.0.1`) | Artur |
| 5 | Possível conflito no `.199`: reserva "PC-Reserva", mas quem respondeu nesse IP foi o relógio de ponto (IRep) | Angelo |
| 6 | Faxina nas reservas: nomes que não batem com as máquinas (ex.: AC-THAIS reservada no .101, mas vista no .114 com outro MAC) | Angelo |
| 7 | Pedir ao Lucas para trocar a senha do TeamViewer da máquina dele (foi enviada pelo WhatsApp) | Lucas |
| 9 | **Antes de reiniciar as máquinas** (sugestão do Angelo: no almoço), desligar o Mercury. Senão elas podem pegar IP dele de novo. **Não reiniciar o servidor** | Lucas |
| 8 | **Nobreak:** conferir quais aparelhos estão ligados nele e, se a potência permitir, passar o ER605, o switch e o roteador do Wi-Fi para o nobreak. Registrar o modelo e a autonomia | Artur presencial |

As unidades mapeadas das estações (X:, Y:, Z:) usam o **nome** `\\AC-SERVIDOR`, e não o IP.
Por isso, voltaram a funcionar sem ajuste.

## Lições

1. **Dois DHCP na mesma rede** dão um sintoma confuso ("umas máquinas funcionam, outras não").
   O campo **"Servidor DHCP"** do `ipconfig /all` mostra na hora quem entregou o IP.
2. Roteador secundário (Wi-Fi) ligado na rede do escritório precisa estar em **modo AP, sem DHCP**.
   Depois de uma queda ou de um reset, ele não pode virar um segundo servidor de IP.
3. **O nobreak está funcionando, mas pode não estar protegendo a rede.** Ele segurou 5 oscilações
   em 3 dias e não registrou nada em 16/12, mas o roteador do Wi-Fi e o ER605 reiniciaram. Os
   aparelhos de rede (ER605, switch e roteador do Wi-Fi) precisam estar no nobreak junto com o
   servidor. O portal Alerta 24H (SMS) mostra o histórico de eventos do nobreak.
4. O servidor **não foi reiniciado** de propósito: o incidente do disco de boot ainda está aberto
   (ver `2026-10-incidente-boot-ssd-antigo.md`).
5. Registrar a topologia da rede na ficha. A faixa tinha mudado (0.x → 100.x) sem registro aqui.
