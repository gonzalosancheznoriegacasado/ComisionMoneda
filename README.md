# Detector de Comisión Oculta

Aplicación web estática (100 % en el navegador, sin dependencias externas ni claves API) para calcular el **porcentaje y el coste real de la comisión oculta** que aplica tu banco, tarjeta, app (Revolut, bancos tradicionales, casas de cambio) al cambiar de moneda frente al tipo de cambio real de mercado.

## Demo en vivo

🌐 **[https://comision-moneda.vercel.app](https://comision-moneda.vercel.app)**

## Funcionalidades principales

- **Dos modos de cálculo**:
  - **Por tipo de cambio**: introduces el tipo de cambio que te ofrece tu banco y una cantidad opcional (si la dejas vacía, muestra un ejemplo calculado sobre `100` unidades).
  - **Por pago realizado**: introduces cuánto pagaste en la moneda extranjera y cuánto te cargó tu banco en tu cuenta; calcula automáticamente el tipo de cambio aplicado y el sobrecoste exacto.
- **166 monedas disponibles** con selector buscable por código ISO, nombre o país/ciudad, sección de monedas populares e intercambio rápido (`⇄`).
- **Indicador visual y semáforo**:
  - **Verde**: `< 0,5 %` o tipo de cambio favorable (comisión negativa).
  - **Naranja**: `0,5 % – 2 %` (comisión media).
  - **Rojo**: `> 2 %` (comisión alta).
  - Barra medidora visual de `0 %` a `≥ 5 %`.
- **Desglose en dinero real**: compara la referencia de mercado, lo aplicado por tu banco y la diferencia exacta expresada en ambas monedas.
- **Modo claro y oscuro**: detecta automáticamente la preferencia del sistema y guarda tu elección en `localStorage`.

## Fórmulas utilizadas

- **Por tipo de cambio**:
  ```text
  Comisión oculta (%) = ((Cambio real − Cambio banco) / Cambio real) × 100
  ```
- **Por pago realizado**:
  ```text
  Coste real = Pagado / Cambio real
  Comisión (%) = ((Cobrado − Coste real) / Coste real) × 100
  ```

## Fuente de datos y nota aclaratoria

- Los tipos de cambio se obtienen de la API pública gratuita [open.er-api.com (ExchangeRate-API)](https://open.er-api.com/) (`https://open.er-api.com/v6/latest/`), sin necesidad de API key.
- Incluye una caché en memoria de **2 minutos** por moneda base y un *timeout* de **10 segundos** por petición.
- **Nota aclaratoria**: la tasa de mercado es estrictamente **referencial** (media de mercado actualizada periódicamente, no una cotización interbancaria segundo a segundo). Pueden existir pequeñas variaciones frente al instante exacto de tu operación debido a la volatilidad del mercado o a recargos de fin de semana. Si la comisión es negativa, la tasa ofrecida por tu banco supera la referencia actual.

## Estructura del proyecto

- `index.html`: aplicación completa autocontenida (HTML, CSS y JavaScript vanilla).

## Uso en local

Clona el repositorio y abre `index.html` directamente en cualquier navegador moderno:

```bash
git clone https://github.com/gonzalosancheznoriegacasado/ComisionMoneda.git
cd ComisionMoneda
```

Si prefieres servirlo con un servidor estático local:

```bash
npx serve .
```

## Despliegue

El proyecto es una web estática lista para desplegarse directamente en **Vercel** sin pasos de compilación.
