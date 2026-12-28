# hello-api

[![CI](https://github.com/pasidunethmina/hello-api/actions/workflows/ci.yml/badge.svg)](https://github.com/pasidunethmina/hello-api/actions/workflows/ci.yml)

My first service made with LaunchPad

This service was created from the LaunchPad **Node.js API** template.

## Run it

You need Node.js 26.

```sh
npm start
```

Open http://localhost:8080, and press Ctrl+C to stop.

| Address | Returns |
|---|---|
| `/` | The service name and where it is running |
| `/healthz` | `ok` when the service is ready |

## Test it

```sh
npm test
```

## What happens on every push

1. **test** runs `npm test`. This happens on every branch.
2. **image** builds the container image and uploads it to GitHub Container Registry. This happens only on `main`.
3. **deploy** writes the new image version into `k8s/deployment.yaml` and commits it. This happens only on `main`.

Because the pipeline adds a commit, run `git pull` before you start your next change.
