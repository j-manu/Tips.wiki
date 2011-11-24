`.s@\(\d\+\)@\=(submatch(1) + 17)@`

Search for numbers and replace them with results of expressions involving them. submatch(1) is \1 (groups in regexes)