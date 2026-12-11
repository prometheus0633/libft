*This project has been created as part of the 42 curriculum by obouchou.*

# libft

My own C standard library, written from scratch. It's the first project of the 42 curriculum, and I reused it in most of the projects that came after (push_swap, pipex, fdf, minishell).

## What's inside

**Libc functions, re-implemented**
`ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_strlen`, `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_strlcpy`, `ft_strlcat`, `ft_toupper`, `ft_tolower`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_memchr`, `ft_memcmp`, `ft_strnstr`, `ft_atoi`, `ft_calloc`, `ft_strdup`

**Extra string and memory helpers**
`ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_itoa`, `ft_strmapi`, `ft_striteri`, `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`

**Linked lists (bonus)**
`ft_lstnew`, `ft_lstadd_front`, `ft_lstadd_back`, `ft_lstsize`, `ft_lstlast`, `ft_lstdelone`, `ft_lstclear`, `ft_lstiter`, `ft_lstmap`

## Build

```bash
make          # builds libft.a
make bonus    # adds the linked-list functions
make clean    # removes object files
make fclean   # removes object files and libft.a
```

## Use it in a project

```c
#include "libft.h"

int main(void)
{
    char **words = ft_split("hello from libft", ' ');
    ft_putendl_fd(words[1], 1);   // prints "from"
    return (0);
}
```

```bash
cc -Wall -Wextra -Werror main.c -L. -lft -o demo
```

## What I learned

- How the standard C functions behave at the edges: overlapping memory in `memmove`, size handling in `strlcpy`/`strlcat`, overflow in `atoi`
- Careful manual memory management: every `malloc` has a matching `free`, including on error paths (`ft_split` frees everything it allocated if one allocation fails)
- Writing Makefiles that only rebuild what changed
