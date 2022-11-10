Bonjour! Alors avant tout il faut connaître le système Ichimoku Kinko Hyo pour utiliser au mieux cet outil.

LE SCANNER "Ichimoku2022_Multithread.py"

Il faut que vous sachiez quel critère vous voulez appliquer dans votre recherche d'actifs. Par exemple vous pouvez rechercher selon le critère "le prix de l'actif passe au-dessus du nuage Ichimoku" dont vous utilisez l'option -gotc ("getting over the cloud").

Vous allez avoir une liste des actifs qui passent au-dessus de leur nuage Ichimoku et pour chacun d'eux une liste d'unités de temps sur lesquelles l'actif passe au-dessus de son nuage Ichimoku...

Déjà avec ça vous pouvez aller vérifier visuellement sur TradingView chaque actif et prendre une décision d'investir sur tel ou tel actif.

Toute cette partie est réalisée par le scanner (Ichimoku2022_Multithreaded.py) et le résultat d'un scan est écrit dans le répertoire "ScanResults".

Vous pouvez utiliser uniquement le scanner à intervalle régulier et ne vous arrêter qu'à cette utilisation (scanner le marché pour des actifs correspondant à un ou plusieurs critères Ichimoku et aller vérifier chaque actif détecté) ; Dans ce cas d'utilisation, ce que vous apporte l'outil est un gain de temps énorme (il va scanner des centaines voire des milliers d'actifs et vous informer de ceux qui correspondent aux critères que vous recherchez).

L'AGREGATEUR DE RESULTATS "analyze-scan-results.py"

L'agrégateur de résultats est utile dans une perspective plus avancée. Par exemple vous scannez le marché le 01/11, puis vous scannez à nouveau le marché le 02/11. Vous allez pouvoir, quelques jours après, par exemple le 05/11, lancer l'agrégateur de résultats et avoir un état des lieux de l'évolution de chaque actif détecté le 01/11 et 02/11 par rapport au moment présent.

L'agrégateur de résultats va pouvoir vous aider à faire des statistiques sur les différentes combinaisons détectées et d'identifier la meilleure. Bien sûr il faudra prendre en compte d'autres aspects extérieurs à ce que le système Ichimoku vous donne comme information, comme l'état du marché, les news etc...
