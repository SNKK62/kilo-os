- Use clang not preinstalled version but the one of llvm
```sh
export PATH="/opt/homebrew/opt/llvm/bin:$PATH"
export LDFLAGS="-L/opt/homebrew/opt/llvm/lib"
export CPPFLAGS="-I/opt/homebrew/opt/llvm/include"
```

- To use `llvm-objcopy`
```sh
export PATH="$PATH:$(brew --prefix)/opt/llvm/bin"
which llvm-objcopy
```
