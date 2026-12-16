# Ficha do cliente – Amparo Assis Contábil

## Dados gerais

| Campo | Valor |
|---|---|
| Cliente | Amparo Assis Contábil |
| Ramo | Escritório de contabilidade |
| Região | São Roque/SP e região |
| Contato principal | Natalia |
| Início do relacionamento | [DEFINIR] |

## Condições combinadas

| Item | Combinado |
|---|---|
| Valor por hora (remoto) | R$ 50,00 |
| Atendimento | Remoto via AnyDesk; presencial quando necessário (Artur mora perto) |
| Valor por hora (presencial) | R$ 50,00 |
| Manutenção mensal | R$ 100 a R$ 250/mês (2 a 5 h) · mínimo R$ 100 em mês só de conferência |
| Projetos | Orçados e enviados para aprovação antes de qualquer execução |
| Pagamento | Pix (histórico); nota fiscal disponível quando necessário |
| Backup em nuvem | As responsáveis já demonstraram interesse em uma cópia na nuvem |

## Contexto

- O suporte técnico era feito por um profissional de São Paulo. A Amparo quer passar esse
  suporte para o Artur por proximidade e para evitar custo de deslocamento.
- A Natalia pretende repassar serviços do Artur para os clientes dela: sites, análise de dados
  e aplicativos. Nos documentos, não tratar esses clientes como "pequenos comércios".
- Interesse atual: automatizar processos da contabilidade usando agentes de IA ou automações
  mais simples (n8n, rotinas na própria máquina).

## Ambiente de TI (resumo)

| Item | Situação |
|---|---|
| Servidor | Dell OptiPlex · Windows 10 · disco NVMe 2 TB (migrado de SSD SATA 1 TB) |
| Sistema da folha | Folhamatic FolhaWin (fora do escopo de consultoria; suporte só à infraestrutura) |
| Banco de dados | PostgreSQL 10 |
| Backup | HD externo ligado direto no servidor · conteúdo copiado [VERIFICAR] |
| Estações | Cerca de 10 computadores, além do servidor |
| Acesso remoto | AnyDesk e TeamViewer (servidor e máquina do Lucas) · IDs [VER COFRE] |
| Internet | Dois links: Claro (modem em bridge) na WAN e NetCintra (modem em bridge, PPPoE no ER605) na WAN/LAN1 |
| Mapa da rede | `00-cliente/mapa-rede-2026-12.pdf` (feito pelo Angelo): ER605 → switch de 24 portas no quadro de energia → estações das 3 salas |
| Roteador principal | TP-Link ER605 (Omada) · gateway e DHCP da rede `192.168.100.0/24` · configurado pelo Angelo (TI) · senha [VER COFRE] |
| Reservas de IP | Todos os aparelhos têm reserva no ER605 (Network → LAN → Address Reservation) |
| Rede do servidor | `AC-SERVIDOR` · IP **192.168.100.200** por DHCP com reserva no ER605 · tipo de rede deve ser `Private` · unidades das estações usam o nome `\\AC-SERVIDOR` |
| Roteador do Wi-Fi | Mercury · reserva "Roteador" (.250) no ER605 · deve ficar em modo AP, sem DHCP · senha igual à do ER605 [VER COFRE]. Em 16/12/2026 voltou à configuração de fábrica e entregou IPs 192.168.1.x [VERIFICAR reconfiguração] |
| Rede antiga | 192.168.0.x (o próprio ER605 era o 192.168.0.1) · migrada para 100.x pelo Angelo · data [VERIFICAR] |
| Sistema operacional | Barra de tarefas aparenta Windows 11: confirmar com `winver` [VERIFICAR] |

## Riscos já identificados

1. **Sem rotina confirmada de backup do banco.** O HD externo existe, mas não se sabe se ele
   recebe uma cópia confiável do banco. [VERIFICAR]
2. **Backup em HD sempre ligado.** Um vírus, um pico de energia ou uma exclusão por engano
   atingem o servidor e o backup ao mesmo tempo. Falta uma cópia fora do servidor.
3. **Sem monitoramento do servidor.** Os problemas só aparecem quando o sistema para.
4. **Windows 10 sem suporte** desde outubro de 2025: não recebe mais atualizações de segurança.
5. **PostgreSQL 10 sem suporte** desde novembro de 2022. A troca de versão depende do fornecedor
   do sistema da folha; registrar e não mexer sem a aprovação dele.
6. **Dois clones prontos para dar boot na mesma máquina.** Em out/2026 o servidor subiu pelo
   SSD antigo depois de uma queda de energia. Ver `01-historico/2026-10-incidente-boot-ssd-antigo.md`.
7. **Desligamentos inesperados frequentes** (09, 13 e 16/10/2026). Bateria da placa-mãe
   possivelmente fraca [VERIFICAR se foi trocada]. **Nobreak instalado** (SMS, com o SMS Power View no
   servidor e alertas pelo portal Alerta 24H, na conta do Angelo). A energia oscila quase todo dia
   (5 oscilações de até 1 min entre 13 e 15/12/2026, todas seguradas pelo nobreak). Em 16/12/2026 o
   nobreak não registrou nada, mas o roteador do Wi-Fi e o ER605 reiniciaram. Provavelmente os
   aparelhos de rede **não estão no nobreak**. Cobertura e autonomia: [VERIFICAR no local].
8. **Segundo servidor DHCP na rede.** O roteador do Wi-Fi passou a entregar IPs 192.168.1.x depois
   da queda de energia de 16/12/2026, deixando o servidor e parte das estações sem rede. Ver
   `01-historico/2026-12-16-rede-dhcp-duplicado.md`.

Detalhes de cada atendimento: ver `01-historico/`.

## Fora do escopo (decisão do Artur)

- **Conferência e conciliação contábil** como responsabilidade do Artur. Pode ser automatizada
  como projeto, mas a responsabilidade pela conferência continua com o escritório.
- **Consultoria de uso do sistema da folha.** O Artur faz a ponte técnica com o fornecedor
  quando necessário.
- **Cadastro de usuários**: o escritório não tem essa necessidade.
