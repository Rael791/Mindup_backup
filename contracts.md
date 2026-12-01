# Mind'UP by Sanaa Ait Balla - Contracts API

## Vue d'ensemble
Ce document définit les contrats API pour le site Mind'UP, un site de coaching interculturel professionnel pour femmes arabes modernes.

## Données mockées actuellement (dans /frontend/src/data/mockData.js)

### 1. Témoignages (testimonials)
- **Structure**: { id, name, role, location, image, quote, category }
- **Mock data**: 4 témoignages de clientes
- **Utilisation**: Section témoignages avec slider

### 2. Options de tarification (pricingOptions)
- **Structure**: { id, type, priceEUR, priceMAD, priceAED, duration, description, features }
- **Mock data**: 3 formules (Individuelle, Programme, Maternité)
- **Utilisation**: Section investissement

### 3. Informations de contact (contactInfo)
- **Structure**: { email, phone, locations, languages, socialMedia }
- **Mock data**: Coordonnées complètes
- **Utilisation**: Section contact et footer

### 4. FAQ (faqs)
- **Structure**: { id, question, answer }
- **Mock data**: 5 questions fréquentes
- **Utilisation**: Section FAQ (non encore implémentée)

## APIs Backend à implémenter

### 1. Contact & Réservation
**Endpoint**: `POST /api/contact`
```json
{
  "name": "string (required)",
  "email": "string (required)",
  "phone": "string (optional)",
  "language": "string (required)", // fr|de|ar
  "subject": "string (optional)",
  "message": "string (required)",
  "sessionType": "string (optional)" // personal|maternity|business|unsure
}
```
**Fonctionnalité**: Envoi d'emails de contact et stockage en base

### 2. Réservation séance découverte
**Endpoint**: `POST /api/booking`
```json
{
  "name": "string (required)",
  "email": "string (required)",
  "phone": "string (required)",
  "language": "string (required)",
  "preferredDate": "date (optional)",
  "preferredTime": "string (optional)",
  "sessionType": "string (required)",
  "message": "string (optional)"
}
```
**Fonctionnalité**: Gestion des réservations avec calendrier

### 3. Newsletter
**Endpoint**: `POST /api/newsletter`
```json
{
  "email": "string (required)",
  "language": "string (required)"
}
```
**Fonctionnalité**: Inscription à la newsletter

### 4. Témoignages (Administration)
**Endpoints**: 
- `GET /api/testimonials` - Récupérer tous les témoignages
- `POST /api/testimonials` - Ajouter un témoignage (admin)
- `PUT /api/testimonials/:id` - Modifier un témoignage (admin)
- `DELETE /api/testimonials/:id` - Supprimer un témoignage (admin)

### 5. Configuration multilingue
**Endpoint**: `GET /api/content/:lang` (fr|de|ar)
**Fonctionnalité**: Contenu dynamique selon la langue

## Intégrations tierces à prévoir

### 1. Email Service
- **Service recommandé**: SendGrid ou Mailgun
- **Usage**: Envoi d'emails de contact, confirmations de réservation
- **Configuration**: Templates email en 3 langues

### 2. Calendrier (optionnel)
- **Service recommandé**: Calendly API ou Google Calendar API
- **Usage**: Réservation de créneaux pour séances découverte
- **Fonctionnalité**: Synchronisation avec le calendrier de Sanaa

### 3. Analytics
- **Service**: Google Analytics 4
- **Événements à tracker**: 
  - Soumission formulaire contact
  - Clics CTA "Séance Découverte"
  - Navigation entre sections
  - Changement de langue

## Modèles MongoDB

### Contact
```javascript
{
  _id: ObjectId,
  name: String,
  email: String, 
  phone: String,
  language: String, // fr|de|ar
  subject: String,
  message: String,
  sessionType: String,
  status: String, // new|contacted|converted
  createdAt: Date,
  updatedAt: Date
}
```

### Booking
```javascript
{
  _id: ObjectId,
  name: String,
  email: String,
  phone: String,
  language: String,
  preferredDate: Date,
  preferredTime: String,
  confirmedDate: Date,
  sessionType: String,
  message: String,
  status: String, // pending|confirmed|completed|cancelled
  createdAt: Date,
  updatedAt: Date
}
```

### Newsletter
```javascript
{
  _id: ObjectId,
  email: String,
  language: String,
  subscribed: Boolean,
  subscribedAt: Date,
  unsubscribedAt: Date
}
```

### Testimonial
```javascript
{
  _id: ObjectId,
  name: String,
  role: String,
  location: String,
  image: String, // URL
  quote: String,
  category: String, // personal|business|maternity|leadership
  approved: Boolean,
  featured: Boolean,
  language: String, // fr|de|ar
  createdAt: Date
}
```

## Fonctionnalités frontend à connecter

### 1. Formulaire de contact (ContactSection.jsx)
- **Action**: Remplacer le mock `handleSubmit` par appel API
- **Validation**: Ajouter validation côté client
- **Feedback**: Messages de succès/erreur

### 2. Boutons CTA
- **Localisation**: Header, HeroSection, JourneySection, PricingSection
- **Action**: Redirection vers formulaire ou ouverture modal de réservation

### 3. Témoignages (TestimonialsSection.jsx)
- **Action**: Remplacer les données mockées par appel API
- **Fonctionnalité**: Pagination ou lazy loading si nombreux témoignages

### 4. Multilingue
- **Composant**: Header (language switcher)
- **Action**: Chargement dynamique du contenu selon la langue sélectionnée
- **Storage**: LocalStorage pour mémoriser la langue préférée

## Variables d'environnement requises

### Backend (.env)
```
# MongoDB
MONGO_URL=mongodb://localhost:27017/mindup

# Email Service
EMAIL_SERVICE_API_KEY=xxx
EMAIL_FROM=contact@mindup-coaching.com

# Security
JWT_SECRET=xxx
ADMIN_PASSWORD=xxx

# Calendrier (optionnel)
CALENDAR_API_KEY=xxx
```

### Frontend (.env)
```
REACT_APP_BACKEND_URL=http://localhost:8001
REACT_APP_GA_TRACKING_ID=xxx (optionnel)
```

## Migration des données mockées

1. **Témoignages**: Migrer les 4 témoignages vers MongoDB
2. **Contact Info**: Stocker en configuration backend
3. **Pricing**: Créer collection pour gérer les tarifs dynamiquement
4. **FAQ**: Créer collection avec support multilingue

## Tests à implémenter

### Backend
- Tests API pour tous les endpoints
- Validation des schémas de données
- Tests d'envoi d'emails

### Frontend  
- Tests d'intégration formulaires
- Tests de navigation
- Tests multilingues

## Déploiement

### Prérequis
- Configuration des services email
- Variables d'environnement de production
- Configuration SSL
- Optimisation des images

Cette structure garantit une intégration backend fluide tout en préservant l'expérience utilisateur sophistiquée du frontend.