# Métricas em ambiente real (produção)

_Gerado em 2026-12-08T01:21:52.206Z — mediana de 3 execuções_

- Monólito: https://monolith-two-delta.vercel.app
- Microfrontends: https://shell-gamma-six.vercel.app

| Métrica | Monólito | Microfrontends |
|---|---:|---:|
| performanceScore | 90 | 63 |
| first-contentful-paint | 1071 ms | 1162 ms |
| largest-contentful-paint | 1823 ms | 2584 ms |
| total-blocking-time | 0 ms | 0 ms |
| cumulative-layout-shift | 0 | 0.39 |
| speed-index | 1071 ms | 1162 ms |
| interactive | 1823 ms | 2584 ms |
| total-byte-weight | 634.8 KB | 667.0 KB |

## Notas

- Mediana de múltiplas execuções (parâmetro RUNS).
- Latência de rede real incluída — compare também com os resultados locais em report.md.
- Se o backend estiver em plano gratuito com cold start (Render), a primeira requisição à API pode adicionar segundos ao LCP; descarte a primeira execução ou aqueça a API antes (`curl <api>/api/health`).
