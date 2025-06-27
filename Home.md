# 📚 B-B-CMS Wiki

Welkom bij het overdrachts document van het **B-B-CMS Project**. Hier vind je alles wat je nodig hebt om aan de slag te gaan met de installatie, ontwikkeling en samenwerking binnen dit Laravel-gebaseerde CMS-project.

---

## 🚀 Projectoverzicht

Het **B-B-CMS** is een CMS Systeem voor B&B Eigenaars. Het systeem is gebouwd met het Laravel framework en Blade template. Het doel is een schaalbare en gebruiksvriendelijke backend te bieden.

---

## 🛠️ Gebruikte Frameworks

- **Laravel** – PHP-framework voor robuuste webapplicaties.
- **Blade** – Templating engine van Laravel.
- **Node.js + NPM** – Voor frontend dependency management en build tools.
- **Tailwind CSS** *(optioneel)* – Voor utility-first styling (indien gebruikt in Figma ontwerp).

---

## 🧩 Planning & Design

### 📌 #1 Trello Board – Projectplanning
We gebruiken Trello voor het beheren van taken, feedback, bugs en voortgang. Meld je aan en krijg toegang via de link hieronder:

🔗 [Trello Board – B-B Webapp](https://trello.com/invite/b/67bed5e42ac7ab07e9b48f4b/ATTI9a51315f64ae28f2589f3e29d4b4503b9162E10A/bb-webapp)

---

### 🎨 #2 Figma Design – UI/UX Ontwerp
Alle ontwerpen en kleuren vind je in het Figma-bestand van het project:

🔗 [Figma Design – B-B Project](https://www.figma.com/design/t6GhLbKODHm7pf1fyoRAlS/B-B-Project?node-id=0-1&t=RcklxreAgmM1X6Hj-1)


---

## ⚙️ installeer project

Volg deze stappen om het project lokaal op te zetten.

### 🔧 1. Installatiestappen (eenmalig uitvoeren)

```bash
# Repository klonen
git clone https://github.com/NB-ROC/B-B-CMS
cd b-b-cms

# PHP dependencies installeren
composer install

# JavaScript dependencies installeren
npm install

# Frontend assets compileren
npm run dev

# .env bestand aanmaken en applicatiesleutel genereren
cp .env.example .env
php artisan key:generate

# Database migreren (optioneel)
php artisan migrate
