# libasm

Funzioni della libreria C riscritte in Assembly x86-64 per Linux, con sintassi Intel e NASM. Progetto della 42 Firenze.

## Funzioni

| Funzione | Descrizione |
| --- | --- |
| `ft_strlen` | lunghezza di una stringa |
| `ft_strcpy` | copia di una stringa |
| `ft_strcmp` | confronto tra due stringhe |
| `ft_strdup` | copia in nuova memoria, allocata con `malloc` |
| `ft_read` | system call `read` |
| `ft_write` | system call `write` |

### Bonus (in corso)

| Funzione | Stato |
| --- | --- |
| `ft_atoi_base` | scritta |
| `ft_list_push_front` | scritta |
| `ft_list_sort` | scritta |
| `ft_list_size` | da correggere |
| `ft_list_remove_if` | da completare |

## Cosa c'è sotto

- **Calling convention System V AMD64:** gli argomenti arrivano in `rdi`, `rsi`, `rdx` e `rcx`, il risultato torna in `rax`.
- **Allineamento dello stack:** prima di chiamare una funzione C, `rsp` deve essere multiplo di 16.
- **System call dirette:** `ft_read` e `ft_write` usano l'istruzione `syscall`. Se il kernel restituisce un valore negativo, il codice di errore viene salvato in `errno` tramite `__errno_location` e la funzione restituisce `-1`, come nella libc.
- **Codice indipendente dalla posizione:** le funzioni esterne sono chiamate tramite PLT (`wrt ..plt`).

## Compilazione

Richiede Linux x86-64, `make`, `nasm` e un compilatore C.

```bash
make
```

Produce la libreria statica `libasm.a`.

## Test

```bash
make test
./tester
```

I test sono in `test_mandatory/`, uno per funzione.

## Struttura

```text
src/mandatory/    funzioni principali
src/bonus/        atoi_base e liste concatenate
test_mandatory/   test delle funzioni principali
test_bonus/       test del bonus, con versioni in C per il confronto
```
