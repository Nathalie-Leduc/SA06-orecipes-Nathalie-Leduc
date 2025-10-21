<!-- ce fichier contient le JS (partie script), le HTML, et le CSS (partie
style) pour ton site de recettes-->
<script>
  import Markdown from 'svelte-exmarkdown';

 // Étape 2 : tableau contenant les 3 premières recettes du fichier data.md
const recipes = $state([
  {
    nom: "Spaghetti Carbonara",
    image: "spaghetti-carbonara.webp",
    description: "- Cuire les spaghettis al dente.\n- Faire revenir les lardons et ajouter la crème.\n- Mélanger le tout avec du parmesan et servir."
  },
  {
    nom: "Poulet Tikka Masala",
    image: "poulet-tikka-masala.webp",
    description: "- Mariner le poulet dans le yaourt et les épices.\n- Cuire le poulet et préparer la sauce tomate épicée.\n- Mélanger le tout et servir avec du riz."
  },
  {
    nom: "Salade César",
    image: "salade-cesar.webp",
    description: "- Mélanger la laitue, le poulet et les croûtons.\n- Ajouter le parmesan et la sauce César.\n- Servir frais."
  },
  {
    nom: "Ratatouille",
    image: "ratatouille.webp",
    description: "- Couper les légumes en dés.\n- Faire revenir dans l'huile d'olive.\n- Laisser mijoter jusqu'à tendreté."
  },
  {
    nom: "Sushi Maki",
    image: "sushi-maki.webp",
    description: "- Cuire le riz à sushi.\n- Rouler le riz et le poisson dans les feuilles de nori.\n- Couper en tranches et servir avec du soja."
  },
  {
    nom: "Tarte Tatin",
    image: "tarte-tatin.webp",
    description: "- Caraméliser les pommes.\n- Couvrir avec la pâte et enfourner.\n- Retourner la tarte avant de servir."
  },
  {
    nom: "Soupe à l'oignon",
    image: "soupe-a-l-oignon.webp",
    description: "- Faire revenir les oignons.\n- Ajouter le bouillon et laisser mijoter.\n- Servir avec des croûtons gratinés."
  },
  {
    nom: "Couscous Royal",
    image: "couscous-royal.webp",
    description: "- Cuire la semoule de couscous.\n- Préparer les légumes et la viande.\n- Servir avec le bouillon épicé."
  },
  {
    nom: "Guacamole",
    image: "guacamole.webp",
    description: "- Écraser les avocats.\n- Ajouter l'oignon, la tomate et le citron.\n- Assaisonner et servir frais."
  },
  {
    nom: "Quiche Lorraine",
    image: "quiche-lorraine.webp",
    description: "- Préparer la pâte brisée.\n- Mélanger les œufs, la crème et les lardons.\n- Cuire au four jusqu'à dorure."
  }
]);

let countClicks = $state(0);

// Je crée une nouvelle variable à àjouter à mon state
// afin de filtrer les recettes présentes sur le site
let filterRecipeName = $state('');

// L'élément à cet endroit n'existe pas encore... Svelte ne l'a pas encore créé
// const button = document.querySelector("button");

// button.addEventListener("click", () => {
//   countClicks++;
// });

// J'ai une fonction déclarée me permettant d'indiquer
// ce que je souhaite faire lorsque je clique sur mon bouton
function handleClick() {
  countClicks++;
}

// Imaginons que l'on souhaite ajouter cette recette au tableau 'recipes'
const newRecipe = {
    nom: "Welsh",
    image: "spaghetti-carbonara.webp",
    description: "- Mettre le pain au fond du récipient.\n- Remplir le récipient de cheddar fondu.\n- Ajouter un oeuf et enfournez pendant 15 minutes."
  };

  // On simule l'ajout d'une recette à notre tableau...
  // Problème : le tableau n'est pas mis à jour
  setTimeout(() => {
    recipes.push(newRecipe);
  }, 2000); // 2000 = 2000ms soit 2 secondes

</script>

<div class="container">
  <header>
    <a href="/">
      <img src="logo.png" alt="Logo" class="logo" aria-hidden="true">
    </a>
  </header>

  <!-- Svelte va écrire pour nous le JavaScript à créer pour insérer les éléments dans le DOM -->
  <!-- Svelte va demander à ajouter en attribut les événements à créer simultanément  -->
  <!-- En mettant l'attribut onclick, Svelte va gérer l'événement (la création et la fonction à lier) -->
  <!-- Pour ajouter un événement, on l'ajotue en attribut et on le préfixe par "on", ex : onclick, onsubmit, etc... -->
   <!-- On passe la fonction sans mettre les parenthèses -->
  <!-- <p>
    <button onclick={handleClick}>
      Nombre de clics : {countClicks}
    </button>
  </p> -->

  <!-- Je vais ajouter un champ de recherche pour filtrer mes recettes -->
  <form action="">
    <div>
      <label>Filtrer les recettes
        <!-- Si je souhaite récupérer les modifications de manière instantanée -->
        <!-- Je vais lier (bind) l'attribut "value" à une propriété de mon state (filterRecipeName) -->
        <input type="text" placeholder="Ex : welsh" bind:value={filterRecipeName}>
      </label>
      <span>Le filtre à appliquer : {filterRecipeName}</span>
    </div>
  </form>


<!-- Challenge n°1 (c) Kaouther Ferchichi -->

  <section class="recipes">
    {#each recipes as recipe}
      <article class="card">
        <img src="{recipe.image}" alt={`Image de ${recipe.nom}`} />
        <h2 class="recipe-title">{recipe.nom}</h2>
          <Markdown md={recipe.description} />
      </article>
    {/each}
  </section>
</div>


<style>
  .container {
    padding: 2rem;
  }

  header {
    display: flex;
    align-items: center;
    margin-bottom: 2rem;
  }

  .logo {
    height: 80px;
  }

  .recipes {
    display: flex;
    flex-wrap: wrap;
    gap: 2rem;
    justify-content: flex-start;
  }

  .card {
    flex: 1 1 calc(33.333% - 2rem);
    box-sizing: border-box;
    background-color: #fff;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    padding: 1rem;
  }

.card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-radius: 6px;
  margin-bottom: 0.5rem;
}

.recipe-title {
  font-size: 1.2rem;
  margin-left: 0.5rem;
  margin-bottom: 0.5rem;
  text-align: left;
}

.card ul {
  padding-left: 1.5rem; /* retrait à droite */
  padding-right: 1rem;
}

.card li {
  margin-bottom: 0.5rem;
  list-style-type: disc;
}

.recipe-step {
  margin-left: 1rem;
  margin-right: 0.5rem;
  margin-bottom: 0.5rem;
  list-style-type: disc;
}

@media (max-width: 900px) {
  .card {
    flex: 1 1 calc(50% - 2rem);
  }
}

@media (max-width: 600px) {
  .card {
    flex: 1 1 100%;
  }
}
</style>