# Configurer Nano Banana dans Claude Cowork

{% hint style="info" %}
Configurer Nano Banana dans Claude Cowork consiste à relier une skill ou un plugin, ajouter votre clé API Google AI Studio, puis choisir un dossier de travail. Une fois ces éléments en place, Cowork peut générer et sauvegarder vos miniatures automatiquement.
{% endhint %}

La configuration initiale prend environ 20 à 30 minutes. Une fois faite, vous n'avez plus à y toucher.

{% hint style="warning" %}
**Point d'attention :** Ne négligez ni la clé API ni le dossier de travail sélectionné. Si l'un des deux manque ou est mal configuré, Cowork ne pourra pas générer ou sauvegarder correctement vos miniatures.
{% endhint %}

***

## Prérequis

Avant de commencer, vérifiez que vous avez :

* **Claude Pro ou Max** avec accès à Cowork (Cowork n'est pas disponible sur le plan gratuit)
* **Claude Desktop** installé sur votre ordinateur ([claude.ai/download](https://claude.ai/download))
* **Une clé API Google AI Studio** (voir Partie 2, Chapitre 1 pour l'obtenir)
* **Un dossier de travail** sur votre ordinateur où vous souhaitez que Cowork dépose les miniatures générées

***

## Option A — Via la skill Nano Banana 2 (recommandé pour débutants)

La skill Nano Banana 2 est un fichier Markdown qui donne à Claude des instructions persistantes sur comment utiliser Nano Banana. Des skills préconstruites sont disponibles sur GitHub.

{% stepper %}
{% step %}
#### Créer votre dossier de skills Cowork

Dans Claude Desktop, allez dans **Paramètres** (icône engrenage) → **Skills**. Notez le chemin vers votre dossier de skills — ou créez-en un si demandé.

Sur Windows, il se trouve typiquement dans : `C:\Users\[votre nom]\AppData\Roaming\Claude\skills\`
{% endstep %}

{% step %}
#### Télécharger la skill Nano Banana

Rendez-vous sur [github.com/kkoppenhaver/cc-nano-banana](https://github.com/kkoppenhaver/cc-nano-banana) ou [github.com/kingbootoshi/nano-banana-2-skill](https://github.com/kingbootoshi/nano-banana-2-skill).

Téléchargez le fichier `.md` de la skill et placez-le dans votre dossier de skills.

**Alternative :** Créez manuellement un fichier `nano-banana-skill.md` dans votre dossier de skills avec ce contenu :

```markdown
# Nano Banana 2 Image Generation Skill

You have access to Nano Banana 2 (Gemini 3.1 Flash Image) for generating images.

## When to use
Use this skill when the user asks to generate any image, illustration, or visual.

## How to generate
Use the Google AI Studio API endpoint with your configured API key.
- Model: gemini-3.1-flash-image-preview
- Endpoint: https://generativelanguage.googleapis.com/v1beta/models/gemini-3.1-flash-image-preview:generateContent

## Output
Always save generated images to the user's designated output folder.
Always generate in 16:9 format for YouTube thumbnails unless otherwise specified.
```
{% endstep %}

{% step %}
#### Configurer la clé API dans Cowork

Dans Claude Desktop → **Paramètres** → **Connecteurs** → **Variables d'environnement**, ajoutez :

* Nom : `GOOGLE_AI_STUDIO_API_KEY`
* Valeur : votre clé API Google AI Studio

Claude Cowork pourra maintenant accéder à l'API Nano Banana 2.
{% endstep %}

{% step %}
#### Sélectionner votre dossier de travail

Ouvrez une nouvelle session Cowork. Cliquez sur **"Travailler dans un dossier"** (ou "Work in a folder") et sélectionnez le dossier où vous souhaitez recevoir vos miniatures générées.

Par exemple : `Documents/Miniatures YouTube/`

Cowork aura accès à ce dossier pour y sauvegarder les images.
{% endstep %}

{% step %}
#### Tester la configuration

Dans la session Cowork, tapez cette commande de test :

> "Génère une image de test : un fond bleu uni avec le texte 'TEST OK' en blanc, format 16:9."

Si l'image est générée et sauvegardée dans votre dossier → configuration réussie.
{% endstep %}
{% endstepper %}

***

## Option B — Via le plugin Nano Banana (utilisateurs avancés)

Si vous avez Claude Desktop avec les plugins activés, vous pouvez installer un plugin Nano Banana directement depuis la marketplace de plugins Claude.

1. Dans Claude Desktop → **Plugins** → rechercher "Nano Banana" ou "Image Generation"
2. Installer le plugin
3. L'authentifier avec votre clé API Google AI Studio
4. Le plugin apparaît comme un outil disponible dans toutes vos sessions Cowork

L'avantage du plugin sur la skill : le plugin apparaît dans l'interface de manière plus intégrée et peut être utilisé depuis n'importe quelle session sans avoir à sélectionner un dossier particulier.

***

## Résolution des problèmes courants

{% tabs %}
{% tab title="L" %}
**Vérifiez :**

1. Que votre clé API est correctement configurée (pas d'espace avant/après)
2. Que votre compte Google AI Studio est actif et que le modèle `gemini-3.1-flash-image-preview` est disponible dans votre région
3. Que vous n'avez pas dépassé le quota gratuit journalier (1 500 requêtes/jour)

Si le problème persiste, testez votre clé API directement sur [aistudio.google.com](https://aistudio.google.com).
{% endtab %}

{% tab title="Cowork ne trouve pas la skill" %}
Vérifiez que le fichier `.md` de la skill est bien dans le dossier de skills — pas dans un sous-dossier. Le chemin exact dépend de votre configuration : vous pouvez le vérifier dans Paramètres → Skills de Claude Desktop.

Redémarrez Claude Desktop après avoir ajouté une nouvelle skill.
{% endtab %}

{% tab title="Les images sont sauvegardées mais au mauvais endroit" %}
Vérifiez que vous avez bien sélectionné votre dossier de travail en début de session Cowork (le dossier sélectionné est affiché dans la barre de statut de Cowork). Si vous ne l'avez pas sélectionné, Cowork sauvegarde dans un dossier temporaire.
{% endtab %}
{% endtabs %}

***

## Ce que Cowork peut faire une fois configuré

Une fois la configuration terminée, Cowork peut :

* Générer une miniature à partir d'un titre de vidéo (en construisant automatiquement le prompt SLCT)
* Générer plusieurs variantes d'une même miniature pour A/B testing
* Adapter le style visuel à votre charte graphique (si vous lui donnez des exemples de référence)
* Sauvegarder les miniatures directement dans votre dossier YouTube organisé par date ou par vidéo
* Vous proposer des alternatives si le premier résultat ne convient pas

Tout cela sans que vous ayez à écrire un seul prompt technique.
