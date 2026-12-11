# self-replicating-program

The code only copies itself to files inside the folder defined in `var pAlvo`

## Running

**Windows**

```console
  java .\SelfReplProg.java $(cat .\SelfReplProg.java -Raw)
```

**Linux**

```console
  java SelfReplProg.java "$(cat < SelfReplProg.java)"
```

inspired by [this video](https://www.youtube.com/watch?v=2Ra1CCG8Guo)
