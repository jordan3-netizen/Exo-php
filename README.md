<?php

$fichier = "personnes.json";


if (!file_exists($fichier)) {
    file_put_contents($fichier, json_encode([]));
}


$personnes = json_decode(file_get_contents($fichier), true);


if (isset($_POST['ajouter'])) {
    $nom = $_POST['nom'];
    $prenom = $_POST['prenom'];
    $age = $_POST['age'];


    $nouvellePersonne = [
        "nom" => $nom,
        "prenom" => $prenom,
        "age" => $age
    ];


    $personnes[] = $nouvellePersonne;


    file_put_contents($fichier, json_encode($personnes, JSON_PRETTY_PRINT));


    header("Location: index.php");
    exit;
}
?>

<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Exo php</title>
    <link rel="stylesheet" href="css/bootstrap.css">
    <style>
        table {
            border-collapse: collapse;
            width: 50%;
        }
        th, td {
            border: 1px solid black;
            padding: 8px;
            text-align: center;
        }
    </style>
</head>
<body>

<h1 class="text-center text-primary">personne.json</h1>
    <div class="container">
        <div class="row">
            <div class="col-md-4">
                <div class="card">
                    <form method="post">
                        <div class="card-header">Ajout Personne</div>
                        <div class="card-body">
                            <div>
                                <label for="prenom">Prénom</label>
                                <input class="form-control" type="text" name="prenom" id="prenom">
                            </div>
                            <div>
                                <label for="nom">Nom</label>
                                <input class="form-control" type="text" name="nom" id="nom">
                            </div>
                            <div>
                                <label for="adr">Adresse</label>
                                <input class="form-control" type="text" name="adr" id="adr">
                            </div>
                            <div>
                                <label for="tel">Téléphone</label>
                                <input class="form-control" type="text" name="tel" id="tel">
                            </div>
                            <div class="mt-2">
                                <button class="btn btn-primary">Enregistrer</button>
                            </div>
                        </div>
                    </form>
                </div>
            </div>
            <div class="col-md-8">
                <div class="card">
                    <div class="card-header">Liste des personnes</div>
                    <div class="card-body">
                        <table class="table table-bordered">
                            <tr>
                                <th>Prénom</th>
                                <th>Nom</th>
                                <th>Adresse</th>
                                <th>Téléphone</th>
                            </tr>
                        </table>
                    </div>
                    <div class="card-body">
                        <table class="table table-bordered">
                            <tr>
                                <th></th>
                                <th></th>
                                <th></th>
                                <th></th>
                                <th></th>
                            </tr>
                        </table>
                    </div>
                    <div class="card-body">
                        <table class="table table-bordered">
                             <tr>
                                <th></th>
                                <th></th>
                                <th></th>
                                <th></th>
                                <th></th>
                            </tr>
                        </table>
                    </div>
                </div>
            </div>
        </div>

    </div>



</body>
</html>
