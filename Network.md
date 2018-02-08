# Intégration

Les entités nécessitant une forme de synchronisation sur le réseau auront besoin de la composante _Network Identity_. Comme son nom l'indique, ceci permettra au serveur d'identifier les composantes réseaux et de leur attacher des scrips héritant de la classe _NetworkBehaviour_. Cette classe partage les mêmes caractéristiques que la classe _MonoBehaviour_ avec des propriétés réseautiques supplémentaires. Un _GameObject_ ne peut seulement qu'avoir une **SEULE** composante _Network Identity_ pour toute la hiérarchie de cet objet.

## Propriétés réseautiques

### (Bool) isLocalPlayer
Retourne vrai si l'objet représentant le joueur est sur la machine locale

### (Bool) hasAuthority
Retourne vrai si l'objet est détenu par la serveur. Si l'option _Local Player Authority_ est coché dans le script _Network Identity_ attaché à l'objet, il retournera vrai si l'objet est détenu par le client.

### [SyncVar]
Mot clé utilisé dans la déclaration d'un attribut, permet au serveur de synchroniser cette valeur entre plusieurs instances.

### [Command]
Mot clé utilisé dans la déclaration d'une fonction, permet d'envoyer de l'information d'un client au travers le serveur pour les autres clients. La fonction qui sera appeler sur le serveur doit **obligatoirement** commencer par le préfixe _Cmd_. 
ex: CmdSendXToServer() ou Cmd_SendXToServer(int i)

### [ClientCallback]
Mot clé utilisé dans la déclaration d'une fonction pour indiquer qu'elle peut seulement être exécuté sur un client. C'est généralement cette fonction qui appellera une fonction avec le tag _Command_ pour aviser le serveur d'une modification d'un attribut avec le tag _[SyncVar]_.

## Classes de synchronisation
### ObjectSync.cs
Ce script peut être rajouté directement en tant que composante à n'importe quel _GameObject_ possédant préalablement une composante _Network Identity_. Elle permet de synchroniser la position et la rotation d'un objet sur plusieurs instances.

### StateSync.cs
Ce script est utilisé dans _Gym_Network_ pour montrer l'implémentation d'un state synchronisé. Il suffit de modifier l'énumération, ajuster le type de la variable synchronisé et appliquer un traitement spécifique à chaque énumération dans la fonction _ApplyState_.
InputTest permet seulement de tester mon chef d'oeuvre et ne sera sûrement pas d'aucune utilité au moment de l'implémentation.

## FAQS
Un beau recensement des problèmes rencontrés qui pourraient vous sauver du temps si Iannick ou Simon ne sont pas disponible...

1. Nous avons Écran A joué par le joueur 1 et Écran B joué par le joueur 2. Lorsque je bouge le joueur 1, il bouge parfaitement sur les 2 écrans, mais le joueur 2 bouge légèrement dans la même direction que le joueur 1 et retourne à son point de départ lorsqu’aucun mouvement a lieu.

Rép: Ajouter la portion de code suivant au tout début de l'update de la classe qui traite le mouvement.
`  if (!isLocalPlayer)
      return;
`
Le problème étant que le mouvement est appliqué aux 2 joueurs, mais le serveur sait que la position de synchronisation 
du joueur 2 n'est pas la même, vu que la variable synchronisé n'est jamais mis-à-jour pour le joueur 2 côté client. Alors, il tente d'interpoler la nouvelle position biaisée à la position initiale synchronisée.

