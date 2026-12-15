# ms-chao

Microservicio interno (sin Route) del proyecto final. Python con la librería estándar.

| Endpoint     | Respuesta |
|--------------|-----------|
| `GET /chao`  | `chao`    |
| `GET /live`  | `ok`      |

Puerto: `8000` (se puede cambiar con la variable `PORT` para pruebas locales).

## Prueba local

```bash
PORT=8001 python main.py
curl localhost:8001/chao     # chao
curl localhost:8001/live     # ok

docker build -t ms-chao .
docker run --rm -p 8001:8000 ms-chao
```

## Despliegue

- Manifiestos en `k8s/`: ConfigMap, Deployment, Service (`ms-chao:8000`) y HPA (1–3 réplicas).
- Pipeline `.github/workflows/ci-cd.yml` en cada push a `main`:
  1. **build**: construye y sube `marcoayala/ms-chao:<github.sha>` a Docker Hub.
  2. **deploy**: `oc apply -f k8s/`, `oc set image` al tag del commit y `oc rollout status`.
- Secrets del repo: `DOCKERHUB_PAT`, `OPENSHIFT_SERVER`, `OPENSHIFT_TOKEN`, `OPENSHIFT_NAMESPACE`.

Despliega este servicio **antes** que `ms-hola`.
