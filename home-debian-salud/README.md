# Despliegue en PROD (k3s)

Ejecuta la monitorización de salud como **CronJob cada 5 minutos** en el servidor de PROD
(`HOME-Debian`), con la imagen publicada en Docker Hub por GitHub Actions. Es el mismo
diseño que PRE (`k3s-dev/`): solo cambian la imagen y la configuración.

```
k3s-prod/
├── namespace.yml     # namespace home-debian-salud
├── configmap.yml     # servidores.json de PROD (HOME-Debian, entorno PROD)
├── deployment.yml    # CronJob home-debian-salud-cronjob (*/5 * * * *)
└── README.md
```

## Imagen

La construye y publica el workflow de GitHub Actions al crear un tag `vX.Y.Z`:

```sh
git tag v0.1.0 && git push origin v0.1.0
# -> <usuario-dockerhub>/home-debian-salud:0.1.0  y  :latest
```

En `deployment.yml` se usa **la etiqueta de versión**, no `latest`, para saber qué corre en
PROD y poder volver atrás:

```yaml
image: <usuario-dockerhub>/home-debian-salud:0.1.0
imagePullPolicy: IfNotPresent
```

Si el repositorio de Docker Hub es **privado**, k3s necesita credenciales para descargarla:

```sh
sudo k3s kubectl -n home-debian-salud create secret docker-registry dockerhub \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=<usuario-dockerhub> --docker-password=<access-token>
```

y en el `spec` del pod del CronJob (junto a `hostPID`):

```yaml
imagePullSecrets:
- name: dockerhub
```

## Antes del primer despliegue

1. **Quitar el cron** que hoy ejecuta `salud_servidores.py` en el servidor, para que no haya
   dos ejecuciones a la vez (`crontab -l` del usuario que lo tenga, o `/etc/cron.d/`).
2. **Histórico y app de escritorio.** El cron guardaba los JSON en la carpeta `salud/` junto
   al script, y de ahí los lee `salud_api.py`. El CronJob escribe en `/var/lib/salud`. Para
   conservar el histórico de 7 días y que la app siga leyendo, una de estas dos:
   - mover los datos y dejar un enlace donde los busca `salud_api.py`:
     ```sh
     sudo mkdir -p /var/lib/salud
     sudo mv <ruta-del-script>/salud/* /var/lib/salud/
     sudo rmdir <ruta-del-script>/salud && sudo ln -s /var/lib/salud <ruta-del-script>/salud
     ```
   - o cambiar el `hostPath` de `datos` en `deployment.yml` a `<ruta-del-script>/salud`.

   Los ficheros los crea root con permisos `0640`. Si la app lee por SSH con otro usuario
   (p. ej. `lector-salud`), darle el grupo a la carpeta:
   ```sh
   sudo chgrp lector-salud /var/lib/salud && sudo chmod 2750 /var/lib/salud
   ```
3. No hace falta instalar nada más en el host: solo `python3` (Debian lo trae).
   `salud_contenedores.py` va dentro de la imagen; no se necesita
   `/usr/local/sbin/salud-contenedores` ni reglas de sudoers.

## Desplegar

Desde la raíz del repositorio, en el servidor de PROD:

```sh
sudo k3s kubectl apply -f k3s-prod/namespace.yml
sudo k3s kubectl apply -f k3s-prod/configmap.yml
sudo k3s kubectl apply -f k3s-prod/deployment.yml

# ejecución de prueba sin esperar al siguiente turno
sudo k3s kubectl -n home-debian-salud create job salud-prueba \
  --from=cronjob/home-debian-salud-cronjob
sudo k3s kubectl -n home-debian-salud logs -f job/salud-prueba
```

## Comprobar

```sh
sudo k3s kubectl get cronjob,jobs,pods -n home-debian-salud
sudo ls -l /var/lib/salud
sudo python3 -c "import json;d=json.load(open('/var/lib/salud/HOME-Debian_ultimo.json'));D=d['datos'];print(d['timestamp'],d['estado']);print('k8s:',D.get('kubernetes',{}).get('responde'),'docker:',(D.get('contenedores') or {}).get('docker',{}).get('responde'),D['errores_colector'])"
```

Debe salir `k8s: True docker: True []`.

## Actualizar

- **Nueva versión de la imagen**: crear el tag (`v0.1.1`), cambiar la etiqueta en
  `deployment.yml` y `kubectl apply -f k3s-prod/deployment.yml`. La siguiente ejecución usa
  la nueva. Para volver atrás, poner la etiqueta anterior y aplicar.
- **Configuración**: editar `configmap.yml` y `kubectl apply -f k3s-prod/configmap.yml`. No
  hay que reconstruir la imagen.

## Seguridad

El pod es **privilegiado** y con **`hostPID`**: equivale a root en el servidor. Es lo que
necesita para medir el host (entra en sus namespaces con `nsenter`). Está aislado en su
namespace y la imagen solo contiene Python y los dos scripts.

## Retirar

```sh
sudo k3s kubectl delete namespace home-debian-salud   # los datos de /var/lib/salud se quedan
```
