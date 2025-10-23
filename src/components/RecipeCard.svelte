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
  } = $props();

  /**
   * @description - Fonction de suppression d'une recette
   * @param {String} recipeIdToDelete - L'identifiant de la recette
   */
  async function removeRecipe(recipeIdToDelete) {
    // 1 - Je modifie le endpoint de l'API avec celui de PocketBase
    const apiEndpoint = `http://localhost:8090/api/collections/recipes/records/${recipeIdToDelete}`;

    // 2 - On ne touche rien ici, fetch() va envoyer la requête de suppresion
    // C'est la propriété 'method' qui va lui indiquer qu'il faut supprimer (DELETE)
    const response = await fetch(apiEndpoint, {
      method: "DELETE",
    });

    // La ressource désormais supprimée, je souhaite remettre à jour
    // mon state. Mais comment faire ?

    // Si je regarde ma fonction getRecipes() dans `App.svelte`
    // je remarque qu'elle va chercher les données stockées sur l'API
    // puis réassigne la valeur de la variables recipes de mon state.

    // Je vais donc passer cette fonction en prop de mon composant
    // et la réutiliser
    // N'oubliez pas de l'indiquer aussi dans le composant en prop
    // dans `App.svelte`
    await getRecipes();
  }
</script>

<article>
  <div class="article-btns">
    <button aria-label="Modifier">
      <div class="btn-icon">
        <Icon icon="typcn:pencil" width="20" height="20" />
      </div>
    </button>
    <button aria-label="Supprimer" onclick={() => removeRecipe(id)}>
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
