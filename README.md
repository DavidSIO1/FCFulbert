# ⚽ FC Fulbert Chartres - Site Web Officiel

Site web moderne pour le club de football FC Fulbert Chartres, développé en PHP/MySQL avec une interface d'administration complète.

![PHP](https://img.shields.io/badge/PHP-7.4+-777BB4?style=flat&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-5.7+-4479A1?style=flat&logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## 🌟 Fonctionnalités

### Front-end (Site Public)
- ✅ **Page d'accueil** dynamique avec actualités et matchs
- ✅ **Actualités** avec système de publication
- ✅ **Calendrier & Résultats** des matchs
- ✅ **Effectif** avec fiches détaillées des joueurs
- ✅ **Formulaire de contact**
- ✅ **Design responsive** (mobile, tablette, desktop)
- ✅ **SEO optimisé** avec sitemap XML

### Back-end (Administration)
- ✅ **Tableau de bord** avec statistiques
- ✅ **Gestion des actualités** (CRUD complet)
- ✅ **Gestion des matchs** (résultats et calendrier)
- ✅ **Gestion des joueurs** avec photos et statistiques
- ✅ **Gestion des messages** de contact
- ✅ **Upload de logo** du club
- ✅ **Authentification sécurisée**

## 📋 Prérequis

- PHP 7.4 ou supérieur
- MySQL 5.7 ou supérieur
- Apache 2.4 avec mod_rewrite
- Extensions PHP : PDO, GD, mbstring

## 🚀 Installation

### 1. Cloner le repository

```bash
git clone https://github.com/votre-username/fcfulbert.git
cd fcfulbert
```

### 2. Configuration de la base de données

```bash
# Se connecter à MySQL
mysql -u root -p

# Créer la base de données
CREATE DATABASE fcfulbert CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# Importer le schéma
mysql -u root -p fcfulbert < database/schema.sql
```

### 3. Configuration du site

Copiez le fichier de configuration exemple :

```bash
cp includes/config.example.php includes/config.php
```

Éditez `includes/config.php` et modifiez les paramètres :

```php
define('DB_HOST', 'localhost');
define('DB_NAME', 'fcfulbert');
define('DB_USER', 'votre_utilisateur');
define('DB_PASS', 'votre_mot_de_passe');
```

### 4. Permissions des dossiers

```bash
# Créer le dossier uploads
mkdir -p images/uploads

# Définir les permissions
chmod 755 images/
chmod 775 images/uploads/
```

### 5. Configuration Apache

Créez un VirtualHost pour le site :

```apache
<VirtualHost *:80>
    ServerName fcfulbert.local
    DocumentRoot /var/www/fcfulbert
    
    <Directory /var/www/fcfulbert>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    
    ErrorLog ${APACHE_LOG_DIR}/fcfulbert_error.log
    CustomLog ${APACHE_LOG_DIR}/fcfulbert_access.log combined
</VirtualHost>
```

Redémarrez Apache :

```bash
sudo systemctl restart apache2
```

## 🔐 Connexion Admin

Par défaut, un compte administrateur est créé :

- **URL** : `http://votre-domaine.com/admin/`
- **Utilisateur** : `admin`
- **Mot de passe** : `admin123`

⚠️ **IMPORTANT** : Changez le mot de passe immédiatement après la première connexion !

## 📊 Base de données

### Tables principales

- `actualites` - Articles et news du club
- `matchs` - Calendrier et résultats des matchs
- `joueurs` - Effectif avec statistiques
- `contacts` - Messages de contact
- `utilisateurs` - Comptes administrateurs

### Statistiques des joueurs

Chaque joueur peut avoir :
- Matchs joués
- Buts marqués
- Passes décisives
- Cartons jaunes/rouges
- Note moyenne

## 🎨 Personnalisation

### Couleurs

Éditez `css/style.css` et modifiez les variables :

```css
:root {
    --primary-color: #0066cc;    /* Bleu principal */
    --secondary-color: #ff6600;  /* Orange secondaire */
    --dark-color: #1a1a1a;       /* Noir */
}
```

### Logo

Uploadez votre logo via :
- Interface admin : `/admin/upload_logo.php`
- Ou manuellement dans : `/images/logo.png`

Format recommandé : PNG transparent, 200x200px

## 📱 Intégrations

### Google Analytics

Éditez `includes/analytics.php` et ajoutez votre ID :

```php
define('GA_MEASUREMENT_ID', 'G-XXXXXXXXXX');
```

### Google Search Console

Le sitemap est disponible à : `http://votre-domaine.com/sitemap.xml`

### Réseaux sociaux

Éditez `includes/footer.php` pour ajouter vos liens sociaux.

## 🔧 Maintenance

### Sauvegarder la base de données

```bash
mysqldump -u root -p fcfulbert > backup_$(date +%Y%m%d).sql
```

### Restaurer une sauvegarde

```bash
mysql -u root -p fcfulbert < backup_20250110.sql
```

### Logs

```bash
# Logs Apache
tail -f /var/log/apache2/fcfulbert_error.log

# Logs d'accès
tail -f /var/log/apache2/fcfulbert_access.log
```

## 🛡️ Sécurité

- ✅ Mots de passe hashés avec `password_hash()`
- ✅ Protection contre les injections SQL (requêtes préparées)
- ✅ Échappement des données avec `htmlspecialchars()`
- ✅ Protection CSRF pour les formulaires admin
- ✅ Validation des uploads de fichiers
- ✅ Sessions sécurisées

## 📖 Documentation

Pour plus d'informations, consultez la [documentation complète](docs/) (à créer).

## 🤝 Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. Forkez le projet
2. Créez une branche (`git checkout -b feature/amelioration`)
3. Committez vos changements (`git commit -am 'Ajout d'une fonctionnalité'`)
4. Pushez vers la branche (`git push origin feature/amelioration`)
5. Créez une Pull Request

## 📝 License

Ce projet est sous licence MIT. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

## 👥 Auteurs

- **Votre Nom** - *Développement initial* - [VotreGitHub](https://github.com/votre-username)

## 🙏 Remerciements

- Anthropic Claude pour l'assistance au développement
- La communauté PHP
- FC Fulbert Chartres

## 📞 Support

Pour toute question ou problème :
- Ouvrez une [issue](https://github.com/votre-username/fcfulbert/issues)
- Email : contact@fcfulbert.fr

---

⚽ **Fait avec ❤️ pour le FC Fulbert Chartres**
