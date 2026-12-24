🇧🇷 Português · [🇺🇸 English](README.en.md)

# Brisa Backup

**Cópia de segurança do tablet num NAS ou servidor, com um toque.** Mostra se o último backup está em dia, faz o
backup com progresso real, guarda os últimos 5 e restaura com confirmação. Senhas **nunca** entram no backup.

App nativo (C + cairo + Xlib) do **[Brisa OS](https://github.com/Brisa-OS/brisa-os)**, na loja do Brisa
("Backup no NAS", categoria **Utilitários**).

## O que faz

- **Cartão de estado:** em dia / antigo / falhou / cancelado / nenhum, com data, "há quanto tempo", tamanho e destino.
- **Fazer backup agora:** progresso real (arquivos já copiados ÷ total) e *Cancelar*, sem deixar arquivo parcial.
  O backup roda destacado: fechar o app não o interrompe e reabrir mostra o andamento.
- **O que entra** (9 itens, com o tamanho de cada um): configurações, Wi-Fi, lista de apps da loja, Documentos,
  Imagens, Música, Vídeos, Jogos e ROMs, outros arquivos pessoais.
- **Agenda:** desligada, diária ou semanal. O serviço faz o backup sozinho quando vence, com Wi-Fi e bateria ≥ 30%
  (ou na tomada), e avisa na central de avisos.
- **Restaurar:** escolhe um dos backups do destino, confirma, e os apps da loja da lista são reinstalados.
- **Destinos:** o NAS do app Arquivos, **SMB** (com domínio, para redes com AD), **SFTP** (senha ou chave; precisa do
  `sshfs`, que vem no app Ponte) ou **WebDAV**.
- **Senhas fora:** as senhas do NAS, da VPN e da Ponte não vão para o backup. A senha do destino fica só no tablet
  (`/mnt/sd/backup.conf`, permissão 600) e nunca é mostrada de volta na tela; pode vir do cofre **Brisa Senhas** (🔑).

## Conteúdo

| Arquivo | O quê |
|---|---|
| `src/backup-nas.c` | a tela (app de toque) e o modo `--agenda` |
| `src/backup-nas-motor` | o trabalho (shell): `salvar`, `testar`, `enviar`, `listar`, `restaurar`, `tamanhos` |
| `src/backup-nas-servico` | inicia a agenda no começo da sessão |
| `src/backup-nas-teste.c` | teste automático no tablet (toque virtual, relatório PASSOU/FALHOU) |
| `idiomas/en.txt` | catálogo de tradução para o inglês |
| `Config.in`, `backup-nas.mk` | pacote do Buildroot (BR2_EXTERNAL do `brisa-os`) |

Teste sem NAS: `BACKUP_SD=/tmp/sd BACKUP_CONF=/tmp/sd/backup.conf BACKUP_TESTE_DIR=/tmp/destino backup-nas-motor enviar`.

## Compilar

Dentro do `brisa-os`, pelo `scripts/03-build-linux.sh`. Fora dele, num Linux com X11 e cairo, com os cabeçalhos do
[brisa-base](https://github.com/Brisa-OS/brisa-base):

```bash
gcc -std=gnu99 -O2 -I<caminho do brisa-base> src/backup-nas.c $(pkg-config --cflags --libs cairo cairo-xlib x11) -lm -o backup-nas
```

## Hardware

O Brisa OS foi feito e testado em **um aparelho específico**. Em outro hardware precisa de adaptação (DTS, U-Boot,
drivers e calibração do touch são deste tablet), mas a interface, a loja e os apps independem dele: veja
[quais tablets têm mais chance](https://github.com/Brisa-OS/brisa-os/blob/main/docs/15-compatibilidade.md) e
[como portar](https://github.com/Brisa-OS/brisa-os/blob/main/docs/16-portar-para-outra-placa.md).

| Item | Peça |
|---|---|
| Tablet | **Ainol Novo 7 Rainbow** (7"), placa-mãe genérica **SC3076N_V02** (revisão V02, 2012; usada por várias marcas) |
| SoC | **Allwinner A13** (sun5i): 1 núcleo **ARM Cortex-A8** a 1 GHz, GPU **Mali-400 MP1** (Mesa/lima) |
| PMIC | X-Powers **AXP209** |
| RAM | **512 MB** DDR3 (2× SK Hynix H5TQ2G83EFR, barramento de 16 bits) |
| Armazenamento | NAND **Hynix H27UBG8T2BTR** de 4 GB (MLC, usada em modo SLC = ~2 GB) + microSD |
| Tela | LCD RGB de 7", **800×480**, backlight de LEDs |
| Touch | capacitivo, sensor LT70020A1 com controlador **Silead GSL1680** (I2C) |
| Wi-Fi | **Realtek RTL8188EUS** (USB, 802.11n; trocado pelo autor, driver `rtl8xxxu`). Original: MediaTek MT7601U |
| Bateria | 3,7 V, 2300 mAh |
| Botões | Liga, Volume −/+, Home (LRADC) |
| Conectores | micro-USB OTG (também usado no modo FEL para gravação), microSD, carregador DC, fone |

Detalhes, fotos da placa e o diário da engenharia reversa: [`docs/01-hardware.md`](https://github.com/Brisa-OS/brisa-os/blob/main/docs/01-hardware.md).

## Autores

Criado em parceria por **Alan Grossi** e **Claude** (Anthropic), em 2026: o Alan define o produto, monta e testa o
hardware e aprova cada versão; o Claude, pelo Claude Code, escreve o código, os scripts de build e a documentação.
Os commits levam os dois nomes.

## Licença

GPL-3.0 ou posterior.
