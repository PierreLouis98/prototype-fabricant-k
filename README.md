# Assistant commande : de la note de visite à la commande vérifiée

### ▶ [Ouvrir l'application](https://prototype-fabricant-k.lovable.app) · 🎬 [Voir la démo vidéo (1 min 34, sans son)](docs/demo.mp4)

L'application s'ouvre sans compte ni installation.

*A working prototype that turns a sales rep's free-text visit notes into order lines matched against a product catalogue, checked by rules and approved by a human. The interface is in French.*

[![La boîte de réception : les notes de visite à analyser](docs/1-boite.png)](https://prototype-fabricant-k.lovable.app)

> **Disponibilité :** l'analyse tourne sur un essai gratuit de n8n, qui se termine vers le **4 janvier 2027**. Après cette date, l'application s'ouvrira toujours, mais l'analyse des notes ne répondra plus. La vidéo et les captures ci-dessous montrent le parcours complet.

## Le cas

Fabricant K est une entreprise fictive qui vend du chocolat à des professionnels : pâtissiers, chocolatiers, hôtels, restaurants. Après chaque visite, le commercial écrit une note libre :

> « Elle me commande 20 kg de la 64 et 12 kg de Maraka 66% Madagascar pour son nouveau soufflé. »

Quelqu'un doit ensuite ressaisir cette note en commande. C'est long, et les erreurs sont faciles : un produit désigné par son surnom, une quantité oubliée, une unité ambiguë.

**Le prototype prépare la commande à partir de la note, signale ce qui est douteux et laisse le commercial décider.**

## Le principe : l'IA lit, le code décide, l'humain valide

1. **L'IA lit la note.** Claude relève le client, les produits tels qu'ils sont écrits et les quantités. Il ne choisit pas les produits du catalogue.
2. **Le code décide.** Des règles rapprochent chaque produit du catalogue, convertissent les quantités en kg et donnent un verdict.
3. **L'humain valide.** L'envoi reste bloqué tant que tout n'est pas au vert.

| Verdict | Signification |
|---|---|
| 🟢 Vert | Produit et quantité reconnus |
| 🟠 Orange | Un point à préciser par le commercial |
| 🔴 Rouge | Une anomalie bloquante à corriger |

## Le parcours en images

### 1. Un doute : l'outil demande au lieu de deviner

« La 64 » peut désigner deux produits du catalogue. La ligne passe en orange et le commercial choisit. La seconde ligne, sans ambiguïté, est déjà au vert.

![Fiche commande en orange : « la 64 » correspond à deux produits](docs/2-orange.png)

### 2. Une fois le doute levé, la commande part

Après la correction, les règles sont rejouées sans rappeler l'IA. Tout est au vert, le commercial valide et la commande part vers un CRM simulé.

![La même commande, corrigée puis envoyée au CRM simulé](docs/4-valide.png)

### 3. Une anomalie : l'outil bloque

Une autre note mentionne « deux tonnes » pour un client qui commande 20 kg en moyenne. C'est 100 fois plus que d'habitude : la ligne passe en rouge.

![Fiche commande en rouge : quantité 100 fois supérieure à la moyenne du client](docs/3-rouge.png)

## Sous le capot

![Le workflow n8n : préparation, extraction par l'IA, règles, réponse, et validation](docs/n8n-workflow.png)

Le workflow n8n comporte deux parcours :

- **En haut, l'analyse.** Une nouvelle note passe par l'IA, puis par les règles. Une correction du commercial va directement aux règles.
- **En bas, la validation.** La commande approuvée est envoyée au CRM simulé.

| Brique | Rôle |
|---|---|
| Lovable (React, TypeScript, TanStack Start) | Interface |
| n8n | Enchaînement de l'analyse et des règles |
| Claude Haiku (Anthropic) | Lecture de la note |

## À essayer en une minute

1. Ouvrez [la note de l'Atelier des Sens](https://prototype-fabricant-k.lovable.app/commande/NB-007) et cliquez sur « Analyser ».
2. Choisissez le bon produit pour « la 64 ».
3. Validez la commande, puis retrouvez-la dans « Envoyé au CRM ».

## Limites

- Les clients, les notes et le catalogue sont fictifs.
- L'envoi au CRM est simulé.
- Les commandes validées restent dans le navigateur du visiteur.
- Ce dépôt présente le projet, il ne contient pas le code source.
