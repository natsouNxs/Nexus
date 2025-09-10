# Nexus
Nexus team esport 
nexus-website/
│── index.html        (Accueil)
│── vente.html        (Page vente)
│── team.html         (Présentation team)
│── style.css         (Styles globaux)
│── script.js         (Animations simples)
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Nexus - Team E-Sport</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1 class="logo">Nexus</h1>
    <nav>
      <a href="index.html">Accueil</a>
      <a href="vente.html">Vente</a>
      <a href="team.html">Team E-Sport</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <h2>Bienvenue chez Nexus</h2>
      <p>L’avenir de l’e-sport commence ici.</p>
    </section>
  </main>

  <footer>
    <p>© 2025 Nexus - Tous droits réservés</p>
  </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Vente - Nexus</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1 class="logo">Nexus</h1>
    <nav>
      <a href="index.html">Accueil</a>
      <a href="vente.html">Vente</a>
      <a href="team.html">Team E-Sport</a>
    </nav>
  </header>

  <main>
    <h2>Boutique Nexus</h2>
    <div class="shop">
      <div class="product">
        <img src="https://via.placeholder.com/200" alt="Produit 1">
        <h3>Maillot Nexus</h3>
        <p>49,99€</p>
      </div>
      <div class="product">
        <img src="https://via.placeholder.com/200" alt="Produit 2">
        <h3>Casquette Nexus</h3>
        <p>19,99€</p>
      </div>
      <div class="product">
        <img src="https://via.placeholder.com/200" alt="Produit 3">
        <h3>Sweat Nexus</h3>
        <p>59,99€</p>
      </div>
    </div>
  </main>

  <footer>
    <p>© 2025 Nexus - Tous droits réservés</p>
  </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Team E-Sport - Nexus</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1 class="logo">Nexus</h1>
    <nav>
      <a href="index.html">Accueil</a>
      <a href="vente.html">Vente</a>
      <a href="team.html">Team E-Sport</a>
    </nav>
  </header>

  <main>
    <h2>Notre Team E-Sport</h2>
    <div class="team">
      <div class="member">
        <img src="https://via.placeholder.com/200" alt="Membre 1">
        <h3>Joueur 1</h3>
        <p>Spécialité : FPS</p>
      </div>
      <div class="member">
        <img src="https://via.placeholder.com/200" alt="Membre 2">
        <h3>Joueur 2</h3>
        <p>Spécialité : MOBA</p>
      </div>
      <div class="member">
        <img src="https://via.placeholder.com/200" alt="Membre 3">
        <h3>Joueur 3</h3>
        <p>Spécialité : Battle Royale</p>
      </div>
    </div>
  </main>

  <footer>
    <p>© 2025 Nexus - Tous droits réservés</p>
  </footer>
</body>
</html>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  background: #0d0d0d;
  color: #eee;
}

header {
  background: #1a1a1a;
  padding: 15px;
  text-align: center;
}

.logo {
  color: gold;
  font-size: 28px;
}

nav a {
  color: #eee;
  margin: 0 15px;
  text-decoration: none;
  font-weight: bold;
}

nav a:hover {
  color: gold;
}

.hero {
  text-align: center;
  padding: 50px 20px;
  background: linear-gradient(to right, #111, #222);
}

.shop, .team {
  display: flex;
  justify-content: center;
  gap: 20px;
  padding: 20px;
}

.product, .member {
  background: #1c1c1c;
  padding: 15px;
  border-radius: 8px;
  text-align: center;
  width: 200px;
}

.product img, .member img {
  width: 100%;
  border-radius: 8px;
}

footer {
  text-align: center;
  padding: 15px;
  background: #111;
  margin-top: 20px;
}
// Exemple : message de bienvenue dans la console
console.log("Bienvenue sur le site officiel de Nexus !");
