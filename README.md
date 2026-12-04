# Reducción de emisiones de carbono en redes SDN mediante PSO

Trabajo Fin de Grado de **Santiago Rodríguez-Arias Martínez-Berná**, Grado en Ingeniería Informática en Ingeniería del Software, Escuela Politécnica de Cáceres (2026).

**Título:** *Aplicación de optimización por enjambre de partículas para la reducción de las emisiones de carbono en Redes Definidas por Software*

**Tutores:** Jaime Galán Jiménez y José Antonio Gómez de la Hiz

📄 [Memoria completa (PDF)](TFG_GIIIS1760_2026.pdf)

## Descripción

El proyecto busca la configuración de enlaces activos de una red que minimiza las emisiones de CO₂ asociadas a su consumo energético. Para ello combina **enrutamiento consciente de carbono** y **apagado de enlaces**, optimizados con un algoritmo de enjambre de partículas (PSO) binario.

Cada partícula representa qué enlaces están encendidos. Para evaluarla:

1. Se comprueba que la red resultante sea fuertemente conexa.
2. Cada demanda de tráfico, de mayor a menor, se asigna al primero de sus *k* = 15 caminos más cortos que esté activo y tenga capacidad.
3. Se calculan las emisiones a partir del tráfico por nodo, los enlaces encendidos y la intensidad de carbono de cada nodo.

Hay dos estrategias para las soluciones que incumplen las restricciones:

| Estrategia | Opción | Comportamiento |
|---|---|---|
| PSO normal | (por defecto) | La solución se descarta con coste infinito |
| PSO VCH | `--vch` | La solución se penaliza; las demandas sin camino se cuentan como violaciones |

## Resultados

Según la memoria, el algoritmo llega a apagar entre el 30 % y el 50 % de los enlaces y a reducir las emisiones hasta en un 50 %. Los experimentos, las condiciones y las limitaciones se detallan en el [PDF](TFG_GIIIS1760_2026.pdf).

## Topologías

| Red | Valor de `--network` | Nodos | Enlaces dirigidos |
|---|---|---|---|
| Abilene | `Abilene` | 12 | 30 |
| Géant | `Geant` | 22 | 72 |
| Nobel-Germany | `Nobel` | 17 | 52 |
| Germany50 | `Germany` | 50 | 176 |

Cada red tiene cinco matrices de tráfico (TM1 a TM5).

## Instalación

Requiere Python 3.

```bash
git clone https://github.com/Eithax/tfg.git
cd tfg
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Uso

Los comandos deben ejecutarse desde la raíz del repositorio.

```bash
# Prueba rápida
python main.py --network Abilene --tm 1 --iters 20 --particles 50

# Configuración como las de la memoria, con VCH
python main.py --network Abilene --tm all --runs 20 --iters 1200 \
    --particles 200 --c1 1.75 --c2 2.25 --k 100 --threads 6 --vch
```

| Argumento | Por defecto | Descripción |
|---|---|---|
| `--network` | obligatorio | Una o varias redes, separadas por espacios |
| `--tm` | aleatoria | Matriz de tráfico: `1` a `5` o `all` |
| `--runs` | `1` | Ejecuciones por matriz de tráfico |
| `--iters` | `500` | Iteraciones por ejecución |
| `--particles` | `200` | Número de partículas |
| `--c1` | `2.0` | Coeficiente cognitivo |
| `--c2` | `2.0` | Coeficiente social |
| `--w` | `0.7` | Inercia |
| `--k` | `20` | Vecinos de cada partícula (distinto de los *k* caminos) |
| `--vch` | desactivado | Usa la estrategia VCH |
| `--threads` | `1` | Número de procesos en paralelo |
| `--thread-range` | — | Repite con 1 hasta N procesos |
| `--iter-range` | — | Repite desde N hasta `--iters`, en pasos de N |
| `--particle-range` | — | Repite desde `--particles` hasta N, en pasos de `--particles` |
| `--history-step` | `1` | Guarda el coste cada N iteraciones |
| `--history-compress` | desactivado | Omite valores consecutivos repetidos del historial |
| `--history-inf` | `prev` | Tratamiento de valores infinitos: `prev`, `null` o `zero` |

Los scripts `.sh` y `.ps1` de la raíz lanzan barridos de parámetros en Linux/macOS y Windows respectivamente.

## Salida

Los resultados se guardan en:

```
results/<Red>/<PSO|PSO_VCH>/p<partículas>_i<iteraciones>_c1-<c1>_c2-<c2>_w<w>_k<k>/TM<n>/
├── results.json              # Última ejecución (se sobrescribe)
└── results_<fecha_hora>.json # Copia con marca de tiempo
```

## Estructura del repositorio

```
├── main.py        # Punto de entrada
├── libs/          # Función de coste, caminos más cortos, análisis y utilidades
├── resources/     # Topologías, capacidades, tráfico, carbono y caché de caminos
├── results/       # Resultados de los experimentos
├── tests/         # Scripts de experimentos y generación de gráficas
├── api/           # Clientes de las API de Electricity Maps y Ember
└── docs/          # Memoria en LaTeX
```

## Licencia

- El código se distribuye bajo licencia GPL 3.0 (ver `LICENSE`).
- La memoria y las figuras propias, bajo CC BY-NC 4.0.
- El material de terceros conserva sus propias licencias.

## Notas

- `main.py` usa los datos de carbono guardados en `resources/topologies/Historic_Carbon_Intensity/`; no consulta ninguna API.
- Los caminos más cortos se guardan en `resources/cache/shortest_paths/`. Si cambias una topología o sus datos de carbono, borra la caché correspondiente.
- La memoria se compila desde `docs/main.tex` con la plantilla de la Escuela Politécnica de Cáceres (ver [`docs/howtouse.md`](docs/howtouse.md)).
