# Générer votre première miniature de A à Z

{% hint style="info" %}
Ce workflow suit quatre étapes simples : donner le contexte de la vidéo, générer des variantes, affiner le résultat, puis exporter la miniature finale. Claude Cowork orchestre l'ensemble avec Nano Banana 2 pour vous éviter les manipulations manuelles.
{% endhint %}

Le workflow complet prend 5 à 10 minutes par vidéo. Voici comment il fonctionne en pratique.

{% hint style="success" %}
À la fin du workflow, vous obtenez une ou plusieurs miniatures 16:9 en 4K, déjà prêtes à être uploadées et comparées. Vous repartez aussi avec un prompt réutilisable pour les prochaines vidéos.
{% endhint %}

***

## Le workflow en 4 étapes

{% stepper %}
{% step %}
#### Donner le contexte de votre vidéo à Cowork

Ouvrez une session Cowork avec votre dossier YouTube sélectionné. Donnez à Claude les informations de base sur votre vidéo :

**Exemple de message de départ :**

> "Je dois créer une miniature pour une vidéo YouTube intitulée '\[votre titre]'. La vidéo parle de \[résumé en 1-2 phrases]. Mon audience est \[description : jeunes entrepreneurs, passionnés de tech, créateurs de contenu, etc.]. Le ton de ma chaîne est \[professionnel / décontracté / pédagogique / dramatique]. Génère 2 variantes de miniature."

Claude va analyser ces informations, construire le prompt SLCT adapté, et appeler Nano Banana 2.
{% endstep %}

{% step %}
#### Revoir et affiner

Claude vous présente les miniatures générées et le prompt SLCT utilisé. Si le résultat ne vous convient pas entièrement, vous pouvez demander des ajustements précis :

* **Émotion :** "L'expression est trop neutre. Rends-la plus choquée, plus exagérée."
* **Texte :** "Change le texte à droite pour 'JAMAIS' en rouge vif."
* **Composition :** "Mets le personnage à droite et le texte à gauche."
* **Couleurs :** "Le fond est trop sombre. Essaie un fond orange vif."

Chaque ajustement prend 5 secondes. Vous pouvez itérer autant que nécessaire.
{% endstep %}

{% step %}
#### Générer avec votre propre visage (optionnel)

Si votre miniature doit inclure votre visage (recommandé pour les chaînes personnelles — cela augmente le CTR de 15 à 30 % sur les chaînes éducatives), vous pouvez utiliser une photo de référence :

> "Utilise cette photo comme référence de visage pour le personnage principal de la miniature." \[joindre la photo]

Nano Banana 2 utilise la photo comme référence de style et de ressemblance. Le résultat n'est pas toujours parfait à 100 %, mais donne une base que vous pouvez affiner.

**Alternative :** Générer la miniature sans visage (objet, scène, concept abstrait) — fonctionne très bien sur certaines niches (finance, technologie, productivité).
{% endstep %}

{% step %}
#### Exporter et uploader sur YouTube

Une fois la miniature validée, elle est sauvegardée dans votre dossier de travail au format PNG ou JPEG en 4K.

Pour l'uploader sur YouTube : allez dans YouTube Studio → votre vidéo → Miniature personnalisée → choisir le fichier → enregistrer.

Conseil : Nommez vos fichiers avec le titre de la vidéo et la date (`2026-03-miniature-v1.png`) pour retrouver facilement vos variantes lors des A/B tests.
{% endstep %}
{% endstepper %}

***

## Template de message complet pour Cowork

Voici le message type à utiliser pour chaque nouvelle vidéo. Copiez-le et adaptez-le :

```
Je dois créer une miniature YouTube pour la vidéo suivante :

- Titre : [TITRE DE LA VIDÉO]
- Résumé : [1-2 PHRASES SUR LE CONTENU]
- Audience cible : [DESCRIPTION DE L'AUDIENCE]
- Ton de la chaîne : [PROFESSIONNEL / DÉCONTRACTÉ / ÉDUCATIF / DRAMATIQUE]
- Couleurs dominantes de ma charte : [EX : ORANGE ET NOIR / BLEU ET BLANC]
- Format texte préféré : [TEXTE COURT EN GROS / TEXTE + SOUS-TITRE / SANS TEXTE]

Génère 2 variantes de miniature en format 16:9, 4K, optimisées pour un fort CTR.
Utilise le framework SLCT pour construire le prompt.
Sauvegarde les images dans mon dossier de travail.
```

***

## Exemples de résultats selon la thématique

<details>

<summary>Chaîne Finance personnelle</summary>

**Vidéo :** "J'ai économisé 10 000€ en 6 mois avec cette méthode"

**Ce qui fonctionne :**

* Fond vert vif (couleur argent)
* Texte "10 000€" en très grand, blanc, avec ombre noire
* Visage avec expression de satisfaction / légèreté
* Sous-texte "EN 6 MOIS" plus petit en dessous

**Prompt Cowork :**

> "Miniature Finance. Titre : J'ai économisé 10 000€ en 6 mois. Ton : inspirant, accessible. Couleurs : vert vif et blanc. Texte principal : 10 000€. 2 variantes."

</details>

<details>

<summary>Chaîne Tech / IA</summary>

**Vidéo :** "Cette IA fait le travail de 3 employés — et elle est gratuite"

**Ce qui fonctionne :**

* Fond sombre (noir ou bleu foncé) avec effets lumineux (style tech)
* Robot ou interface IA en focal
* Texte "GRATUIT" en rouge ou orange — contraste fort
* Expression de surprise sur un visage humain à gauche

**Prompt Cowork :**

> "Miniature Tech/IA. Titre : IA fait le travail de 3 employés. Fond : dark tech avec effets lumineux bleus. Accent couleur : rouge vif sur le mot GRATUIT. Style : dramatique. 2 variantes."

</details>

<details>

<summary>Chaîne Lifestyle / Développement personnel</summary>

**Vidéo :** "J'ai arrêté les réseaux sociaux pendant 90 jours — voilà ce qui s'est passé"

**Ce qui fonctionne :**

* Fond neutre (blanc ou beige) — contraste avec les miniatures saturées de la niche
* Visage détendu, expression de soulagement / libération
* Texte "90 JOURS" en très grand, suivi de "SANS RÉSEAUX" en dessous
* Style épuré, pas chargé

**Prompt Cowork :**

> "Miniature lifestyle. Titre : 90 jours sans réseaux sociaux. Ambiance : libération, légèreté. Fond : blanc épuré. Texte : 90 JOURS. Style minimaliste, fort contraste. 2 variantes."

</details>

***

## Ce que fait Cowork en arrière-plan

Ce que Claude exécute quand vous lui donnez votre message de départ :

1. Il analyse le titre et le contexte pour identifier l'émotion principale et le point focal visuel
2. Il construit le prompt SLCT adapté (en anglais, pour Nano Banana 2)
3. Il appelle l'API Google AI Studio avec ce prompt et les paramètres de format
4. Il récupère l'image générée
5. Il la sauvegarde dans votre dossier de travail avec un nom descriptif
6. Il vous présente l'image et le prompt utilisé (pour que vous puissiez l'ajuster)

Chaque étape prend quelques secondes. L'ensemble du processus prend moins de 30 secondes.

{% hint style="success" %}
**Conseil d'efficacité :** Créez un projet Cowork dédié "Miniatures YouTube" avec votre charte graphique déjà configurée (couleurs, style, audience). Chaque nouvelle session repart de cette base — vous gagnez encore 2 minutes par miniature.
{% endhint %}
