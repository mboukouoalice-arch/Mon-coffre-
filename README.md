# Mon-coffre-
Mon premier dépôt sur github

<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Mes fichiers</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: system-ui, sans-serif; background: #0f1220; color: #eef; margin: 0; padding: 20px; }
    main { max-width: 600px; margin: auto; }
    .ajout { display: block; border: 2px dashed #6c8cff; border-radius: 14px; padding: 28px; text-align: center; cursor: pointer; }
    .ajout input { display: none; }
    #recherche { width: 100%; padding: 12px; margin: 16px 0; border-radius: 10px; border: 0; font-size: 16px; }
    ul { list-style: none; padding: 0; }
    li { background: #1c2138; border-radius: 12px; padding: 14px; margin-bottom: 10px; }
    .nom { font-weight: bold; overflow-wrap: anywhere; }
    .info { color: #9aa3c7; font-size: 13px; margin: 4px 0 10px; }
    button { border: 0; border-radius: 8px; padding: 10px 14px; margin-right: 8px; background: #6c8cff; color: white; font-size: 14px; cursor: pointer; }
    button.suppr { background: #e0526a; }
    #message { color: #ffd166; }
  </style>
</head>
<body>
<main>
  <h1>📁 Mes fichiers</h1>
  <label class="ajout">
    ➕ Ajouter des fichiers
    <input type="file" id="choix" multiple>
  </label>
  <input type="search" id="recherche" placeholder="Rechercher un fichier...">
  <p id="message" role="status"></p>
  <ul id="liste"></ul>
</main>

<script>
  const choix = document.getElementById("choix");
  const liste = document.getElementById("liste");
  const recherche = document.getElementById("recherche");
  const message = document.getElementById("message");
  let db;

  const ouverture = indexedDB.open("mesFichiers", 1);
  ouverture.onupgradeneeded = () => {
    ouverture.result.createObjectStore("fichiers", { keyPath: "id", autoIncrement: true });
  };
  ouverture.onsuccess = () => { db = ouverture.result; afficher(); };
  ouverture.onerror = () => { message.textContent = "Impossible d'ouvrir le stockage de ce navigateur."; };

  function magasin(mode) {
    return db.transaction("fichiers", mode).objectStore("fichiers");
  }

  choix.addEventListener("change", () => {
    if (!db || !choix.files.length) return;
    const transaction = db.transaction("fichiers", "readwrite");
    for (const f of choix.files) {
      transaction.objectStore("fichiers").add({ nom: f.name, taille: f.size, date: Date.now(), contenu: f });
    }
    transaction.oncomplete = () => { message.textContent = "Fichiers enregistrés ✅"; choix.value = ""; afficher(); };
    transaction.onabort = () => { message.textContent = "Échec : espace insuffisant ou stockage bloqué."; choix.value = ""; };
  });

  recherche.addEventListener("input", afficher);

  function tailleLisible(octets) {
    if (octets < 1024) return octets + " o";
    if (octets < 1048576) return (octets / 1024).toFixed(1) + " Ko";
    return (octets / 1048576).toFixed(1) + " Mo";
  }

  function bouton(texte, action, classe) {
    const b = document.createElement("button");
    b.textContent = texte;
    if (classe) b.className = classe;
    b.addEventListener("click", action);
    return b;
  }

  function bloc(classe, texte) {
    const d = document.createElement("div");
    d.className = classe;
    d.textContent = texte;
    return d;
  }

  function afficher() {
    if (!db) return;
    const demande = magasin("readonly").getAll();
    demande.onsuccess = () => {
      const mot = recherche.value.toLowerCase();
      const fichiers = demande.result.filter(f => f.nom.toLowerCase().includes(mot)).reverse();
      liste.replaceChildren();
      if (!fichiers.length) liste.append(bloc("info", "Aucun fichier."));
      for (const f of fichiers) {
        const li = document.createElement("li");
        li.append(
          bloc("nom", f.nom),
          bloc("info", tailleLisible(f.taille) + " · " + new Date(f.date).toLocaleDateString("fr-FR")),
          bouton("Télécharger", () => telecharger(f)),
          bouton("Supprimer", () => supprimer(f), "suppr")
        );
        liste.append(li);
      }
    };
  }

  function telecharger(f) {
    const url = URL.createObjectURL(f.contenu);
    const a = document.createElement("a");
    a.href = url;
    a.download = f.nom;
    a.click();
    setTimeout(() => URL.revokeObjectURL(url), 60000);
  }

  function supprimer(f) {
    if (!confirm("Supprimer " + f.nom + " ?")) return;
    magasin("readwrite").delete(f.id).onsuccess = () => { message.textContent = "Fichier supprimé."; afficher(); };
  }
</script>
</body>
</html>
