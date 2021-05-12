Diagramme du lien et du fonctionnement entre l'application et la DB, ainsi que les connexions :

![](https://github.com/Youichii/Dev-Web-III---Projet/blob/main/informations%20projet/Sch%C3%A9ma_Interconnexion.png)


# 1. Connexion entre le backend et la base de donnée
Le backend établie une connection à la base de donnée via Node.js qui tourne avec le frameWork Express.js. 
```js
const db = mysql.createConnection({
  host: 'localhost',
  user: 'root',
  password: "Stegosaure915",
  database : 'profilprive'
})

app.listen(3001, () => {
  console.log("running on port 3001");
})
```
# 2. Action du client 
Le client effectue une action sur le site, par exemple, il clique sur un bouton, il change de page, il ajoute un produit ect... L'action arrive dans le script javascrit du frontend qui tourne avec le frameWork React.js. 

# 3. Execution de l'Api 
Le script Js execute la requête qui est transmise au serveur Node.js. 
```js 
  var remplirVille = {method : 'GET',
        headers:{'Content-type':'application/json'}
        }
        fetch('http://localhost:3001/filterVille', remplirVille)
        .then(response =>{
            return response.json()
        })
        .then(json =>{
            setVille(json)
        })
```

# 4. Execution de la requête SQL dans la base de donnée
La base de donnée recoit l'API et execute la requête lié (POST, PUT, DELETE, GET).

# 5. Retour de la requête au Backend. 
La base de donnée renvoie le résultat de la requête (si il y en a un) sous forme d'une valeur JSON. 

# 6. Passage du script JSON du backend au frontend 
Récupération des valeurs sous forme d'un tableau JSON qui est inséré dans un useState afin de pouvoir être utilisé dans tout le script. 

```js 
 db.query(sqlInsert,[IdCommande], (err, result) => {
    if(err) throw err ;
    res.send(result);
  })
```

# 7. Reaction de la page frontEnd
Le résultat de la requête du client est affiché si celle si le demandait.   

