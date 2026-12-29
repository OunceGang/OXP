# Implementar OXP

[English](../../docs/implementing.md) · [Español](../es/implementing.md) · [Français](../fr/implementing.md) · [Italiano](../it/implementing.md) · [Deutsch](../de/implementing.md) · **Português (Brasil)** · [简体中文](../zh-CN/implementing.md) · [Русский](../ru/implementing.md)

> Tradução do [original em inglês](../../docs/implementing.md). Em caso de diferença, prevalece a versão em inglês.

Um guia prático. A referência normativa é [SPEC.md](../../SPEC.md); a seção correspondente aparece entre parênteses.

## Escrita

1. **Reúna os programas.** O jogo base vem primeiro. Em uma Switch 2 Edition, vem primeiro A e depois B, segundo o índice de programa nos metadados (4.1.1).
2. **Prepare as seções.** Ordene os arquivos pelo caminho UTF-8 completo, comparando bytes sem sinal (8.2).
3. **Calcule as posições.** Número de blocos = tamanho ÷ tamanho do bloco, arredondado para cima (12.2).
4. **Reserve** o cabeçalho e as tabelas com zeros, para que um arquivo inacabado nunca pareça válido.
5. **Escreva os dados.** Comprima cada bloco como um frame zstd independente, calcule o SHA-256 dos bytes guardados e preencha sua entrada. Ao mesmo tempo, calcule o hash da seção sem compressão.
6. **Escreva a cópia do índice** no final, com os tamanhos e hashes definitivos.
7. **Volte ao início** e escreva as tabelas e o cabeçalho. O hash dele é calculado por último, com o próprio campo zerado (6).

### Erros fáceis de cometer

- Ordenar por pasta em vez de pelo caminho completo. `a-b` vem antes de `a/b`, porque `-` é menor que `/`.
- Dar um offset diferente de zero a um arquivo vazio.
- Declarar a assinatura como `0x00` sem tê-la verificado. Se ela só foi copiada, o estado é `0x02` (8.1).
- Adicionar Code, Control ou uma assinatura a um DLC.
- Usar o código de idioma do console como valor bruto. Ele é a posição na tabela de títulos do `control.nacp` (9.1).
- Esquecer que o FAT32 não permite arquivos com mais de 4 GiB.

## Leitura

Siga esta ordem e pare na primeira falha das etapas 1 a 5 (10):

1. Número mágico e versão. Enquanto a versão principal for 0, rejeite as versões secundárias que você não suporta.
2. Hash do cabeçalho.
3. Limites e sobreposições. Verifique cada offset **antes** de alocar memória.
4. Hashes das tabelas. Se o índice falhar, tente a cópia do final.
5. Referências. Rejeite as quebradas, os ciclos e as cadeias com mais de 8.
6. Hash de cada bloco, antes de descomprimi-lo.
7. Hash de cada seção.

### Segurança

Trate o arquivo como dados não confiáveis:

- Limite a saída do zstd ao tamanho esperado do bloco, e sua janela a 8 MiB.
- Rejeite caminhos que comecem com `/` ou contenham um componente `..`. No Windows, verifique também barras invertidas e letras de unidade.
- Use inteiros de 64 bits e cuidado com o estouro nas somas.

### Modo de salvamento

É opcional e vem desativado por padrão. Ele substitui os blocos danificados por zeros e informa os arquivos afetados. Nunca os apresente como íntegros (12.5).

## Verificar a assinatura

1. Em `main.npdm`, leia o offset do bloco ACID, em `0x78`.
2. Se o número mágico `ACID` estiver em `0x200` dentro desse bloco, a chave é RSA-2048. Se estiver em `0x300`, é RSA-3072.
3. O módulo da chave fica logo antes do número mágico, em big-endian. O expoente é 65537.
4. Verifique a assinatura no início de `FsCodeInfo` com RSA-PSS e SHA-256 sobre o hash guardado em `0x180`. **Esse valor já é o hash**: não calcule o hash dele de novo.

Isso foi verificado com um jogo real de Switch 2 (RSA-3072, salt de 32 bytes). O RSA-2048 ainda precisa ser testado com dados reais.

## Testar sua implementação

- Verifique os arquivos que você gera com o [oxp-verify](https://github.com/OunceGang/oxp-verify).
- Cubra os casos T1 a T11 (16).
- Empacote o mesmo conteúdo com dois níveis de compressão: a identidade deve ser a mesma (22).
