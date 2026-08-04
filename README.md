# K8s Teslo

<div align="center">
  <img src="https://www.aplyca.com/_next/image?url=https%3A%2F%2Fimages.ctfassets.net%2Fc63hsprlvlya%2F2QF135jkrv1vgIgj93Tvfg%2F314b19706e75547889f0f03ce1ef4957%2Fkubernetes-orquestacion.png&w=1200&q=75" alt="Kubernetes" width="720" />
</div>

Proyecto hecho desde cero para aprender Kubernetes con una arquitectura sencilla pero realista: un backend, una base de datos PostgreSQL, una interfaz de administración con pgAdmin y los recursos auxiliares necesarios para conectarlos entre sí.

La idea principal fue practicar cómo se relacionan `Deployment`, `Service`, `ConfigMap` y `Secret` dentro de Kubernetes, entendiendo qué hace cada componente y por qué se usa.

## Qué incluye este proyecto

- `backend.yml`: despliega la API del proyecto en 2 réplicas y la expone con un `Service` tipo `NodePort`.
- `postgres.yml`: despliega PostgreSQL y lo expone dentro del clúster con un `Service` interno.
- `postgres-config.yml`: guarda valores de configuración no sensibles para la base de datos.
- `postgres-secrets.yml`: guarda el usuario y la contraseña de PostgreSQL.
- `backend-secrets.yml`: guarda el `JWT_SECRET` que usa el backend.
- `pg-admin.yml`: despliega pgAdmin y lo expone con `NodePort` para administrarlo desde el navegador.
- `pg-admin-secrets.yml`: guarda el correo y la contraseña que usa pgAdmin.

## Arquitectura

- El backend corre en el puerto `3000`.
- PostgreSQL corre en el puerto `5432`.
- pgAdmin corre en el puerto `80` dentro del contenedor y se expone por el `NodePort 30200`.
- El backend lee su configuración desde el `ConfigMap` y sus credenciales desde `Secrets`.
- pgAdmin lee sus credenciales desde `Secrets`.

## Cómo se conectan los recursos

### Backend

El backend usa estas variables:

- `APP_VERSION`
- `PORT`
- `STAGE`
- `DB_NAME`
- `DB_HOST`
- `DB_PORT`
- `DB_USERNAME`
- `DB_PASSWORD`
- `JWT_SECRET`

Los valores de base de datos salen de:

- `postgres-config.yml` para `DB_NAME`, `DB_HOST` y `DB_PORT`
- `postgres-secrets.yml` para `DB_USER` y `DB_PASSWORD`
- `backend-secrets.yml` para `JWT_SECRET`

### PostgreSQL

PostgreSQL recibe su contraseña desde `postgres-secrets.yml` mediante la variable:

- `POSTGRES_PASSWORD`

### pgAdmin

pgAdmin usa:

- `PGADMIN_DEFAULT_PASSWORD`
- `PGADMIN_DEFAULT_EMAIL`
- `PGADMIN_CONFIG_ENHANCED_COOKIE_PROTECTION`

Y toma el email y la contraseña desde `pg-admin-secrets.yml`.

## Puertos y acceso

- Backend: `30300`
- PostgreSQL: solo acceso interno al clúster
- pgAdmin: `30200`

## Orden recomendado de despliegue

1. Crear los `Secrets`.
2. Crear el `ConfigMap`.
3. Desplegar PostgreSQL.
4. Desplegar el backend.
5. Desplegar pgAdmin.

## Aplicación de los manifiestos

Puedes aplicar todo con:

```bash
kubectl apply -f postgres-secrets.yml
kubectl apply -f postgres-config.yml
kubectl apply -f postgres.yml
kubectl apply -f backend-secrets.yml
kubectl apply -f backend.yml
kubectl apply -f pg-admin-secrets.yml
kubectl apply -f pg-admin.yml
```

## Acceso a los servicios

Si usas Minikube, puedes abrir pgAdmin con:

```bash
minikube service pg-admin-service
```

Y el backend se expone por su `NodePort` correspondiente.

## Aprendizajes del proyecto

Este proyecto me sirvió para entender desde cero:

- qué hace un `Deployment`
- qué hace un `Service`
- para qué sirve un `ConfigMap`
- cómo usar `Secret` para no dejar credenciales visibles
- cómo conectar varios recursos entre sí dentro de Kubernetes
- cómo exponer solo lo necesario al exterior

## Notas

- Las credenciales están guardadas en `Secrets`, no directamente en los manifiestos principales.
- PostgreSQL queda como servicio interno, mientras que backend y pgAdmin se exponen con `NodePort`.
- Este repositorio está pensado como práctica de aprendizaje, no como despliegue productivo final.
