<script>
  import Markdown from "svelte-exmarkdown";
  import Icon from "@iconify/svelte";

  // Ici, je déclare des props qui sont des
  // sorte de variables à intégrer dans mon composant
  let { id, title, image, description, recipes = $bindable() } = $props();

  // Fonction de suppression d'une recette
  function removeRecipe(recipeIdToDelete) {
    // Je crée une copie de mon tableau de recettes
    // Ce tableau va récupérer tous les éléments
    // sauf celui dont l'id est égal à l'id de recette renseigné
    recipes = recipes.filter(
      (recipeParam) => recipeParam.id !== recipeIdToDelete
    );

    // On va attribuer la copie de notre tableau
    // sans l'élément supprimé
    // recipes = updatedRecipes;

    console.table($state.snapshot(recipes));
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
