<script>
  let { filterRecipeName = $bindable() } = $props();
</script>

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

<style>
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
</style>
