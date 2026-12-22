# Liste de tâches et erreurs réseau

Cette application de cours permet de cocher ou de supprimer une tâche dans Flutter et transmet la modification à une API.

## Ce que j’ai appris

J’ai appris à conserver l’état précédent avant de modifier l’écran. Si la requête échoue, je peux rétablir la valeur de la case ou réinsérer la tâche dans la liste.

## Deux cas dans le code

Dans [lib/main.dart](lib/main.dart), la mise à jour par `PATCH` mémorise la valeur précédente de la case. La suppression par `DELETE` garde une copie de la tâche afin de la réajouter à la liste en cas d’erreur.

Pour essayer l’application, choisir une API de test dans `lib/main.dart` et utiliser des tâches fictives. Avec le SDK Flutter et un appareil ou un émulateur, lancer `flutter pub get` puis `flutter run`.
