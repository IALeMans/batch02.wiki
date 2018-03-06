Welcome to the batch02 wiki!

# objectifs master class
* scénario : service administratif, documents clients en entrée (pj mail), prétraiter les entrées
* gagner du temps lors de l'étape de modération + les modérateurs participent à l'amélioration du modèle en detectant nouveaux cas
* principe theorique : base de l'entrainement (random init, pas de connaissance, amélio itérative) [gif illustratifs apprentissage atari / mario], base de la classification [catégories + cas ratés + threshold], que fait un algo apprenant, stat, training et validation set, overfit*underfit, faux positif, prévoir l'erreur dans le processus métier
* data préparation : documenter et expliquer notre propre préparation (story telling) + métriques, amorcer la pompe et amélioration itérative, dataset training, test et validation [le pourquoi]
* classification : entrainement et evaluation du modele
* passer en prod [tuto tensorflow daily upgrade]
* élargir autres cas usages [+ se former avec neuralia.co]

* https://becominghuman.ai/almost-any-image-classification-problem-using-pytorch-i-am-in-love-with-pytorch-26c7aa979ec4
* http://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html
* >> fast.ai CNN

# prépa datasets
## sources : to be balanced!
downloadés : todo = nettoyage + resize
* carte identité 
* permis de conduire
* titre de séjour
* carte bancaire (bruit)

to download :
* passeports : tous pays [pages interieures] : Antoine
* carte étudiant, carte mutuelle, carte chasse, carte européenne assurance maladie : JB
* autres : documents précédents qualité médiocre (mal cadrés, effacés, qualité basse) + portraits, couverture magazine, carte étudiant, carte mutuelle, carte chasse, carte européenne assurance maladie, carte bancaire, "bruit" «Vincent»

==> à déposer/récupérer sur https://famille-mairesse.fr/nextcloud/index.php/s/5uC0RifEMdCnsUG

## préparation de données 
* dedoublonnage images «Augustin»
* retailler images addon «Augustin» [imagemagick] [demo en python] objectif 300x300

## dépot sur NAS

# objectif mardi 13 : 
* dataset clean [augustin]
  - infériuer à 4ko
  - not jpg, jpeg, png, bmp, gif
* librairies fonctionnelles fastai CNN 2018 [vincent]
  - check quel format en entrée pour harmoniser les formats
  - https://github.com/fastai/fastai/blob/master/courses/dl1/