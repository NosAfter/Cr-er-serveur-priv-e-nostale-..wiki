Pour avoir tous les choses deja click sur cette adresse) https://github.com/OpenNos/OpenNos/archive/master.zip

 NosAfter information #OpenNos#
![](https://cdn.discordapp.com/attachments/376038589424861184/379302020315742209/unknown.png)


Information!
Une branche maîtresse est à laquelle nous n'appuierons que des changements stables qui se sont confirmés, nous développons maintenant sur la branche de développement, ne demandez pas d'aide pour l'utilisation de la branche dev, son instable et conçu uniquement pour les utilisateurs avancés.

Achtung!
Nous ne sommes pas responsables de tout dommage causé par un mauvais usage de notre source: guerre thermonucléaire, allumages ssd ou se faire virer parce que vous avez passé toute la nuit à installer les fichiers requis. S'il vous plaît avant de poser des questions ou d'installer cette source lire ce readme et aussi faire une recherche, google est votre ami. Si vous vous trompez en installant notre source parce que vous ne l'avez pas suivi, nous nous moquerons de vous. Beaucoup.

Instructions pour contribuer
Avertissement

Ce projet est un projet communautaire non destiné à un usage commercial. L'émulateur lui-même est une preuve de concept de notre idée d'essayer tout ce qui n'est pas possible sur les serveurs originaux. Le résultat est d'apprendre et de programmer ensemble pour prouver l'étude.

Légal

Ce site Web et ce projet ne sont aucunement affiliés, autorisés, maintenus, parrainés ou endossés par Gameforge ou l'un de ses affiliés ou filiales. C'est un serveur indépendant et non-officiel pour l'usage éducatif SEULEMENT. L'utilisation du projet peut être contraire aux conditions d'utilisation.

Avant d'ouvrir de nouveaux problèmes de dépannage peuvent être trouvés ici

La contribution est seulement possible avec Visual Studio 2017, installez également .net framework 4.7 SDK et Microsoft SQL Server 2016

Nous recommandons l'utilisation de l' extension StyleCop et ResX Resource Manager .

Après les dernières modifications, vous pouvez être prêt à utiliser .NET Framework 4.7

Construire le code
1. Installez SSDT pour Visual Studio

http://go.microsoft.com/fwlink/?LinkID=393520&clcid=0x409

2. Installez ou configurez Microsoft SQL Server 2016 (au moins Developer Edition)

Édition développeur Microsoft SQL Server 2016: https://www.microsoft.com/en-us/sql-server/sql-server-editions-developers
Microsoft SQL Server Management Studio (SSMS): https://msdn.microsoft.com/fr-fr/library/mt238290.aspx
Didacticiel d'installation: http://pastebin.com/gRVENLFm
3. Utilisez le gestionnaire de paquets NuGet pour mettre à jour la base de données

Allez dans Outils -> Gestionnaire de packages NuGet -> Console du gestionnaire de packages
Choisissez le projet OpenNos.DAL.EF
Tapez 'update-database' et mettez à jour la base de données