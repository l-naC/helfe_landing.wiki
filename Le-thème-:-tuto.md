##TEMPLATE TAGS
Pour résumer, voici la liste des templates tags que l’on va utiliser le plus régulièrement :

- the_title() : affiche le titre de l’article ou la page ;
- the_content() : affiche le contenu, écrit depuis l’éditeur visuel (Gutenberg ou TinyMCE) ;
- the_post_thumbnail() : affiche l’éventuelle image mise en avant ;
- the_excerpt() : affiche un extrait de l’article, soit le contenu du champ extrait, soit le début de l’article jusqu’à la balise Lire la suite ;
- the_category() : affiche une liste de la ou les catégories sélectionnées ;
- the_tags() : affiche une liste des éventuelles étiquettes de l’article ;
- the_author() : affiche le nom de l’auteur ;
- the_author_link() : affiche le nom de l’auteur avec un lien vers son site personnel ;
- the_date() : affiche une fois les dates où des articles ont été publiés ;
- the_time() : affiche la date de publication de chaque article ;
- the_permalink() : affiche l’URL vers l’article, à mettre dans une balise <a> ;
- comment_number() : affiche le nombre de commentaires publiés dans l’article ;
- get_avatar() : Récupère l’avatar d’un utilisateur depuis le service Gravatar ;

Liste des templates tags :
https://developer.wordpress.org/themes/references/list-of-template-tags/

## GET

Parfois, vous aurez besoin de récupérer la valeur sans directement l’afficher dans votre template, afin de la traiter en PHP. Si vous souhaitez récupérer la valeur du titre sans l’afficher par exemple, the_title() ne fonctionnera pas, il faudra alors utiliser sont équivalent get_the_title()

- Les fonctions en the_ affichent directement la donnée dans le template ;
- Les fonctions en get_ la récupère sans l’afficher, en vue d’un traitement.