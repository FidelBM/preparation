# Transformation decisions

## Split
- Train/Val: 80/20 con semilla 42 para reproducibilidad.

## Normalización
- mean=[0.4914, 0.4822, 0.4465], std=[0.247, 0.2435, 0.2616] a nivel canal (RGB).

## Almacenamiento
- Tensores normalizados en `.pt` bajo data/transformed/[split]/[class]/index.pt
