## Tutorial for Verificarlo -- Tchebychev polynomial evaluation

This tutorial demonstrates how to use Verificarlo to study and improve the numerical accuracy of Tchebychev polynomial evaluation. Currently, it is available both in French and in English.

* [Tutorial handout in French (tutorial-verificarlo-fr.pdf)](https://github.com/verificarlo/verificarlo/files/2486331/tutorial-verificarlo-fr.pdf)
* [Tutorial handout in English (tutorial-verificarlo-en.pdf)](https://github.com/verificarlo/verificarlo/files/2486412/tutorial-verificarlo-en.pdf)
* [Tutorial sources (tp-verificarlo-sources.tar.gz)](https://github.com/verificarlo/verificarlo/files/2131134/tp-verificarlo-sources.tar.gz)

### Instructions for hands-out exercices at [ROMEO 29th VI-HPS](https://romeo.univ-reims.fr/VIHPS)

Log into romeologin1.univ-reims.fr with X11 forwarding

```
$ ssh -X romeologin1.univ-reims.fr
```

Retrieve and unpack the tutorial sources,

```
$ wget -qO- https://github.com/verificarlo/verificarlo/files/2131134/tp-verificarlo-sources.tar.gz | tar xzv
tp-verificarlo-sources/
tp-verificarlo-sources/Makefile
tp-verificarlo-sources/tchebychev.c
tp-verificarlo-sources/plot.py
tp-verificarlo-sources/run.sh
```

Allocate one interactive node in the vihps partition to run verificarlo jobs,

```
$ salloc --nodes=1 --partition=short srun --pty bash
```

Load verificarlo module,

```
$ module load verificarlo
```
