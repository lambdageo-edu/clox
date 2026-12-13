# clox

Interpretador da linguagem Lox em C, com compilação para bytecode e uma máquina virtual de pilha. Segue a parte III do livro [*Crafting Interpreters*](https://craftinginterpreters.com/), de Robert Nystrom, e foi feito como material da disciplina de Compiladores/Interpretadores da UFMA.

## O que cobre

- scanner e compilador de passagem única (Pratt parser) que emite bytecode;
- máquina virtual de pilha com valores, strings e tabela hash própria;
- variáveis globais e locais, `if`, `while`, `for`;
- funções, chamadas, função nativa `clock()`, closures e upvalues.

A coleta de lixo está no começo: `collectGarbage` só marca as raízes da pilha, ainda sem rastrear referências nem liberar memória, e só é chamada com `DEBUG_STRESS_GC` ligado. Também ainda não há classes nem instâncias (os capítulos finais do livro).

## Como compilar e rodar

Requer um compilador C e `make`.

```bash
make
./clox teste.lox
```

Sem argumento, abre um prompt interativo (REPL):

```bash
./clox
```

Os arquivos `teste.lox` (Fibonacci com `clock()`) e `teste1.lox` são exemplos.

## Estrutura

| Arquivo | Papel |
|---|---|
| `scanner` | análise léxica |
| `compiler` | análise sintática e geração de bytecode |
| `chunk` | sequência de bytecode e constantes |
| `vm` | máquina virtual |
| `value`, `object`, `table` | valores, objetos e tabela hash |
| `memory` | alocação de memória e início da coleta de lixo |
| `debug` | desassemblador de bytecode |

Veja também o [jlox](https://github.com/lambdageo-edu/jlox), a versão em Java que percorre a árvore sintática (parte II do livro).

<!-- CONFERIR: o executável clox compilado está versionado no repositório; talvez valha removê-lo e pô-lo no .gitignore. O alvo clean do Makefile apaga "myprog", e não "clox". -->

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE). O código segue o do livro *Crafting Interpreters*, de Robert Nystrom, também MIT; o aviso dele está no `LICENSE`.
