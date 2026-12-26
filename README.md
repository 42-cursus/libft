# libft

> A personal C static library: libc re-implementations, linked lists, `ft_printf` and `get_next_line`.

42 school project (cursus).

## Overview

`make` builds `libft.a`, declared in `header/libft.h`:

- libc-style functions (`ft_strlen`, `ft_memcpy`, `ft_atoi`, `ft_split`, ...)
- linked lists (`t_list`, `ft_lst*`)
- `ft_printf`
- `get_next_line` (`BUFFER_SIZE` defaults to 50)

## Build / Setup

```sh
git clone https://github.com/42-cursus/libft.git
cd libft
```

```sh
make        # build libft.a
make clean  # remove object files
make fclean # also remove libft.a
make re     # rebuild
```

## Usage

```c
#include "libft.h"
```

```sh
cc main.c -Iheader libft.a
```

## Structure

- `header/` — `libft.h`
- `src/libft/`, `src/printf/`, `src/get_next_line/` — sources
- `subjects/` — project subject (EN, FR)

## Team

- croy (maplepy)
- Arthur
