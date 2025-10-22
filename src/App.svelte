<script>
  import Markdown from "svelte-exmarkdown";
  import Icon from "@iconify/svelte";

  let recipes = $state([
    {
      id: 1,
      title: "Spaghetti Carbonara",
      image: "spaghetti-carbonara.webp",
      description:
        "- Cuire les spaghettis al dente.\n- Faire revenir les lardons et ajouter la crème.\n- Mélanger le tout avec du parmesan et servir.",
    },
    {
      id: 2,
      title: "Spaghetti Bolognaise",
      image: "spaghetti-bolognaise.webp",
      description:
        "- Cuire les spaghettis al dente.\n- Faire revenir les lardons et ajouter la sauce tomate.\n- Mélanger le tout avec du parmesan et servir.",
    },
    {
      id: 3,
      title: "Poulet Tikka Masala",
      image: "poulet-tikka-masala.webp",
      description:
        "- Mariner le poulet dans le yaourt et les épices.\n- Cuire le poulet et préparer la sauce tomate épicée.\n- Mélanger le tout et servir avec du riz.",
    },
    {
      id: 4,
      title: "Salade César",
      image: "salade-cesar.webp",
      description:
        "- Mélanger la laitue, le poulet et les croûtons.\n- Ajouter le parmesan et la sauce César.\n- Servir frais.",
    },
    {
      id: 5,
      title: "Ratatouille",
      image: "ratatouille.webp",
      description:
        "- Couper les légumes en dés.\n- Faire revenir dans l'huile d'olive.\n- Laisser mijoter jusqu'à tendreté.",
    },
    {
      id: 6,
      title: "Sushi Maki",
      image: "sushi-maki.webp",
      description:
        "- Cuire le riz à sushi.\n- Rouler le riz et le poisson dans les feuilles de nori.\n- Couper en tranches et servir avec du soja.",
    },
    {
      id: 7,
      title: "Tarte Tatin",
      image: "tarte-tatin.webp",
      description:
        "- Caraméliser les pommes.\n- Couvrir avec la pâte et enfourner.\n- Retourner la tarte avant de servir.",
    },
    {
      id: 8,
      title: "Soupe à l'oignon",
      image: "soupe-a-l-oignon.webp",
      description:
        "- Faire revenir les oignons.\n- Ajouter le bouillon et laisser mijoter.\n- Servir avec des croûtons gratinés.",
    },
    {
      id: 9,
      title: "Couscous Royal",
      image: "couscous-royal.webp",
      description:
        "- Cuire la semoule de couscous.\n- Préparer les légumes et la viande.\n- Servir avec le bouillon épicé.",
    },
    {
      id: 10,
      title: "Guacamole",
      image: "guacamole.webp",
      description:
        "- Écraser les avocats.\n- Ajouter l'oignon, la tomate et le citron.\n- Assaisonner et servir frais.",
    },
    {
      id: 11,
      title: "Quiche Lorraine",
      image: "quiche-lorraine.webp",
      description:
        "- Préparer la pâte brisée.\n- Mélanger les œufs, la crème et les lardons.\n- Cuire au four jusqu'à dorure.",
    },
  ]);

  let filterRecipeName = $state("");

  const newRecipe = $state({
    title: "",
    image: "",
    description: "",
  });

  // Fonction d'ajout d'une recette
  function addRecipe(event) {
    // Je dois stopper l'événement par défaut
    // du formulaire par le navigateur
    event.preventDefault();

    // ... ? C'est quoi cet opérateur ?
    // Spread Operator => va permettre de faire une copie des propriétés d'un objet
    // On recrée un objet, on lui attribue les propriétés de newRecipe
    // Puis on lui attribue un id calculé sur la longueur actuelle du tableau
    const recipeToAdd = { ...newRecipe, id: recipes.length + 1 };

    // Ensuite, je vais pusher la copie de mon objet (recipeToAdd)
    recipes.push(recipeToAdd);
    console.table($state.snapshot(recipes));

    // Réinitialiser les champs

    // Version longue et verbeuse mais efficace
    // newRecipe.id = null;
    // newRecipe.title = "";
    // newRecipe.description = "";
    // newRecipe.image = "";

    // Version old but gold
    const addRecipeForm = document.getElementById("add-recipe");
    addRecipeForm.reset();
  }

  // Fonction de suppression d'une recette
  function removeRecipe(recipeIdToDelete) {
    // Je crée une copie de mon tableau de recettes
    // Ce tableau va récupérer tous les éléments
    // sauf celui dont l'id est égal à l'id de recette renseigné
    recipes = recipes.filter((recipe) => recipe.id !== recipeIdToDelete);

    // On va attribuer la copie de notre tableau
    // sans l'élément supprimé
    // recipes = updatedRecipes;

    console.table($state.snapshot(recipes));
  }
</script>

<div class="container">
  <header>
    <!-- Logo du site -->
    <a href="/">
      <img src="logo.png" alt="Logo" class="logo" aria-hidden="true" />
    </a>

    <!-- Filtre de recherche de recettes -->
    <form>
      <input
        type="text"
        placeholder="Rechercher une recette"
        bind:value={filterRecipeName}
      />
    </form>
  </header>

  <!-- Section principale du site -->
  <main>
    <section class="add-recipe">
      <h2>Ajouter une recette</h2>
      <form id="add-recipe" onsubmit={addRecipe}>
        <label
          >Titre
          <input
            type="text"
            name="title"
            aria-label="Titre de la recette"
            bind:value={newRecipe.title}
          />
        </label>
        <label
          >Image URL
          <input
            type="text"
            name="image"
            aria-label="URL de l'image"
            bind:value={newRecipe.image}
          />
        </label>
        <label
          >Description
          <textarea
            name="description"
            aria-label="Description de la recette"
            bind:value={newRecipe.description}
          ></textarea>
        </label>
        <button type="submit" aria-label="Ajouter votre recette">Ajouter</button
        >
      </form>
    </section>

    <!-- Section avec les recettes -->
    <section class="recipes">
      {#each recipes as recipe}
        {#if recipe.title
          .toLowerCase()
          .includes(filterRecipeName.toLowerCase())}
          <article>
            <div class="article-btns">
              <button aria-label="Modifier">
                <div class="btn-icon">
                  <Icon icon="typcn:pencil" width="20" height="20" />
                </div>
              </button>
              <button
                aria-label="Supprimer"
                onclick={() => removeRecipe(recipe.id)}
              >
                <div class="btn-icon">
                  <Icon icon="typcn:times-outline" width="20" height="20" />
                </div>
              </button>
            </div>
            <div class="article-image">
              <img src={recipe.image} alt={`Image de ${recipe.title}`} />
            </div>
            <h2>{recipe.title}</h2>
            <Markdown md={recipe.description} />
          </article>
        {/if}
      {/each}
    </section>
  </main>
</div>

<style>
  /* Conteneur */
  .container {
    padding: 1rem;
    max-width: 1200px;
    margin: auto;
  }

  /* Entête de page */
  header {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    img,
    form {
      padding: 1rem;
      width: 100%;
      max-width: 500px;
      display: flex;
      align-items: center;

      input {
        width: 90%;
        margin: auto;
      }
    }
  }

  /* Formulaire d'ajout d'une recette */
  .add-recipe {
    margin: 2rem 0;

    form {
      display: flex;
      flex-direction: column;
      row-gap: 1rem;
    }

    label {
      display: flex;
      flex-direction: column;
    }

    button {
      background-color: var(--primary-color);
      color: var(--balance-color-light);
      width: fit-content;
      padding: 0.25rem 0.5rem;
      border-radius: var(--border-radius);
      border: none;
    }
  }

  /* Liste des articles */
  .recipes {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;

    /* Définition d'un article */
    article {
      position: relative;
      padding: 1rem;
      box-shadow: 2px 2px 5px grey;
      border-radius: 0.5rem;

      /* Bloc des boutons de commandes */
      .article-btns {
        position: absolute;
        top: -0.5rem;
        right: -0.5rem;
        display: flex;
        gap: 0.5rem;

        /* Bouton d'action sur un article */
        button {
          border-radius: 1rem;
          width: 2rem;
          height: 2rem;
          display: flex;
          justify-content: center;
          align-items: center;
          background-color: var(--primary-color);
          border: none;
          color: var(--balance-color-light);

          /* Règle un problème de centrage de l'icône */
          .btn-icon {
            height: 20px;
          }
        }
      }

      /* Bloc comprenant l'image de la recette */
      .article-image {
        width: 100%;
        height: 30%;
        overflow: hidden;
        border-radius: 0.5rem;
        display: flex;
        align-items: center;

        /* Image de la recette */
        img {
          width: 100%;
        }
      }
    }
  }

  /* Composants */
  input,
  textarea {
    width: 100%;
    border: solid 1px rgb(205, 203, 203);
    padding: 0.24rem;
    border-radius: var(--border-radius);
  }
</style>
