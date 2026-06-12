# Devis-solaires-IA-Vercel-vo-AWS

Devis Solaires IA : L'app qui donne l'énergie solaire à tous au Bénin en 2 min. Avec Vercel v0 + AWS, chaque famille peut calculer son devis solaire gratuitement, sans expert. Fini les jours d'attente, bonjour l'autonomie.

## 🎯 Problème
Au Bénin, obtenir un devis pour des panneaux solaires prend des jours. Il faut payer un expert qui se déplace. 90% des ménages renoncent par manque d'info et de temps.

## 💡 Solution
Une application web qui génère un devis solaire complet en 2 minutes.
L'utilisateur entre : ville, consommation mensuelle, budget.
L'IA retourne : nombre de panneaux, batteries, onduleur, coût total, temps de retour sur investissement.

## 🛠️ Tech utilisée - Hack the Zero Stack
1.  **Vercel v0** : Génération rapide de l'interface utilisateur
2.  **AWS Lambda + DynamoDB** : Backend serverless + base de données des prix et ensoleillement Bénin
3.  **Next.js + React** : Frontend moderne et rapide
4.  **IA** : Algorithme d'optimisation du dimensionnement solaire

## 🚀 Installation
```bash
git clone https://github.com/Ayode290/Devis-solaires-IA-Vercel-vo-AWS
cd Devis-solaires-IA-Vercel-vo-AWS
npm install
npm run dev
