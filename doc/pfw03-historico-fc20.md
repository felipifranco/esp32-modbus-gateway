# PFW03-T12: historico FC20 para ultimos 30 dias (medias, min e max)

Este guia consolida a leitura de historico do PFW03-T12 via Modbus `FC20 (0x14 - Read File Record)` para coletar:

- Item `1` (informacoes de horario / timestamp)
- Itens `2, 3, 4, 5` (L1: V medio, V minimo, V maximo, I media)
- Itens `19, 20, 21, 22` (L2: V medio, V minimo, V maximo, I media)
- Itens `36, 37, 38, 39` (L3: V medio, V minimo, V maximo, I media)

Baseado no manual WEG PFW03-T12/T24 (Documento `10006647131`, revisao 01, 05/2024), secao `4.5.3 Registros de Arquivo (Historico)` e Tabela `4.10`.

## Resumo rapido

- Cada arquivo historico tem `68 itens`.
- Cada item e `32 bits` (`2 registradores` de 16 bits).
- Regra de mapeamento: `record = (item - 1) * 2`.
Faixas de arquivo:

- Horario: `1..1920`
- Diario: `5001..5240`
- Mensal: `10001..10036`

Para **ultimos 30 dias**, o modo recomendado e usar **arquivo diario** (`5001..5240`), pois ja traz medias/min/max do dia e reduz muito o volume de consulta.

## Enderecos para descobrir o ultimo arquivo (PFW03-T12)

Ler via `FC03` (`count = 2`, valor 32 bits):

- `984`: ultimo arquivo **horario**
- `986`: ultimo arquivo **diario**
- `988`: ultimo arquivo **mensal**

Observacao importante: em campo, pode ocorrer retorno como indice curto (`1..240` para diario, `1..36` para mensal). Em outros cenarios, pode vir o numero completo do arquivo (`5001..5240`, `10001..10036`).
Para robustez, normalize antes de consultar:

- Diario: se `1..240`, usar `5000 + valor`; se `5001..5240`, usar o proprio valor.
- Mensal: se `1..36`, usar `10000 + valor`; se `10001..10036`, usar o proprio valor.

## Mapeamento dos itens solicitados

`record = (item - 1) * 2`

- Item `1`  -> record `0`  (timestamp)
- Item `2`  -> record `2`  (L1 V medio)
- Item `3`  -> record `4`  (L1 V minimo)
- Item `4`  -> record `6`  (L1 V maximo)
- Item `5`  -> record `8`  (L1 I media)
- Item `19` -> record `36` (L2 V medio)
- Item `20` -> record `38` (L2 V minimo)
- Item `21` -> record `40` (L2 V maximo)
- Item `22` -> record `42` (L2 I media)
- Item `36` -> record `70` (L3 V medio)
- Item `37` -> record `72` (L3 V minimo)
- Item `38` -> record `74` (L3 V maximo)
- Item `39` -> record `76` (L3 I media)

## Leitura eficiente por arquivo (3 blocos)

Para cada `file` (diario, horario ou mensal), ler em 3 blocos contiguos:

- Bloco A (itens `1..5`): `record 0`, `length 10`
- Bloco B (itens `19..22`): `record 36`, `length 8`
- Bloco C (itens `36..39`): `record 70`, `length 8`

Exemplo de PDU FC20 (Modbus TCP, sem CRC RTU):

```text
TT TT 00 00 00 0A 01 14 07 06 FF FF RR RR LL LL
```

- `FF FF`: file number
- `RR RR`: record number
- `LL LL`: record length (em registradores de 16 bits)

Para os 3 blocos:

- A: `RR RR = 00 00`, `LL LL = 00 0A`
- B: `RR RR = 00 24`, `LL LL = 00 08`
- C: `RR RR = 00 46`, `LL LL = 00 08`

## Como montar os ultimos 30 dias

### Opcao recomendada: arquivo diario

1. Ler ultimo arquivo diario no endereco `986` (32 bits).
2. Gerar 30 arquivos em ordem decrescente, com wrap circular em `5001..5240`.
3. Para cada arquivo, executar os 3 blocos FC20 (A, B e C).
4. Converter `item 1` como inteiro 32 bits (timestamp Unix) e os demais como `float32` IEEE754 (big-endian por registrador alto/baixo).

Formula de wrap (diario):

```text
file = 5001 + ((ultimo_file - 5001 - offset + 240) % 240)
```

`offset = 0..29` (0 = mais recente).

### Opcao alternativa: arquivo horario

Se for necessario reconstruir estatisticas por dia no software:

- faixa `1..1920`
- 30 dias = `720` arquivos horarios
- mesma tecnica de blocos A/B/C por arquivo

## Velocidade maxima de consulta (anti-travamento)

No manual, para Modbus RTU:

- Deve haver intervalo minimo de `3,5 caracteres` entre mensagens.
- RS485 configuravel de `2400` a `115200 bps` (padrao de fabrica `38400 bps`).

O manual **nao define explicitamente um "maximo de requisicoes/segundo"** para FC20. Portanto, para evitar travamentos no gateway/dispositivo, usar limite operacional conservador:

- `1 requisicao por vez` (sem pipeline por escravo)
- Intervalo inicial: `200 ms` entre requisicoes FC20
- Timeout por requisicao: `1000 ms`
- Retry: `2` tentativas com backoff de `200 ms`

Com isso:

- 30 dias (diario): `30 arquivos x 3 blocos = 90 requisicoes` (estavel)
- 30 dias (horario): `720 x 3 = 2160 requisicoes` (bem mais pesado)

Se o barramento estiver limpo e estavel, pode-se testar `100 ms`. Se houver timeout/intermitencia, aumentar para `300..500 ms`.

## Observacoes operacionais

- No Modbus TCP, enviar somente MBAP+PDU (sem CRC RTU no frame TCP).
- Se retornar `FF FF FF FF`, geralmente indica dado nao valido/nao preenchido para aquele ponto.
- Para leitura historica de 30 dias, preferir **diario** (5001..5240) em vez de mensal (10001..10036).
