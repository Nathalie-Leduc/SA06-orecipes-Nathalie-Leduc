<script>
  import Markdown from "svelte-exmarkdown";
  import Icon from "@iconify/svelte";

  let {
    id,
    title,
    image,
    description,
    recipes = $bindable(),
    getRecipes,
    recipeToUpdate = $bindable(),
  } = $props();

  /**
   * @description - Fonction de récupération d'une seule recette
   * @param {String} recipeId - Identifiant de la recette
   */
  async function getOneRecipe(recipeId) {
    // On va catcher notre fenêtre de dialogue disponible dans notre composant
    const dialog = document.getElementById("update-recipe-dialog");
    // Puis on l'ouvre grâce à la méthode native showModal()
    dialog.showModal();
    // On stocke l'URL de notre api dans une variable :sparkles:
    const apiEndpoint = "http://localhost:8090/api/collections/recipes/records";

    // 1 - Je vais récupérer les informations de la recette
    // déjà présente en API et l'attribuer à notre state newRecipe
    const response = await fetch(`${apiEndpoint}/${recipeId}`);

    // 2 - Je récupère les informations dans le corps de la requête
    // et les traduit au format JSON
    const recipeData = await response.json();

    // 3 - On attribue les données de la recette récupérées
    // au state. Les propriétés de l'objet stocké dans le
    // state permettent aussi de mettre à jour les champs
    // de notre formulaire dans la fenêtre de dialogue
    recipeToUpdate = {
      id: recipeData.id,
      title: recipeData.title,
      image: recipeData.image,
      description: recipeData.description,
    };
  }

  /**
   * @description - Fonction de suppression d'une recette
   * @param {String} recipeIdToDelete - L'identifiant de la recette
   */
  async function removeRecipe(recipeIdToDelete) {
    const apiEndpoint = `http://localhost:8090/api/collections/recipes/records/${recipeIdToDelete}`;
    const response = await fetch(apiEndpoint, {
      method: "DELETE",
    });
    await getRecipes();
  }

  /**
   * @description - Fonction qui permet d'ouvrir ou fermer la fenêtre de dialogue
   */
  function toggleDialog() {
    const dialog = document.getElementById("remove-recipe-dialog");

    if (dialog.open) {
      dialog.close();
    } else {
      dialog.showModal();
    }
  }
</script>

<article>
  <div class="article-btns">
    <button aria-label="Modifier" onclick={() => getOneRecipe(id)}>
      <div class="btn-icon">
        <Icon icon="typcn:pencil" width="20" height="20" />
      </div>
    </button>
    <button aria-label="Supprimer" onclick={toggleDialog}>
      <div class="btn-icon">
        <Icon icon="typcn:times-outline" width="20" height="20" />
      </div>
    </button>
  </div>
  <div class="article-image">
    <img src={image} alt={`Image de ${title}`} />
  </div>
  <h2>{title}</h2>
  <Markdown md={description} />
</article>

<dialog id="remove-recipe-dialog">
  <h3>Voulez-vous supprimer la recette ?</h3>
  <button type="button" onclick={() => removeRecipe(id)}>Oui</button>
  <button type="button" onclick={toggleDialog}>Non</button>
</dialog>

<style>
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
</style>
