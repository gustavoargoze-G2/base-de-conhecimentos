# Subir Att Firebase na mão

Responsável: Caio Souza

Caso precise atualizar o ambiente de migracao front que fica no firebase, rodar os comandos

```sql
firebase login
```

atualizar o .firebaserc para

```sql
{
  "projects": {
    "default": "adbelem-441512",
    "stag": "ministerio-belem-stag",
    "prod": "adbelem-441512",
    "adbelem-migration": "adbelem-migration"
  },
  "targets": {
    "adbelem-441512": {
      "hosting": {
        "dev": [
          "adbelem-dev"
        ],
        "prod": [
          "adbelem-441512"
        ],
        "adbelem-migration": [
          "adbelem-migration"
        ]
      }
    }
  },
  "etags": {}
}
```

atualizar o firebase.json para

```sql
{
  "hosting": [
    {
      "target": "prod",
      "public": "dist",
      "ignore": [],
      "rewrites": [
        {
          "source": "**",
          "destination": "/index.html"
        }
      ]
    },
    {
      "target": "dev",
      "public": "dist",
      "ignore": [],
      "rewrites": [
        {
          "source": "**",
          "destination": "/index.html"
        }
      ]
    },
    {
      "target": "adbelem-migration",
      "public": "dist",
      "ignore": [],
      "rewrites": [
        {
          "source": "**",
          "destination": "/index.html"
        }
      ]
    }
  ]
}

```

rodar 

```sql
npm run build

// depois rodar o deploy
firebase deploy --only hosting:adbelem-migration
```