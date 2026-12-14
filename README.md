<p align="center">
  <img src="public/logo-perfx-full.png" alt="PerfX" width="260">
</p>

# PerfX — Perfilamiento transaccional antifraude

Aplicación web para apoyar la **prevención de fraude bancario**. PerfX compara una transacción con el historial del cliente y del comercio, evalúa un conjunto de reglas parametrizables y entrega un **puntaje de riesgo** con analítica visual para que el analista decida más rápido.

🔗 **Demo:** [perfx-black.vercel.app](https://perfx-black.vercel.app)

## Funcionalidades

- **Motor de evaluación de riesgo:** suma el peso de las reglas que se activan y calcula un puntaje de 0 a 100, incluidas reglas compuestas (monto alto, varias transacciones en 24 h, primer uso en un comercio, MCC desconocido).
- **Perfil histórico:** compara la transacción actual con el comportamiento previo del cliente y con la memoria de cada comercio.
- **Gestión de MCC:** catálogo de códigos de categoría de comercio con búsqueda e ingesta dinámica.
- **Reglas parametrizables:** panel para crear, activar y ajustar reglas sin tocar código.
- **Analítica visual:** gráfico tipo medidor, radar comparativo y tablero de resultados.
- **Auditoría y usuarios:** registro de evaluaciones, gestión de usuarios y autenticación con segundo factor.
- **PWA con modo sin conexión:** instalable y con almacenamiento local (IndexedDB).

## Tecnologías

React · TypeScript · Vite · Tailwind CSS · Supabase · Recharts · Framer Motion · GSAP · Vite PWA · Vitest

## Cómo ejecutarlo

```bash
git clone https://github.com/pipe7mir/PerfX.git
cd PerfX
npm install
cp .env.example .env   # completa tus credenciales de Supabase
npm run dev
```

Otros comandos:

| Comando | Uso |
| --- | --- |
| `npm run build` | Compila para producción |
| `npm run test` | Ejecuta las pruebas del motor de riesgo |
| `npm run lint` | Revisa el código con ESLint |

## Estructura

```
src/
├── components/   # UI y módulos de fraude (motor, reglas, MCC, gráficos)
├── context/      # Estado global: autenticación, reglas, MCC, tema
├── data/         # Reglas por defecto y catálogo de MCC
├── hooks/        # useFraudEngine, useMerchantMemory
├── pages/        # Evaluación, reglas, MCC, auditoría, usuarios
└── test/         # Pruebas del motor de riesgo
```

> Proyecto personal con fines demostrativos. No contiene datos reales de clientes ni de entidades financieras.

## Autor

**Carlos Felipe Miranda Laguna** — [LinkedIn](https://www.linkedin.com/in/carlosfmiranda) · [GitHub](https://github.com/pipe7mir)
