# Markdown pour la contribution au cours (guideline)
*last update 2017-08-17*

Le cours en repris au format markdown.
Si vous voulez y contribuer voilà les bases du markdown pour le faire.

---

## Les entêtes

On réalise des titres d’entêtes avec le dièse (*hash tag*) `#`
# `# Titre principale`
## `## Titre secondaire`
### `### Titre 3`
#### `#### etc...`

Des ancres sont créées automatiquement au niveau des titres donc
`# Mon titre génial` créera une id "mon-titre-génial"
On peut l'utiliser comme cela: `[aller à ma section génial](#mon-titre-génial)`
*C'est très pratique pour une table des matières*


## Les liens

Les liens externes ou internes sont réalisées comme suit: `[Text visible du lien](http://www.domain.com)`
*github crée automatiquement un lien lorsqu'il reconnait une adresse internet cependant nous nous efforcerons de créer le liens de façon explicite pour une interopérabilité du document créé*

**liens vers un email**
`[formateur@cepegralabs.be](mailto:formateur@cepegralabs.be)`

**ancres internes**
`[ancre](#id-dans-la-page)`


## La mise en forme

### L'italique ou emphase
On entoure le texte à mettre en italique d'une simple astérisque `*`
```
Dans ce texte *ces mots sont en italique*
```
sera rendu comme ceci
Dans ce texte *ces mots sont en italique*


### Le gras - important
On entoure le texte à mettre en gras d'une double astérisque `**`
```
Dans ce texte **ces mots sont en gras**
```
sera rendu comme ceci
Dans ce texte **ces mots sont en gras**


### Le soulignement
Il n’existe pas de code markdown pour le soulignement il faut donc incorporer du code html `<u>mon texte souligne</u>`
```
dans ce texte <u>ces mots sont soulignés</u>
```
sera rendu comme ceci
dans ce texte <u>ces mots sont soulignés</u>


### code

**bloc de code**

un bloc de code est encadré par un triple guillemet inversé `    ```    ` 
```
    ```
    ceci est un bloc de code
    ```
```
sera rendu comme ceci
```
ceci est un bloc de code
```

**code en ligne**

une commande ou une partie de code en ligne sera entouré de guillemets inversé simple *backtick* `    `    `
```
ceci est `une commande` incorporée dans le texte
```
sera rendu comme ceci
ceci est `une commande` incorporée dans le texte


## Les listes

**liste non ordonnées**
```
- ceci est
- une liste 
- non ordonnée
```
sera rendu comme ceci
- ceci est
- une liste 
- non ordonnée

**listes ordonnées**
```
1. ceci est
1. une liste
1. très ordonnée
```
sera rendu comme ceci
1. ceci est
1. une liste
1. très ordonnée

*la numérotation est gérée automatiquement*


## Les images

![caption](chemin-de-l-image) 
par convention les images nécessaires seront contenues dans un dossier `docs`
les chemins relatifs seront donc du type
`![caption](docs/nom-de-l-image.extention)`
attention au niveau du chemin ne pas commencer par un `/`

## Les citations
Les bloques de commentaires sont créé par le signe supérieur `>`

> Here's to the crazy ones, the misfits, the rebels, the troublemakers, the round pegs in the square holes... the ones who see things differently -- they're not fond of rules... You can quote them, disagree with them, glorify or vilify them, but the only thing you can't do is ignore them because they change things... they push the human race forward, and while some may see them as the crazy ones, we see genius, because the ones who are crazy enough to think that they can change the world, are the ones who do.
> — Steve Jobs

## Le séparateur horizontal

On crée un séparateur horizontal avec un triple tiret `---`
```
---
```
sera rendu comme ceci
 ---

