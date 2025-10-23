<script>
  import { onMount } from "svelte";
  import RecipeCard from "./components/RecipeCard.svelte";
  import UpdateRecipeForm from "./components/UpdateRecipeForm.svelte";

  let recipes = $state([]);

  let filterRecipeName = $state("");

  let newRecipe = $state({
    title: "",
    image: "",
    description: "",
  });

  // Ici, je crée un nouveau state
  let recipeToUpdate = $state({});

  /**
   * @description - Fonction d'ajout d'une recette
   * @param {Event} event - L'événement de soumission du formulaire
   */
  async function addRecipe(event) {
    event.preventDefault();

    const apiEndpoint = "http://localhost:3000/recipes";

    // repsonse contient toutes les infos renvoyés par le serveur
    // MDN : https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
    const response = await fetch(apiEndpoint, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify(newRecipe),
    });
    recipes.push(newRecipe);

    const addRecipeForm = document.getElementById("add-recipe");
    addRecipeForm.reset();
  }

  /**
   * @description - Fonction de récupération de toutes les recettes
   */
  async function getRecipes() {
    // 1 - Je renseigne l'adresse de l'API pour récupérer mes données
    const apiEndpoint = "http://localhost:8090/api/collections/recipes/records";

    // J'utilise fetch() pour faire appel à mon API
    // repsonse contient toutes les infos renvoyés par le serveur
    // MDN : https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
    const response = await fetch(apiEndpoint);

    // On va traduire au format JSON le corps de la requête
    const result = await response.json();

    // Je n'ai plus qu'à attribuer les infos au state
    // result.items me renvoie le bon tableau avec uniquement les recettes
    recipes = result.items;
  }

  onMount(async () => {
    await getRecipes();
  });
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
    <!-- Formulaire d'ajout d'une recette -->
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
          <RecipeCard
            id={recipe.id}
            title={recipe.title}
            image={recipe.image}
            description={recipe.description}
            bind:recipes
            bind:recipeToUpdate
            {getRecipes}
          />

          <UpdateRecipeForm {getRecipes} bind:recipeToUpdate />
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
