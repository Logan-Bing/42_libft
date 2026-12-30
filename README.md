*This project has been created as part of the 42 curriculum by llugez*

# libft

My own C library: a reimplementation of common libc functions, plus string, output and linked list helpers. It is the base I reuse in my other 42 C projects.

## Contents

- **Characters**: `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower`
- **Memory**: `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc`
- **Strings**: `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup`, `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_strmapi`, `ft_striteri`
- **Conversions**: `ft_atoi`, `ft_itoa`
- **Output**: `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`, and [`ft_printf`](https://github.com/Logan-Bing/42_ft_printf)
- **Linked lists (bonus)**: `ft_lstnew`, `ft_lstadd_front`, `ft_lstadd_back`, `ft_lstsize`, `ft_lstlast`, `ft_lstdelone`, `ft_lstclear`, `ft_lstiter`, `ft_lstmap`

## Build

`libft.h` includes `<bsd/string.h>`, so on Linux you need the libbsd headers (`libbsd-dev` on Debian/Ubuntu).

```bash
make        # builds libft.a
make bonus  # adds the linked list functions to libft.a
```

## Usage

```c
#include "libft.h"
```

```bash
cc main.c -I. -L. -lft
```
