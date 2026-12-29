# Por que OXP

[English](../../docs/why-oxp.md) · [Español](../es/why-oxp.md) · [Français](../fr/why-oxp.md) · [Italiano](../it/why-oxp.md) · [Deutsch](../de/why-oxp.md) · **Português (Brasil)** · [简体中文](../zh-CN/why-oxp.md) · [Русский](../ru/why-oxp.md)

> Tradução do [original em inglês](../../docs/why-oxp.md). Em caso de diferença, prevalece a versão em inglês.

## O problema

O NUP descreve um jogo como `exefs` mais `romfs`. Isso é simples e tem funcionado bem para carregar jogos, mas deixa de fora parte do que o console usa:

1. **O logo de inicialização se perde.** O NUP não tem um lugar definido para `NintendoLogo.png` e `StartupMovie.gif`. Quem reconstrói o jogo a partir do arquivo fica sem essa animação.
2. **A assinatura do código não é guardada.** Para colocar o jogo no menu HOME depois, uma ferramenta precisa pegar emprestada a assinatura de outro jogo instalado, o "doador", e nem todo doador serve para todo jogo.
3. **As Switch 2 Editions não cabem.** Elas têm dois programas, mas um NUP contém um único jogo base. O KaiDump guarda apenas a versão de Switch 1, e outros dumps colocam o segundo programa em uma pasta por convenção.
4. **A especificação tem lacunas.** As atualizações são ambíguas, e a numeração dos metadados difere entre o documento e a ferramenta de referência.

O NUP poderia ter sido ampliado, mas os arquivos existentes não contêm os dados que faltam: seria preciso refazer os dumps dos jogos de qualquer forma. Por isso o OXP é um formato novo.

## A ideia

**Descrever o jogo como o console faz**, em camadas:

```text
pacote → programas → seções → blocos
```

Cada parte real do jogo tem seu próprio tipo de seção. Se outra for necessária no futuro, adiciona-se um novo tipo sem mudar o restante.

## OXP comparado com NUP

A coluna do NUP descreve os arquivos que o KaiDump escreve e o SeedSwap lê.

### O que é preservado

| | NUP | OXP |
| :--- | :--- | :--- |
| Código, dados e `control.nacp` | Sim | Sim |
| Títulos e ícones em todos os idiomas | Sim | Sim |
| DLC no mesmo arquivo | Sim | Sim |
| Logo de inicialização | Sem lugar definido | Seção Logo |
| Manual e informações legais | Sem lugar definido | Seções Manual e Legal |
| Assinatura do código | Não é guardada | Seção Signature, junto com seu `main.npdm` |
| Por que algo está faltando | Não é registrado | A assinatura declara seu estado e o motivo |
| Os dois programas de uma Switch 2 Edition | Por convenção de pastas, se estiverem presentes | Programas A e B, atribuídos por índice |

### Integridade

| | NUP | OXP |
| :--- | :--- | :--- |
| Dados | Um SHA-256 por arquivo | Um SHA-256 por bloco, mais um por seção |
| Tabelas | SHA-256 da tabela de arquivos | SHA-256 de cada tabela principal e do próprio cabeçalho |
| Um byte danificado em um arquivo de 5 GiB | O arquivo inteiro fica sob suspeita | Apenas um bloco; o KaiDump usa blocos de 256 KiB |
| Índice danificado | Sem segunda cópia | Uma cópia no final do arquivo |
| Recuperação parcial | Não definida | Modo de salvamento, que informa os arquivos afetados |

### Tamanho e acesso

| | NUP | OXP |
| :--- | :--- | :--- |
| Compressão | Opcional, por arquivo: zstd ou LZ4. O KaiDump escreve sem compressão | zstd em blocos. O KaiDump sempre comprime os arquivos do jogo |
| Muitos arquivos pequenos | Cada um é comprimido separadamente | Arquivos vizinhos compartilham um bloco, então são comprimidos juntos |
| Ler parte de um arquivo zstd | Descomprimir desde o início do arquivo | Descomprimir apenas os blocos necessários |
| Dados repetidos | Os dados são localizados por arquivo | Blocos idênticos podem ser guardados uma única vez, até entre programas e DLC |

### Consistência entre ferramentas

| | NUP | OXP |
| :--- | :--- | :--- |
| Ordem dos arquivos | A critério de cada ferramenta | Fixa: ordenados por caminho |
| Identificar o mesmo jogo | O KaiDump deriva um ID do Title ID, da versão e do tipo, não do conteúdo | Uma identidade calculada a partir do conteúdo |
| Saber se um arquivo é válido | Depende de cada leitor | Uma ordem de verificação fixa, casos de teste e um [verificador](https://github.com/OunceGang/oxp-verify) |

### Onde o NUP ainda está à frente

- **Suporte.** Já existem ferramentas que carregam arquivos `.nup`. Até onde sabemos, nenhuma carrega arquivos `.oxp` ainda.
- **Simplicidade.** Uma árvore de arquivos é mais fácil de implementar do que seções e blocos.
- **LZ4.** Ele costuma descomprimir mais rápido que o zstd, ao custo de arquivos maiores.
- **Pastas vazias.** O NUP pode representá-las; o OXP não as mantém.

Se você só quer jogar hoje, o NUP é a escolha prática. O OXP foi pensado para preservar o jogo completo e ser uma base melhor para ferramentas futuras.

## Decisões de projeto

### Um único arquivo, com acesso direto

Tudo fica em um único `.oxp`, mas não é preciso descomprimir tudo para ler uma parte. Cada seção é dividida em blocos independentes de 16 KiB a 8 MiB, e sua tabela diz onde cada um está.

### Compressão zstd

Descomprime rápido e está disponível em muitas linguagens. A economia depende do jogo, porque muitos já trazem dados comprimidos: o primeiro dump real encolheu cerca de 8,5%.

Há um único método de compressão de propósito. Cada método adicional é mais uma coisa que todos os leitores precisam suportar.

### SHA-256 em todos os níveis

O cabeçalho protege as tabelas principais, cada tabela de blocos guarda o hash de seus blocos, e cada seção tem o seu. Isso mostra **o que** está danificado, e não apenas que algo falhou. O SHA-256 foi escolhido porque as ferramentas existentes já o usam.

### Hash antes de descomprimir

O hash de cada bloco é calculado sobre os bytes guardados. O leitor descarta um bloco danificado antes de passá-lo ao descompressor.

### Pode ser escrito em uma única passagem

O console tem pouca memória e os jogos ocupam muitos gigabytes. O número de blocos é conhecido de antemão, então quem escreve reserva espaço para as tabelas, escreve os dados e preenche as tabelas no final.

### Tabelas antes dos dados

Um leitor pode ver como o pacote está organizado lendo apenas o início do arquivo. Há uma cópia do índice de seções no final, caso o primeiro esteja danificado.

### Programas A e B por índice

Em uma Switch 2 Edition, A é o programa de índice 0 e B o de índice 1, segundo os metadados do jogo. Isso não é deduzido pelo nome nem pelo conteúdo. Espera-se que sejam os programas de Switch 1 e Switch 2, mas isso ainda precisa ser confirmado com um dump real.

### Os idiomas são abertos

É guardado o nome que o próprio jogo usa. Um novo idioma pode ser incluído mesmo que nenhuma ferramenta o conheça.

### A assinatura declara seu estado

O pacote informa se a assinatura está verificada, presente mas não verificada, ou indisponível, e neste último caso por quê. Uma assinatura ausente nunca passa despercebida.

### A mesma identidade entre ferramentas

Duas pessoas que fazem o dump da mesma versão do mesmo jogo devem obter a mesma identidade, mesmo que usem outro nível de compressão ou não tenham conseguido ler o logo. Para isso:

- os arquivos são sempre guardados em ordem de caminho;
- a identidade usa apenas o tipo, o Title ID, a versão, o código, os dados e o controle de cada programa.

## Limites

- Um `.oxp` válido está íntegro, mas isso **não garante que o jogo vá iniciar**. É preciso uma ferramenta que o carregue.
- O OXP reconstrói os arquivos do jogo, não uma cópia byte a byte da partição original.
- Um `.nup` não pode ser convertido diretamente. Ele pode ser extraído e empacotado de novo, mas os dados que nunca guardou continuarão faltando.
