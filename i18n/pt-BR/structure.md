# Por dentro de um arquivo OXP

[English](../../docs/structure.md) · [Español](../es/structure.md) · [Français](../fr/structure.md) · [Italiano](../it/structure.md) · [Deutsch](../de/structure.md) · **Português (Brasil)** · [简体中文](../zh-CN/structure.md) · [Русский](../ru/structure.md)

> Tradução do [original em inglês](../../docs/structure.md). Em caso de diferença, prevalece a versão em inglês.

Este documento é uma introdução. Se algo for diferente da [especificação](../../SPEC.md), vale a especificação.

Todos os números são little-endian, e cada região começa em um múltiplo de 16 bytes.

## As regiões

| Ordem | Região | Conteúdo |
| :--- | :--- | :--- |
| 1 | Cabeçalho | 228 bytes: número mágico `OXP\0`, versão, posição e hash das tabelas |
| 2 | Tabela de programas | 48 bytes por programa |
| 3 | Tabela de idiomas | Um valor e um nome por idioma |
| 4 | Índice de seções | 112 bytes por seção |
| 5 | Tabelas de blocos | 48 bytes por bloco |
| 6 | Dados | Os blocos |
| 7 | Cópia do índice | Idêntica à região 4 |

## Programas

| Tipo | Significado |
| :--- | :--- |
| `0x01` | Jogo base |
| `0x02` | Atualização empacotada separadamente |
| `0x03` | DLC |
| `0x04` | Programa A de uma Switch 2 Edition (índice 0) |
| `0x05` | Programa B de uma Switch 2 Edition (índice 1) |

Um pacote contém um jogo base, um par A/B, ou apenas atualizações e DLC. Nos dois primeiros casos, também pode conter atualizações e DLC.

Se a atualização já estiver mesclada ao jogo, o pacote contém um único programa base com a versão da atualização.

## Seções

| Tipo | Nome | Conteúdo |
| :--- | :--- | :--- |
| `0x0001` | Code | Arquivos do ExeFS |
| `0x0002` | Data | Arquivos do RomFS |
| `0x0003` | Control | `control.nacp` |
| `0x0004` | Logo | Logo e animação de inicialização |
| `0x0005` | Manual | Manual digital |
| `0x0006` | Legal | Informações legais |
| `0x0009` | Signature | `FsCodeInfo` seguido de `main.npdm` |
| `0x000A` | Signature state | Estado da assinatura e motivo |
| `0x000B` | Language | Título, editora e ícone de um idioma |
| `0x0010` | Reference | Aponta para outra seção |

O que cada programa contém:

| | Base, A e B | Atualização | DLC |
| :--- | :--- | :--- | :--- |
| Code e Control | Obrigatórias | Opcionais | Não |
| Data | Opcional | Opcional | Seu conteúdo |
| Signature state | Obrigatória | Se tiver Code | Não |
| Signature | Se houver assinatura | Se houver assinatura | Não |

## Arquivos dentro de uma seção

Code, Data, Logo, Manual e Legal guardam um pequeno sistema de arquivos:

```text
número de arquivos
uma entrada de 24 bytes por arquivo     nome, posição e tamanho
todos os nomes, um após o outro
todos os dados, um após o outro
```

Os arquivos são ordenados por caminho, byte a byte, sem lacunas. Diretórios vazios não são preservados.

## Blocos

O conteúdo de cada seção é cortado em blocos do mesmo tamanho; o último pode ser menor. Cada bloco é comprimido separadamente, e sua entrada na tabela guarda a posição, o tamanho e o SHA-256.

Se dois blocos forem idênticos, quem escreve pode guardar apenas um e apontar as duas entradas para ele. Por isso, um leitor deve sempre usar a tabela de blocos e nunca supor que uma seção é um trecho contínuo.

**Exemplo.** Com blocos de 256 KiB, para ler o byte 1.000.000 de uma seção:

1. O bloco é `1000000 / 262144`, ou seja, o bloco 3 (contando a partir de 0).
2. Leia a entrada 3 da tabela dele e carregue esses bytes.
3. Verifique o SHA-256 e descomprima.
4. O byte desejado é o byte `1000000 - 3 × 262144 = 213568` do bloco.

## Cadeia de confiança

```text
hash do cabeçalho
├── hash da tabela de programas
├── hash da tabela de idiomas
└── hash do índice de seções
    └── hash de cada seção, descomprimida

tabela de blocos
└── hash de cada bloco, como está guardado
```

As tabelas de blocos não têm hash próprio. Um erro em uma delas é detectado porque o bloco não corresponde ao seu hash, ou a seção não corresponde ao dela. Os campos reservados são a exceção: uma mudança neles não afeta o conteúdo e não causa rejeição.

Esses hashes detectam danos, não falsificação: quem modifica um pacote pode recalculá-los.
