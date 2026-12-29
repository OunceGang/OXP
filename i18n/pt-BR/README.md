# OXP: Ounce eXtended Package

[English](../../README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Italiano](../it/README.md) · [Deutsch](../de/README.md) · **Português (Brasil)** · [简体中文](../zh-CN/README.md) · [Русский](../ru/README.md)

> Tradução do [original em inglês](../../README.md). Em caso de diferença, prevalece a versão em inglês.

OXP é um formato de arquivo que guarda o dump completo de um jogo de Switch ou Switch 2 em **um único arquivo `.oxp`**: jogo, DLC, idiomas, logo, manual e assinatura. Os dados são comprimidos e cada parte pode ser verificada.

Ele substitui o NUP. Os primeiros rascunhos se chamavam NEP.

> **Status: rascunho 0.6.** O formato ainda pode mudar sem manter a compatibilidade.

## Por que ele existe

O NUP descreve um jogo como duas pastas, `exefs` e `romfs`, mas o console trabalha com mais do que isso. O OXP descreve um jogo como o console faz:

| | NUP | OXP |
| :--- | :--- | :--- |
| Logo de inicialização | Sem lugar definido | Seção própria |
| Manual e informações legais | Sem lugar definido | Seções próprias |
| Assinatura do código | Não é guardada | Guardada junto com `main.npdm`, com seu estado declarado |
| Switch 2 Edition | Um jogo base por arquivo | Os dois programas, A e B |
| Detecção de danos | Por arquivo | Por bloco, para saber exatamente o que foi afetado |
| Compressão | Por arquivo e opcional; o KaiDump não a usa | zstd, em blocos que podem ser lidos separadamente |
| Dados repetidos | Localizados por arquivo | Blocos idênticos podem ser guardados uma única vez |
| Índice danificado | Sem segunda cópia | Uma cópia no final do arquivo |
| Mesmo jogo, ferramentas diferentes | A ordem dos arquivos depende de cada ferramenta | Ordem fixa e identidade baseada no conteúdo |

O NUP ainda está à frente em um ponto importante: já existem ferramentas que o carregam. A comparação completa, incluindo onde o NUP é melhor, está em [Por que OXP](why-oxp.md).

## O que há dentro de um `.oxp`

```text
Cabeçalho
Tabela de programas       jogo, atualização, DLC ou par A/B
Tabela de idiomas
Índice de seções          Code, Data, Control, Logo, Manual, Legal, assinatura, idiomas
Tabelas de blocos         posição, tamanho e SHA-256 de cada bloco
Dados                     blocos zstd independentes
Cópia do índice           para recuperação se o primeiro estiver danificado
```

## Verificar um arquivo

O verificador tem seu próprio repositório, [oxp-verify](https://github.com/OunceGang/oxp-verify), vinculado aqui em `tools/`. É necessário o Node 22.15 ou posterior; não há outras dependências.

```bash
git clone --recurse-submodules https://github.com/OunceGang/OXP.git
cd OXP
node tools/oxp-verify/oxp-verify.mjs game.oxp
```

Se você já clonou este repositório e `tools/oxp-verify` está vazia, execute `git submodule update --init`.

Ele termina com `VALID` (válido) ou `INVALID` (inválido) e, se houver danos, lista os arquivos afetados.

## Documentação

| Documento | Para que serve |
| :--- | :--- |
| [Por que OXP](why-oxp.md) | Motivos, comparação com o NUP, decisões de projeto e limites |
| [Por dentro de um arquivo OXP](structure.md) | Um passeio pelo formato, sem ler a especificação inteira |
| [Implementar OXP](implementing.md) | Um guia para escrever ou ler arquivos `.oxp` |
| [Especificação](../../SPEC.md) (em inglês) | A referência normativa, byte a byte |
| [Registro de alterações](../../CHANGELOG.md) (em inglês) | Histórico de versões |
| [Como contribuir](../../CONTRIBUTING.md) (em inglês) | Propor mudanças, testes e dumps |
| [oxp-verify](https://github.com/OunceGang/oxp-verify) (em inglês) | O verificador: uso, resultados e o que ele não verifica |

## Suporte das ferramentas

| Ferramenta | Escreve OXP | Lê OXP |
| :--- | :--- | :--- |
| KaiDump (versão em desenvolvimento) | Sim | Não |
| [oxp-verify](https://github.com/OunceGang/oxp-verify) | Não | Sim, apenas para verificar |

Um dump real de um jogo de Switch 2 (75.238 arquivos de dados) ocupa 7,83 GiB, contra cerca de 8,56 GiB sem compressão, e passa em todas as verificações. Ele foi feito antes da mudança de nome do formato e depois convertido para OXP, o que altera apenas o cabeçalho.

## O que o OXP não faz

- Não é um formato de instalação: o console não consegue abrir um `.oxp` diretamente.
- Não guarda tickets, certificados de cartucho nem chaves do console.

Este repositório contém apenas documentação e um link para o verificador. Ele não inclui jogos, chaves nem firmware, e eles não são aceitos aqui.

## Licença

OXP é uma especificação pública e livre. Tudo neste repositório, incluindo a especificação e os guias, está sob a [licença MIT](../../LICENSE): qualquer pessoa pode usar, implementar, modificar e compartilhar, para qualquer finalidade.

Use o nome OXP e a extensão `.oxp` apenas para arquivos e ferramentas que sigam a [especificação](../../SPEC.md). Se você mudar o formato de maneira incompatível, dê a ele outro nome e outro número mágico, para que ninguém confunda um com o outro. Isto é um pedido, não uma condição adicional da licença.
