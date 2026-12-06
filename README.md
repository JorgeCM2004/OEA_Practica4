# OEA - Práctica 4: Ataque adversario a una red neuronal

Práctica 4 de Optimización Exacta y Aproximada (Máster, UPM).

- `OEA_Practica4.ipynb`: enunciado y solución, ejecutado con salidas.
- El notebook descarga el dataset Fashion-MNIST (`fashion_mnist_images/`) y la imagen de prueba (`data/pants.png`); ambos, como el modelo entrenado (`fashion_mnist.model`), quedan fuera de git.
- `data/t_shirt.jpg`: foto de una camiseta generada con IA, usada en el último ataque.

## Entorno

Entorno gestionado con [uv](https://docs.astral.sh/uv/):

```bash
uv sync
uv run --with nbconvert jupyter nbconvert --to notebook --execute --inplace OEA_Practica4.ipynb
```

O abrir el notebook en VS Code / Jupyter con el kernel de `.venv`.
