image::https://github.com/Youichii/Dev-Web-III---Projet/blob/main/informations%20projet/Sch%C3%A9ma_Interconnexion.png[Légende]


# 1. Connexion entre le backend et la base de donnée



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
Le script Js envoie execute la requête qui est transmise au serveur Node.js. 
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

# 5. Retour de la requête au Backend. 
La base de donnée renvoie le résultat de la requête (si il y en a un) sous forme d'une valeur JSON. 

# 6. Passage du script JSON du backend au frontend 

```js 
 db.query(sqlInsert,[IdCommande], (err, result) => {
    if(err) throw err ;
    res.send(result);
  })
```

