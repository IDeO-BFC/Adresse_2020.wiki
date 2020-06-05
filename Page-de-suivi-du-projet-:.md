Cette page présente la structure des actions pour le projet Adresse 2020.

# Aculturation
- [ ] Page Actualité : page décrivant les enjeux de l’adresse et résumé des actions au national et description du processus d’alimentation de la BAN
- [ ] MOOC Adresse (reste semaine 3,4)

***

# Les bases de données
## BAN : Base Adresse Nationale, plusieurs producteurs  
Une adresse, plusieurs positions. Une adresse, plusieurs lignes.

## BAL : Base Adresse locale
BAL : pas d'attribut de type de localisation. Unicité une adresse, une ligne.

***

# Les outils
Revue simpliste des deux outils. La remontée dans la Base Adresse Nationale est similaire.
## Outil Etalab : 
### Avantages
> * gestion de la Base Adresse Locale en autonomie
> * ergonomie pour la création de voie, et d'adresses
> * publication authentifiée France Connect simplifiée

### Inconvénient (à détailler, consolider)
> * Approche "distruptive", l'outil est très bien pour des technophiles.... mais pas pour tous.
> * Gestion de fichier par la commune à faire.

## Guichet IGN :
### Avantages
> * Outil expert, gestion de projet d'adressage sous forme de cartes
> * publication authentifiée France Connect simplifiée

### Inconvénient (à détailler, consolider)
> * Outil expert (à maitriser)
> * Formation nécessaire


***

# Analyses
### Méthode Analyse BAN
Script d’analyse R  
**Reproductible semi-automatiquement**  
Basé sur des données ouvertes Base Adresse Nationales pour les huits départements  
Basé sur des logiciels libres (R, PostgreSQL, Postgis, Qgis)  
Méthodes du script : 
1. télécharger les données ouvertes BAN des 8 départements
2. Compiler un gros tableau
3. Dédoublonne, filtre pour ne garder la meilleure position par adresse
4. Créer des calcules tables intermédiaires (table région, table départements, table epci)
5. Créer des graphes pour [région et département](https://github.com/IDeO-BFC/Adresse_2020/blob/master/page1.png) , [epci](https://github.com/IDeO-BFC/Adresse_2020/blob/master/page3_epci.png), [commune](https://github.com/IDeO-BFC/Adresse_2020/blob/master/page2_commune.png)
creer une couche d'analyse  
valorisée dans une [Carte interactive du portail](https://cartes.ternum-bfc.fr/?config=apps/gip-territoires-numeriques-bfc/adresses-qualite-et-typage.xml#)
> méthode : pourcentage nombre d'adresses localisées à l'entrée du batiment / nombre totale d'adresse de la commune.  
> discrétisation par seuils naturels
  

[Une carte en points en présente (A4)](https://github.com/IDeO-BFC/Adresse_2020/blob/master/A4%20paysage.jpg)  
> pour identifier les territoires les moins précis

- [X] Publié à la libre réutilisation (github, licence MIT)
- [ ] en cours de consolidation  


###  Méthode Géosiren
- [ ] méthode pas encore définie
  

***

Reste à faire
- [ ] Documents de partenariat avec les relais locaux, acteurs.

- [ ] Retour sur l’expérimentation dans les territoires peu avancés
