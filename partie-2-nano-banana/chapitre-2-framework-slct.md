# Le framework SLCT — écrire des prompts qui fonctionnent

{% hint style="info" %}
Le framework SLCT est une structure simple en quatre parties pour écrire des prompts d'image plus précis. Il fonctionne parce qu'il retire l'ambiguïté et donne au modèle exactement les informations utiles pour composer une miniature.
{% endhint %}

La différence entre un prompt qui produit une miniature professionnelle et un prompt qui produit n'importe quoi, c'est la structure.

Les utilisateurs qui obtiennent des résultats cohérents avec Nano Banana 2 ne devinent pas leurs prompts. Ils suivent un framework. Le plus efficace pour les miniatures YouTube est le **framework SLCT**.

{% hint style="success" %}
Avec un prompt SLCT bien construit, vous pouvez obtenir dès le départ une miniature 16:9 avec un visage lisible, un texte bien placé et une composition exploitable sans retouche. C'est le type de résultat qui réduit fortement les essais inutiles.
{% endhint %}

***

## Le framework SLCT

SLCT signifie : **S**ujet — **L**umière — **C**améra — **T**exte/Détails.

C'est une structure en quatre parties qui couvre exactement ce dont un modèle d'image a besoin pour générer une composition intentionnelle plutôt qu'aléatoire.

***

### S — Sujet

**Ce que c'est :** Le personnage ou l'objet principal de l'image, avec son contexte et son état émotionnel.

**Ce qu'on précise :**

* Qui (description du personnage, âge approximatif, style)
* Quoi (l'action ou la pose)
* Émotion (exagérée, lisible, évocatrice)
* Contexte (environnement simple ou vide)

**Exemples :**

* ❌ Faible : `a man looking surprised`
* ✅ Fort : `a 35-year-old man in a suit, jaw dropped in extreme shock, eyes wide open, white background`

***

### L — Lumière

**Ce que c'est :** La qualité et la direction de la lumière dans l'image.

**Ce qu'on précise :**

* Type de lumière (studio light, natural daylight, dramatic rim light, neon glow)
* Direction (front-lit pour les visages nets, side-lit pour le dramatisme)

**Impact :** La lumière détermine le contraste et la lisibilité du sujet sur le fond.

**Exemples :**

* ❌ Faible : _(rien de précisé — le modèle choisit)_
* ✅ Fort : `bright studio lighting, front-lit, clean white light on face`

***

### C — Caméra

**Ce que c'est :** Le cadrage et l'angle de vue simulé.

**Ce qu'on précise :**

* Distance (close-up / portrait crop, medium shot, wide shot)
* Angle (eye level, slightly low angle pour l'impact, Dutch tilt pour la tension)
* Profondeur de champ (shallow depth of field pour isoler le sujet, deep focus pour les scènes larges)

**Impact :** Le cadrage détermine la quantité d'espace disponible pour le texte et la lisibilité du sujet en petit format.

**Exemples :**

* ❌ Faible : `portrait`
* ✅ Fort : `close-up portrait, slightly low angle, shallow depth of field, subject on left side of frame`

***

### T — Texte/Détails

**Ce que c'est :** Le texte à intégrer dans l'image (si applicable) et les détails techniques finaux.

**Ce qu'on précise :**

* Texte exact à afficher (entre guillemets, pour éviter les erreurs)
* Style typographique (bold, impact font, white with black outline)
* Emplacement dans le cadre (right side, bottom, top)
* Format et résolution (`16:9 aspect ratio, 4K resolution, YouTube thumbnail`)

**Exemples :**

* ❌ Faible : `add text "amazing" on the image`
* ✅ Fort : `bold white text with black outline reading "IMPOSSIBLE" on the right side, impact style font, 16:9 aspect ratio, 4K, YouTube thumbnail format`

***

## Exemple de prompt SLCT complet

**Thème de la vidéo :** "J'ai essayé de vivre sans smartphone pendant 30 jours"

**Prompt SLCT :**

```
A 30-year-old man with messy hair, looking at the camera with an expression of pure relief
and disbelief, hands raised slightly in surrender gesture. Bright warm natural daylight,
front-lit. Close-up portrait, eye level, subject positioned on the left third of the frame,
shallow depth of field with blurred warm orange background. Bold white text with black stroke
reading "30 JOURS" on the upper right, secondary text "SANS SMARTPHONE" in slightly smaller
bold white below. 16:9 aspect ratio, 4K resolution, YouTube thumbnail format.
```

**Ce que ce prompt fait :**

* Il place le sujet à gauche → espace pour le texte à droite
* Il précise l'émotion → visage expressif, lisible en petit
* Il spécifie la lumière → contraste propre sur le fond
* Il donne le texte exact et le placement → pas d'erreur typographique
* Il confirme le format → pas de recadrage à faire

***

## Le taux de réussite selon la structure

Des tests indépendants comparant des prompts structurés (SLCT) et non structurés montrent :

* **Prompt non structuré :** 30–40 % de résultats utilisables sans retouche
* **Prompt SLCT complet :** 85–90 % de résultats utilisables sans retouche

La différence vient de la précision donnée au modèle. Nano Banana 2 est puissant — mais il interprète l'ambiguïté à sa façon. Le framework SLCT élimine l'ambiguïté.

***

## Prompts en anglais ou en français ?

Les tests montrent que les prompts en **anglais** donnent des résultats légèrement supérieurs pour les descriptions visuelles. Cela vient des données d'entraînement du modèle (majoritairement en anglais pour les descriptions d'image).

Pour le texte à afficher dans l'image, vous pouvez utiliser votre langue cible — Nano Banana 2 rend correctement les textes courts en français.

**Recommandation pratique :** Prompt en anglais pour la description visuelle, texte à afficher dans la langue de votre audience.

{% hint style="info" %}
**Dans Claude Cowork :** Vous n'aurez pas à écrire manuellement des prompts SLCT pour chaque vidéo. Dans la Partie 3, vous verrez comment configurer Claude pour qu'il génère automatiquement le prompt SLCT à partir du titre et du résumé de votre vidéo.
{% endhint %}
