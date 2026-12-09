# HackTheBox — SpookyPass (Challenge)

**Categoria:** Reversing · **Dificuldade:** Very Easy · **Plataforma:** HackTheBox (Challenges)

Desafio de reversing "de aquecimento": o flag não está em texto puro, mas a **senha** que o
destrava está — e o nome do flag já entrega a moral (`un0bfu5c4t3d_5tr1ng5`).

## Análise

O arquivo é um ELF 64-bit **não-stripped** que pede uma senha:

```
$ file pass
pass: ELF 64-bit LSB pie executable, x86-64, ... not stripped
```

`strings` já revela a senha em claro:

```
$ strings pass | grep -iE "pass|secret"
Before we let you in, you'll need to give us the password:
s3cr3t_p455_f0r_gh05t5_4nd_gh0ul5
```

Rodando o binário com essa senha (num ambiente descartável), ele imprime o flag:

```
$ echo 's3cr3t_p455_f0r_gh05t5_4nd_gh0ul5' | ./pass
Welcome inside!
HTB{...redigido...}
```

## Correção (defesa)

- **Nunca** embutir segredos (senhas, chaves, flags) em claro num binário — `strings` acha
  na hora.
- Para validar senha, comparar **hash** em vez da string literal; e lembrar que qualquer
  segredo no cliente é quebrável — validação sensível fica no **servidor**.

Moral: o próprio nome do flag — "unobfuscated strings" — é a lição. 🎃
