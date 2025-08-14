# L'Éclaireur IA - Export Design pour Canva

## Vue d'ensemble de l'application

**Nom de l'application :** L'Éclaireur IA  
**Tagline :** L'Éclaireur de la politique  
**Description :** Grâce à l'intelligence artificielle, comprendre la politique n'a jamais été aussi simple.

## Identité visuelle actuelle

### Logo et branding
- **Logo :** Icône ampoule (Lightbulb) 
- **Nom :** L'Éclaireur IA
- **Couleur principale :** Blanc sur gradient

### Palette de couleurs

#### Couleurs principales
- **Gradient principal :** Purple-600 → Pink-500 → Orange-400
- **Texte principal :** Blanc (#ffffff)
- **Texte secondaire :** Blanc à 90% d'opacité (#ffffff/90)

#### Couleurs par fonctionnalité
- **Agenda politique :** Orange-500 (#f97316)
- **Élections :** Purple-500 (#a855f7)
- **Programmes :** Green-500 (#22c55e)
- **Scanner :** Red-500 (#ef4444)

#### Système de design (CSS Variables)
```css
/* Couleurs de base */
--background: 0 0% 100%
--foreground: 222.2 84% 4.9%
--primary: 222.2 47.4% 11.2%
--secondary: 210 40% 98%
--muted: 210 40% 96%
--accent: 210 40% 96%

/* Mode sombre */
--background: 222.2 84% 4.9%
--foreground: 210 40% 98%
```

## Structure des pages

### Page d'accueil
- **Hero section** avec gradient de fond
- **4 cartes principales** avec icônes colorées
- **Section call-to-action** avec fond glassmorphism
- **Footer** simple

### 4 Fonctionnalités principales

1. **Agenda politique**
   - Icône : Calendar
   - Couleur : Orange
   - Description : "Les grandes réformes, lois et débats en cours à ne pas rater"

2. **Quelles prochaines élections ?**
   - Icône : Vote
   - Couleur : Purple
   - Description : "Anticipe les échéances électorales à venir"

3. **Comparer les programmes**
   - Icône : BarChart3
   - Couleur : Green
   - Description : "Découvre qui propose quoi, sur les sujets qui comptent pour toi"

4. **Décrypte un contenu**
   - Icône : Scan
   - Couleur : Red
   - Description : "Scanne un discours ou un article : obtiens un décryptage politique instantané"

## Effets visuels

### Glassmorphism
- **Cartes :** `bg-white/10 backdrop-blur-md border-white/20`
- **Effets hover :** `hover:bg-white/20`
- **Call-to-action :** `bg-white/10 backdrop-blur-md border-white/20`

### Animations
- **Hover sur icônes :** Scale 110% avec transition 300ms
- **Transition générale :** `transition-all duration-300`

### Boutons
- **Primaire :** Fond blanc, texte purple-600
- **Outline :** Transparent avec bordure blanche
- **Formes :** Coins arrondis (rounded-full pour certains)

## Typographie

### Hiérarchie
- **H1 Hero :** 4xl/5xl/6xl selon l'écran, font-bold
- **H2 :** 2xl/3xl, font-bold
- **Titres cartes :** text-lg, font-semibold
- **Corps de texte :** text-lg/xl selon le contexte

### Responsive
- **Mobile :** text-4xl
- **Tablet :** text-5xl
- **Desktop :** text-6xl

## Layout et espacement

### Grid system
- **Page d'accueil :** grid md:grid-cols-2 lg:grid-cols-4
- **Container :** max-width centré avec padding

### Espacements
- **Padding général :** px-4 py-8
- **Marges sections :** mb-16, mt-20
- **Cards padding :** p-6

## Composants clés

### Cards
- **Style :** Glassmorphism avec bordures subtiles
- **Structure :** Header + Content
- **Interactions :** Hover effects avec scale

### Buttons
- **Variantes :** Primary, Outline, avec icônes
- **Tailles :** sm, default, lg
- **États :** Normal, Hover, Focus

## Message et positionnement

### Promesse principale
"Comprendre la politique n'est pas réservé aux experts."

### Valeurs
- **Simplicité :** "Simple et résumé"
- **Accessibilité :** "Chacun peut s'y retrouver"
- **Démocratie :** "La démocratie ne fonctionne que si chacun peut s'y retrouver"

### Ton
- Bienveillant et accessible
- Pédagogique sans être condescendant
- Moderne et innovant

## Besoins d'amélioration design

### Points à optimiser avec Canva
1. **Logo professionnel** : Remplacer l'icône ampoule simple
2. **Illustrations personnalisées** : Pour chaque fonctionnalité
3. **Iconographie cohérente** : Style unifié pour toutes les icônes
4. **Éléments graphiques** : Motifs, formes géométriques
5. **Visuels explicatifs** : Schémas pour expliquer le fonctionnement
6. **Assets pour réseaux sociaux** : Formats adaptés
7. **Graphiques et infographies** : Pour présenter les données politiques

### Style souhaité
- **Moderne et épuré**
- **Accessible et inclusif**
- **Couleurs vives mais élégantes**
- **Formes arrondies et douces**
- **Effet de profondeur subtil**

## Technologies utilisées
- **Framework :** React + TypeScript
- **Styling :** Tailwind CSS
- **Components :** shadcn/ui
- **Icons :** Lucide React
- **Animations :** CSS transitions natives

---

*Document généré pour faciliter la collaboration avec Canva sur l'amélioration du design de L'Éclaireur IA*