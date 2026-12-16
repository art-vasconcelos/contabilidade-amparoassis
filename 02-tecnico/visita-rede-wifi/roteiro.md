# Roteiro – Visita presencial: Wi-Fi (Mercury), estações, folha e nobreak

| Campo | Valor |
|---|---|
| Data prevista | 17/12/2026 (horário: [DEFINIR com a Natalia]) |
| Origem | Atendimento de 16/12: `01-historico/2026-12-16-rede-dhcp-duplicado.md` |
| Mapa da rede | `00-cliente/mapa-rede-2026-12.pdf` (do Angelo) |
| Cobrança | Hora presencial (ver ficha) · horas: [DEFINIR ao final] |

Ordem pensada para resolver primeiro o que derruba a rede (o Mercury). A folha e o nobreak vêm
depois. **Não reiniciar o servidor**: o incidente do disco de boot ainda está aberto.

---

## 0. Antes de sair

- [ ] Notebook com cabo de rede e **2 cabos de rede extras** (~2 m)
- [ ] Clipe ou alfinete (botão de reset do Mercury)
- [ ] Senha do ER605, que é a mesma que o Mercury deve usar: [VER COFRE]
- [ ] **Nome e senha da rede Wi-Fi antiga.** Pedir ao Angelo antes. Se ele não tiver, recuperar no
      local (passo 2.1)
- [ ] Confirmar com o Angelo:
      - se o Mercury deve ficar com **IP fixo 192.168.100.250** (a reserva no ER605 é para o MAC
        `...9C-0E`);
      - qual era o nome da rede Wi-Fi.

## 1. Chegada (5 min)

- [ ] Perguntar o que aconteceu desde ontem: o Mercury foi desligado? As máquinas foram reiniciadas?
      Alguém ficou sem rede?
- [ ] Localizar o Mercury e **de onde vem o cabo dele**: provavelmente do switch de 24 portas, no
      quadro de energia.
- [ ] Foto do Mercury: etiqueta com modelo, MAC e rede Wi-Fi de fábrica, e das portas com os cabos.

## 2. Mercury em modo AP (30–45 min)

### 2.1 Recuperar o nome e a senha do Wi-Fi antigo (se o Angelo não passar)

Numa estação ou num notebook que já se conectou ao Wi-Fi do escritório:

```bash
netsh wlan show profiles
```

```bash
netsh wlan show profile name="NOME-DA-REDE" key=clear
```

A senha aparece em **"Conteúdo da Chave"**. Usar o **mesmo nome e a mesma senha** para os celulares
e notebooks reconectarem sozinhos.

### 2.2 Isolar e acessar

1. **Tirar o cabo que liga o Mercury ao switch.** Assim o DHCP dele não atinge a rede enquanto
   ele é configurado.
2. Ligar o notebook por cabo numa porta **LAN** do Mercury, com a placa de rede em IP automático.
   O notebook deve receber 192.168.1.x.
3. Abrir `http://mwlogin.net` ou `http://192.168.1.1`.
4. **Se não abrir** (o Angelo disse que ele não responde): reset de fábrica. Com o Mercury ligado,
   segurar o botão **Reset** por ~10 s com o clipe, esperar reiniciar (~1–2 min) e tentar de novo.
5. No primeiro acesso, criar a senha de administrador: a mesma do ER605 [VER COFRE].

### 2.3 Configurar

O nome dos menus varia conforme o modelo. Procurar **"Modo de Operação" / "Operation Mode"**.

- [ ] Modo: **Ponto de Acesso (Access Point / AP)**
- [ ] IP da LAN: **fixo** `192.168.100.250` · máscara `255.255.255.0` · gateway `192.168.100.1` ·
      DNS `192.168.100.1` (se pedir). Se preferir automático, conferir depois no ER605 qual IP ele pegou.
- [ ] **DHCP: desligado.** Em modo AP costuma desligar sozinho, mas conferir.
- [ ] Wi-Fi 2,4 GHz e 5 GHz: **mesmo nome e senha de antes** (passo 2.1), segurança WPA2/WPA3
- [ ] Gerenciamento remoto, WPS e "acesso de convidados": desligados (se existirem)
- [ ] Salvar. Exportar o backup da configuração, se houver a opção, e guardar fora do repositório.

### 2.4 Religar na rede e validar

1. Recolocar o cabo do switch no Mercury, na porta indicada para modo AP (geralmente a LAN ou a
   WAN, conforme o manual do modelo).
2. Notebook **no Wi-Fi** do Mercury:

```bash
ipconfig /all
```

   O certo é **IPv4 192.168.100.x** e **Servidor DHCP 192.168.100.1**. ✅

3. Testar o Mercury e a internet:

```bash
ping 192.168.100.250
```

```bash
ping 8.8.8.8
```

4. ER605 → Network → LAN → **DHCP Client List**: o notebook deve aparecer lá.
5. **Prova final de que não sobrou DHCP estranho:** com o notebook **por cabo** no switch, rodar
   `ipconfig /release` e `ipconfig /renew` 3 vezes. As 3 têm que dar 192.168.100.x.

## 3. Estações pendentes (15–20 min)

Para cada uma, rodar `ipconfig /release` e `ipconfig /renew` e conferir se o IP bate com a reserva
(mapa / ER605):

| Estação | Esperado | Observação |
|---|---|---|
| Debora | 192.168.100.106 | Ficou sem IP ontem. Conferir o cabo até o switch |
| Luci | 192.168.100.104 | Estava em 192.168.1.100 |
| Máquina `b8-85-84-b7-84-8e` | ? | Estava em 192.168.1.104 e **não tem reserva**. Identificar (`hostname`) e pedir reserva ao Angelo |
| Demais (Lucas, Mauro, Luciana, Thais, Natalia) | conforme o mapa | Conferir rapidamente com `ipconfig` |

Em cada uma, abrir a unidade **Y: (\\AC-SERVIDOR)** e confirmar a **rede `Private`**:

```bash
Get-NetConnectionProfile
```

## 4. Folha (Folhamatic) e PostgreSQL (15 min)

- [ ] Abrir a folha em **duas estações** e fazer uma consulta simples.
- [ ] **Só se der erro de conexão:** no servidor, abrir o `pg_hba.conf` (pasta `data` do PostgreSQL 10)
      e ver se há uma linha liberando `192.168.100.0/24`. Se só houver `192.168.0.0/24` ou
      `192.168.1.0/24`, **copiar a linha existente** e trocar só a faixa, mantendo o mesmo método de
      autenticação. Recarregar a configuração do PostgreSQL. Se precisar reiniciar o serviço, avisar
      o escritório antes.
- [ ] Não mexer em mais nada da folha (fora do escopo, ver ficha).

## 5. Servidor: conferências rápidas (10 min, sem reiniciar)

```bash
ipconfig /all
```

Esperado: 192.168.100.200, Servidor DHCP 192.168.100.1.

```bash
Get-NetConnectionProfile
```

Esperado: `Private`.

Apagar a entrada ARP estática antiga (192.168.0.1 → ER605):

```bash
netsh interface ipv4 delete neighbors "Ethernet" 192.168.0.1
```

Situação do disco de boot, **só para registrar** (incidente de out/2026):

```bash
Get-Disk | Select-Object Number, FriendlyName, Size, IsBoot
```

```bash
winver
```

Confirmar a versão do Windows (pendência da ficha).

## 6. Nobreak (15 min)

- [ ] Foto da etiqueta: **modelo, potência (VA/W)**, e da tela ou dos LEDs.
- [ ] Listar **o que está ligado nele**. O ideal é: servidor, monitor do servidor, ER605, switch de
      24 portas, modems Claro e NetCintra, e Mercury.
- [ ] O **switch fica no quadro de energia**: ver se ele (e o ER605 e os modems) alcança o nobreak.
      Se não alcançar, anotar como proposta: um segundo nobreak pequeno para a rede [DEFINIR orçamento].
- [ ] No SMS Power View (servidor): **carga (%)** e **autonomia estimada** com o que estiver ligado.
- [ ] Perguntar se a **bateria da placa-mãe do servidor** já foi trocada (pendência de out/2026).

## 7. Itens para o Angelo (anotar, não mexer)

- [ ] Relógio de ponto respondendo no **.199**, que está reservado como "PC-Reserva". Ver se o ponto
      tem IP fixo e criar uma reserva própria para ele.
- [ ] Reservas com nome trocado (ex.: AC-THAIS no .101, mas vista no .114 com outro MAC).
- [ ] Incluir no mapa: servidor (.200), DVR (.100), alarme (.150), ponto e Mercury (.250).

## 8. Fechamento

- [ ] Teste final com a Natalia ou o Lucas: internet, pastas, folha, impressão e Wi-Fi no celular.
- [ ] Anotar o horário de chegada e saída: [DEFINIR] h presenciais.
- [ ] Atualizar `01-historico/2026-12-16-rede-dhcp-duplicado.md` (pendências resolvidas) e a ficha
      (Mercury, nobreak, Windows, disco de boot).
- [ ] Mensagem no grupo com o resumo e o que ficou para o Angelo.
- [ ] Lembrar o Lucas de trocar a senha do TeamViewer.
