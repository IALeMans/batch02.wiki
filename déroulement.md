viennoiseries + jus orange 
support papier et lien

1| accueil 9h15-9h30 +

2| tour de présentation : qui je suis, ce que je fais, pourquoi je suis là ou ce que j'attends de la master class
+ setup wxfi
- VPO 
- participants
- team ialemans
- team IMIE
9H50

3| déroulement de la journée, setup wifi
10H

4| Overviews : annoncé regles du jeu
- IA / ML-DL
- Apprentissage supervisé, non supervisé, par renforcement + youtube mario, jeux atari
- Entrainement [concept]
- Cas d'usage : Classification, Prediction, "Interaction" et "Compréhension"
- La fin du fantasme : la machine n'a pas d'autonomie au sens philosophique du terme. Les datascientists lui transfèrent une expérience, aussi imparfaite que la leur.
- Black Box
10H30

5| Échanges : ce que vous en feriez dans votre job
sinon, à quelle opération courante réalisée par un humain en moins de 5 sec et très repetitive
10h45

6| Data Data Data
- data driven, data assisted
- datas et humains > algos => jeu de go, humain battus, mais humains gagnent quand ils s'entrainent avec la machine. machine + humain meilleur à detection cancer que humain ou machine seul.
- cycle de préparation data (inspiration udemy)
11H00

Pause 15'

11h15->12h30
7| TP + setup AWS
- topo jupyter (serveur web + quelques commandes papier) + python + AWS et GPU [c'est quoi, comment ça marche]
 regle du jeu du TP
10'

- scénario : service administratif, reçoit mails avec PJ incluses dont Papiers ID [fonctionne aussi avec une app self care]
- objectif : gagner du temps sur la modération. passer d'une activité répétitive sans "amélioration" à "entrainement itératif du système"
5'

- stratégie de démarrage : acquiert datas puis on améliore
- notre préparation des données + visu collective des données [python notebook]
standardisation taille et format images, doublons à eliminer, image KO (taille trop petite), 
- préparation corpus : training et test set [python notebook] + visu
30'

- entrainement et évaluation du modèle [python notebook => lesson 1]
30'
! => variation batch size, nb iter, learning rate, HyperParametersOptimization

DEJEUNER 12h30-13h30 [ou plus tot] + reseautage

CONSOLIDATION du TP 5'

- ce qu'on peut faire de plus sur modele CNN : multilabelling, heatmap, detection objet, "description contenu" 10'
- passer en mode productif (inspiration tensorflow serve) 5'
- google vision API (sujets complets ultra complexes mais industrialisés, pas capacité à le construire seul, gagner du temps | spécialiser avec données persos) 15' [COMPLETER + montrer exemples supplémentaires + ouvrir sur autres sujets ]
35'

8| échanges 2 : 
vos sources de données dispo + prise de conscience des données dispo non exploitées
OU review échange 1
15'

9| Qu'avez-vous appris 
Feedbacks + recommandations
10'

14h30

30' break before final conférence + reseautage
==================================

9| MNIST - CNN (si temps dispo)

10| HPO vs Meta Learning (si temps dispo)
https://medium.com/intuitionmachine/deconstructing-deep-meta-learning-77f08d7e5a97
https://medium.com/mlreview/generalizing-from-few-examples-with-meta-learning-25dbcea94564



https://medium.com/intuitionmachine
https://codeburst.io/understanding-few-shot-intelligence-as-a-meta-learning-problem-7823a4cd4a0c
9| autres usages ML : NLP, Timeseries, Recommanders systems, Translation [se former avec neuralia.co]

[- principe théorique : base de l'entrainement (random init, pas de connaissance, amélio itérative) [gif illustratifs apprentissage atari / mario], base de la classification [catégories + cas ratés + threshold], que fait un algo apprenant, stat, training et validation set, overfit*underfit, faux positif, prévoir l'erreur dans le processus métier + CNN]