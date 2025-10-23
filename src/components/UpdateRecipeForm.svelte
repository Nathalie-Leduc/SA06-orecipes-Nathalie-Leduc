<script>
  // On récupère la fonction pour récupérer toutes les recettes
  // ainsi que la variable recipeToUpdate contenant notre
  // recette à modifier (stockée dans le state local de App.svelte)
  let { getRecipes, recipeToUpdate = $bindable() } = $props();

  async function updateRecipe(event) {
    // On annule le comportement par défaut de notre app
    event.preventDefault();

    // On stocke l'URL de notre api dans une variable :sparkles:
    const apiEndpoint = `http://localhost:8090/api/collections/recipes/records`;

    // 1 - Je vais récupérer les informations de la recette
    // déjà présente en API et l'attribuer à notre state newRecipe
    const response = await fetch(`${apiEndpoint}/${recipeToUpdate.id}`, {
      method: "PATCH", // Méthode de modification
      headers: {
        "Content-Type": "application/json", // On n'oublie pas l'entête lors qu'on envoie des données
      },
      body: JSON.stringify(recipeToUpdate), // On passe le state avec notre recette modifiée
    });

    // On recharge la liste des recettes avec notre recette modifiée
    await getRecipes();

    // On finit par fermer notre modale et vider le state
    recipeToUpdate = {};
    dialogClose();
  }

  /**
   * @description - Fonction permettant de gérer la fermeture de la boite de dialogue
   */
  function dialogClose() {
    const dialog = document.getElementById("update-recipe-dialog");
    dialog.close();
  }
</script>

<!-- Formulaire d'ajout d'une recette -->
<dialog id="update-recipe-dialog">
  <h2>Modifier une recette</h2>
  <form id="update-recipe-form" onsubmit={updateRecipe}>
    <label
      >Titre
      <input
        type="text"
        name="title"
        aria-label="Titre de la recette"
        bind:value={recipeToUpdate.title}
      />
    </label>
    <label
      >Image URL
      <input
        type="text"
        name="image"
        aria-label="URL de l'image"
        bind:value={recipeToUpdate.image}
      />
    </label>
    <label
      >Description
      <textarea
        name="description"
        aria-label="Description de la recette"
        bind:value={recipeToUpdate.description}
      ></textarea>
    </label>
    <button type="submit" aria-label="Ajouter votre recette">Ajouter</button>
    <button type="button" aria-label="Annuler" onclick={dialogClose}
      >Annuler</button
    >
  </form>
</dialog>

<style>
  dialog {
    border: none;
    border-radius: 0.5rem;
    width: 50%;
  }

  form {
    display: flex;
    flex-direction: column;
    row-gap: 1rem;

    label {
      display: flex;
      flex-direction: column;
    }

    textarea {
      height: 4rem;
    }

    button {
      color: var(--balance-color-light);
      background-color: var(--primary-color);
    }

    button:last-child {
      color: var(--primary-color);
      background-color: var(--balance-color-light);
    }
  }
</style>
