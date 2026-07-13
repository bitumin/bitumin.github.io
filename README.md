## Readme

#### Serve project

```
$ jekyll serve
```

#### Build project

```
$ jekyll build
```

## Serie "Machine learning desde cero" — hoja de ruta

Publicados:

- [x] **I — Regresión lineal unidimensional** (mínimos cuadrados, forma cerrada)
- [x] **II — Regresión lineal multidimensional** (forma matricial, ecuaciones normales)
- [x] **III — Clasificación lineal y regresión logística** (sigmoide, entropía cruzada, descenso de gradiente, fuerza bruta/complejidad)

Línea principal (pendientes):

- [ ] **IV — Clasificación multiclase: softmax.** Softmax, entropía cruzada categórica, one-hot; el gradiente vuelve a salir `Xᵀ(P − Y)`. Viz: fronteras de 3 clases. *(recoge el cierre de III)*
- [ ] **V — Sobreajuste y regularización.** Bias-variance, L2 (Ridge)/L1 (Lasso), término `+ λ‖w‖²` (¡conecta con la regularización de Tikhonov del post I!). Experimento: train vs test con polinomios de grado creciente. *(paga el gancho "3 vs 4 errores")*
- [ ] **VI — Modelos no lineales: features polinómicas, kernel trick y SVM.** Mapear a un espacio donde el problema sí es lineal; margen máximo (reaparece la geometría de distancia perpendicular y `‖w‖`); hinge loss vs cross-entropy. *(paga el gancho "¿y si usamos una curva?")*
- [ ] **VII — Redes neuronales y backpropagation.** ⭐ Apilar capas lineales + sigmoide; backprop = regla de la cadena a gran escala; XOR. *(el clímax que III promete)*

Interludios (intercalar donde encajen):

- [ ] **VIII — Cómo entrenar de verdad: SGD, minibatch, momentum, learning rate, normalización.**
- [ ] **IX — Evaluación de modelos.** Train/test/validación cruzada, matriz de confusión, precision/recall, ROC/AUC, y el R² pendiente del post II.

Ramas para más adelante:

- [ ] **Árboles de decisión y ensembles** (random forests, gradient boosting) — modelo no lineal y no basado en gradiente.
- [ ] **Aprendizaje no supervisado** — k-means y PCA.

Camino hasta transformers (segunda mitad de la serie):

- [ ] **X — Embeddings**: representar tokens/palabras como vectores.
- [ ] **XI — Modelos de secuencia**: RNN / LSTM y sus límites (motivan la atención).
- [ ] **XII — Mecanismo de atención**: query-key-value, self-attention (= softmax [IV] sobre productos punto [III]).
- [ ] **XIII — El Transformer completo**: multi-head, positional encoding, residual + layer norm → base de los LLMs.

Orden recomendado: IV → V → VI → VII, con VIII y IX como interludios cortos. Transformers ≈ XII–XIII (requieren antes redes neuronales, embeddings y atención).
