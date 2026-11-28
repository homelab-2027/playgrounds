# Vault and MongoDB Compose Lab

This project uses `compose.yml` to run two Vault instances in development mode and a MongoDB database. Vault 1 is exposed at `http://localhost:8200`, Vault 2 at `http://localhost:8202`, and MongoDB at `localhost:27017`. All services share the `vault-nw` Compose network.

> Development mode is for local experiments only. Vault starts unsealed with the dev root token `root`; its data is temporary and is lost when its container is removed.

## Start one Vault instance

From the project directory, run:

```powershell
docker compose up --pull always -d vault1
```

Vault 1 is exposed at `http://localhost:8200`.

## Start the full stack

Start all services:

```powershell
docker compose up --pull always -d
```

Vault 1 is exposed at `http://localhost:8200`, Vault 2 at `http://localhost:8202`, and MongoDB at `localhost:27017`.

## Use the Vault CLI from PowerShell

Run these commands in the project directory, in the same PowerShell session where you will run the Vault CLI. Dot-sourcing makes the variables available in the current session:

```powershell
. .\use-vault1.ps1
```

```powershell
vault status
```

To switch to Vault 2 (when it is running):

```powershell
. .\use-vault2.ps1
```

```powershell
vault status
```

Both scripts set `VAULT_TOKEN` to the development root token `root` and set `VAULT_ADDR` to that instance's local URL. Dot-source the other script whenever you want to switch instances.

## Shut down

Stop the services without removing their containers:

```powershell
docker compose stop
```

Stop and remove the Compose containers and network:

```powershell
docker compose down
```

Use `docker compose down` to shut down the whole stack, whether you started one service or all services. Since Vault runs in dev mode without persistent storage in this setup, removing its container discards that instance's data.
