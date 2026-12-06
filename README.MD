J'ai choisi le Velib 

L'erreur que j'ai reçu en changeons le URL c'est 
" lib.py", line 19, in fetch
    resp.raise_for_status()
  File "C:\Users\goula\OneDrive\Documents\Ynov\Nouveau dossier\TP1-Jo-lRAKOTOMALALA\.venv\Lib\site-packages\requests\models.py", line 1167, in raise_for_status
    raise HTTPError(http_error_msg, response=self)
requests.exceptions.HTTPError: 404 Client Error: Not Found for url: https://velib-metropole-opendata.smovengo.cloud/opendata/Velib_Metropole/statzlejklejzion_status.json " 

Rien a changé dans la BDD ce qui ma fois normale ils doit rien changer puis si on coupe la wifi ou change l'URL du fetch bah normal que l'on a une erreur 404 le liens n'existe pas 

Si je vois l'erreur d'abord je fais un troubleshot c'est je commence par verifier si j'ai internet puis je verifie le code de récuperation de l'api si meme ça est le probleme je verifie d'abord dans la bdd le liens url que j'ai enregistrer dans la colonne endpoint puis le dernier timestamp pour voir quand es ce que j'ai transmis la dernier ingestion