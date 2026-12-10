# Coingecko-extractor

Extractor de datos de mercado de criptomonedas desde la API de CoinGecko. Consulta precio, capitalización, volumen y máximos/mínimos históricos de Bitcoin, Ethereum, Solana y BNB, y los guarda en un archivo CSV.

El extractor forma parte de un worflow de ingesta que luego puede ser utilizado por distintos algoritmos de ML para predecir el precio de las criptomonedas


## Archivos

- `crypto_market_extraction.ipynb`: notebook con el proceso completo (extracción, validación, limpieza y exportación).
- `data_extracted.csv`: datos extraídos.
- `.gitignore`: evita subir el archivo `.env` con la API key.

## Requisitos

- Python 3
- Librerías: `requests`, `python-dotenv`, `pandas`
- Una API key Demo de CoinGecko (gratuita): https://www.coingecko.com/en/api

## Configuración

La API key no está en el código. Se guarda en un archivo `.env` y se carga con `python-dotenv`.

Al correr el notebook, la celda 3 pide la key con `getpass` (el texto no se muestra en pantalla) y crea el `.env` con este formato:

```
COINGECKO_API_KEY=tu_api_key
```

El archivo `.env` está incluido en `.gitignore`, así que nunca se sube al repositorio.

## Ejecución

1. Abrir `crypto_market_extraction.ipynb` en Google Colab o Jupyter.
2. Ejecutar todas las celdas en orden (en Colab: *Entorno de ejecución → Ejecutar todo*).
3. Pegar la API key cuando se solicite.
4. Al finalizar se genera `data_extracted.csv` en la misma carpeta.

## Manejo de errores

La petición reintenta hasta 5 veces, con esperas crecientes (backoff exponencial), ante timeouts, errores de conexión y errores HTTP transitorios (429, 500, 502, 503, 504). Ante otros errores (por ejemplo, 401 o 404) informa el código y se detiene sin reintentar.

## Datos de salida

| Columna | Descripción |
|---|---|
| `id` | Identificador de la criptomoneda en CoinGecko |
| `symbol` | Símbolo (btc, eth, etc.) |
| `current_price` | Precio actual en USD |
| `market_cap` | Capitalización de mercado en USD |
| `total_volume` | Volumen operado en las últimas 24 h, en USD |
| `price_change_percentage_24h` | Variación porcentual del precio en 24 h |
| `ath` | Máximo histórico (all-time high) en USD |
| `ath_change_percentage` | Variación porcentual del precio actual respecto del ATH |
| `atl` | Mínimo histórico (all-time low) en USD |
| `last_updated` | Fecha y hora de la última actualización, en UTC |

Nota: el CSV no guarda tipos de dato. Para leer `last_updated` como fecha:

```python
pd.read_csv("data_extracted.csv", parse_dates=["last_updated"])
```
