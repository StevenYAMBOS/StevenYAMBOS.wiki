# Ma solution


Bonjour Antoine (ou plus ?) !

La solution que je propose est la suivante : une **architecture événementielle** construite sur **AWS Lambda**, [**SQS**](https://aws.amazon.com/fr/sqs/) et avec une base de données **PostgreSQL**.

J'ai opté pour cette solution par rapport au contexte qu'on a vu ensemble lors du 1er entretien. Vous utilisez une **architecture serverless** donc j'ai décidé de tout "centraliser" sur AWS en utiliser des Lambas et différents services.

Tout est présenté ci-dessous, n'hésitez pas si vous voulez creuser certains points !

## Vue d'ensemble

L'architecture est une architecture événementielle construite sur AWS Lambda, SQS et PostgreSQL pour synchroniser 10 000 références produit toutes les 2 heures depuis un FTP vers Shopify.

Pour faire simple le système détecte les changements (donc les **événements**) pour réduire les appels API et respecte le rate limit de *2 requêtes/seconde*.

## Architecture globale

J'ai présenté 2 schémas différents, ils représentent la même solution.

### Diagramme


```mermaid
graph TB
    A[CloudWatch Event<br/>Toutes les 2h] --> B[Lambda FTP Fetcher]
    B --> C[S3 Bucket]
    C --> D[Lambda CSV Parser]
    D --> E[(PostgreSQL Cache)]
    D --> F[SQS Queue]
    F --> G[Lambda Shopify Sync]
    G --> H[Shopify API<br/>2 req/s max]
    G --> E
```

### Schéma détaillé

```
┌─────────────────┐
│   FTP Server    │ Fichiers toutes les 2h
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AWS Lambda     │ Déclencheur toutes les 2h (AWS CloudWatch)
│  "FTP Fetcher"  │ Télécharge les 3 fichiers
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    AWS S3       │ Stockage des fichiers bruts (dans un dossier quelconque)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AWS Lambda     │ Parse les CSV
│  "CSV Parser"   │ Détecte les changements (les "évènements")
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   AWS SQS       │ Queue de messages (1 message = 1 action)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AWS Lambda     │ Rate limiter intégré (2 req/s)
│ "Shopify Sync"  │ Consomme la queue et appelle Shopify
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Shopify API   │
└─────────────────┘

Parallèle:
┌─────────────────┐
│  PostgreSQL     │ Cache des données Shopify
│  (RDS ou Neon)  │ Pour détection des changements
└─────────────────┘
```

## Composants techniques

### Étape 1 - FTP Fetcher Lambda

On télécharge les 3 fichiers CSV depuis le serveur FTP.

**Implémentation** :

- On peut utiliser ma bibliothèque [basic-ftp](https://www.npmjs.com/package/basic-ftp) pour la connexion
- Upload des CSV vers S3

**Déclenchement** : [CloudWatch Events](https://aws.amazon.com/fr/cloudwatch/) avec expression `rate(2 hours)` pour respecter le rate limit.

### Étape 2 - S3 Storage

**Organisation du bucket S3 sur AWS** :

```
s3://shopify-sync-bucket/
├── raw/2026-01-07T10:00:00Z/
│   ├── articles.txt
│   ├── dispo1.txt
│   └── dispo2.txt
└── processed/2026-01-07T10:00:00Z/
    └── metadata.json
```

L'organisation est un exemple, elle peut être adaptée.

### Étape 3 - CSV Parser Lambda

On va parser les fichiers et détecter les changements dans cette étape.

L'idée est qu'au lieu de synchroniser les 10 000 références à chaque fois, on compare chaque ligne CSV avec le cache PostgreSQL. Si aucune différence détectée, on ne fait rien.

**Logique de détection de évènements** (code généré avec Claude pour l'exemple 👇) :

```typescript
function detectChanges(cached: Product, csv: Product): Delta | null {
  const changes: any = {};
  
  if (cached.title !== csv.title) changes.title = csv.title;
  if (cached.priceHT !== csv.priceHT) changes.priceHT = csv.priceHT;
  
  return Object.keys(changes).length > 0 ? changes : null;
}
```

On va donc :

- Parser les fichiers `CSV` avec la bibliothèque [papaparse](https://www.npmjs.com/package/papaparse)
- Comparer avec PostgreSQL pour chaque SKU
- Envoyer dans AWS SQS uniquement si un changement détecté

### Étape 4 - SQS Queue

SQS fait "tampon" entre le parsing et la synchronisation Shopify. Sans cette queue, on serait obligé de bloquer le parser pendant toute la durée de la synchronisation. Avec SQS, le parser peut terminer rapidement et la Lambda Shopify Sync consomme les messages à son rythme.

### Étape 5 - Shopify Sync avec Lambda

Pour faire simple cette Lambda consomme SQS à exactement 2 messages/seconde pour respecter le rate limit Shopify. Chaque message déclenche un appel API puis met à jour le cache PostgreSQL.

**On peut opter pour cette configuration** :

- Rate limiter : 500ms entre chaque requête

**Exemple de code** (code généré aussi avec Claude) :

```typescript
async function rateLimitedRequest(fn: () => Promise<any>) {
  const now = Date.now();
  const elapsed = now - lastRequestTime;
  
  if (elapsed < 500) {
    await sleep(500 - elapsed);
  }
  
  lastRequestTime = Date.now();
  return await fn();
}
```

Ça va servir de sécurité et chaque succès met à jour le cache PostgreSQL.

### Étape 6 - PostgreSQL Cache

**Schéma** (exemple simplifié) :

```sql
CREATE TABLE products (
  sku VARCHAR(50) PRIMARY KEY,
  titre TEXT NOT NULL,
  priceHT DECIMAL(10, 2),
  last_sync TIMESTAMP DEFAULT NOW()
);

CREATE TABLE inventory (
  sku VARCHAR(50),
  location VARCHAR(50),
  quantity INTEGER,
  PRIMARY KEY (sku, location)
);
```

On évite les appels GET API Shopify pour détecter les changements. Sans ce cache, il faudrait appeler `GET /variants/:sku` pour chaque référence avant de décider si mise à jour nécessaire.

## Conclusion

Je me suis concentré sur la détection des changements dans ma solution pour réduire les appels API (en plus du rate limiter pour éviter touts dépassements). Puis l'approche serverless élimine la maintenance d'infrastructure tout en restant flexible pour évoluer avec d'autres services au besoin.

Hâte d'échanger avec vous sur les détails techniques et vos retours !

[Steven YAMBOS](www.linkedin.com/in/steven-yambos)

06 16 45 60 12

stevenyambos@gmail.com