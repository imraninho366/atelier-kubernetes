# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** Wiran Imran
**Groupe :** RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds : `server-0` = control plane (pilote le cluster), `agent-0` et `agent-1` = workers (font tourner les pods).
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > 4 conteneurs : les 3 nœuds + le load balancer `serverlb`. Un nœud k3d = un conteneur Docker qui fait tourner k3s.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Un Deployment, un ReplicaSet et un Pod. (Le Service vient de `kubectl expose`.)
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Un nouveau pod a été recréé tout de suite : le ReplicaSet maintient le nombre de réplicas demandé.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, le conteneur est éphémère : le nouveau pod repart de l'image d'origine.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Il était connecté à un pod précis ; ce pod supprimé, le tunnel est coupé.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `create` = impératif (crée, échoue si ça existe). `apply` = déclaratif (on décrit l'état voulu dans un YAML, relançable à volonté).
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Il choisit les pods (par label) qui reçoivent le trafic. Sans pod correspondant, le Service n'a aucun endpoint et ne répond pas.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                  READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
   site-7585875f-4bk9v   1/1     Running   0          37m   10.42.2.8   k3d-lab-agent-0    <none>           <none>
   site-7585875f-grmfs   1/1     Running   0          37m   10.42.1.7   k3d-lab-server-0   <none>           <none>
   site-7585875f-zg2fp   1/1     Running   0          37m   10.42.0.8   k3d-lab-agent-1    <none>           <none>
   ```
   > Un réplica par nœud.
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > `ErrImagePull` / `ImagePullBackOff` (l'image n'existe pas). Cause trouvée avec `kubectl describe pod` (section Events).
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui : le rolling update garde les anciens pods tant que les nouveaux ne sont pas prêts.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://didactic-space-eureka-5gw4966rpjrqf7r4v-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui, `kubectl get deploy mario` le montre. Les deux parlent à l'API Server.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > Aucun.

---

**Score obtenu avec `./scripts/check.sh` :** 15 / 18
