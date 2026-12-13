# `%<>%` can't start a functional sequence (#200)

    Code
      . %<>% head
    Condition
      Error:
      ! Can't use `%<>%` in a functional sequence.
    Code
      . %>% head %<>% tail
    Condition
      Error:
      ! Can't use `%<>%` in a functional sequence.

