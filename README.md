# Desafio VisionX

O enunciado está em `desafio.bin`, embaralhado com XOR.

Complete o programa abaixo (em qualquer linguagem) para gerar o `desafio.pdf`:

```python
with open("desafio.bin", "rb") as f:
    dados = f.read()

resultado = bytes(b ^ 88 for b in dados)

# TODO: salvar `resultado` em um arquivo chamado "desafio.pdf"
```

Se abrir como PDF normal, deu certo.
