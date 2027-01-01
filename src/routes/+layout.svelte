<script lang="ts">
  import { resolve } from "$app/paths";
  import "$lib/globals.scss";
</script>

<svelte:head>
  <script
    defer
    data-domain="jweatherby.dev"
    src="https://plausible.io/js/plausible.js"
  ></script>
  <link
    rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/@picocss/pico@next/css/pico.min.css"
  />

  <!-- for PROD -->
  <script
    src="https://assets.paperwall.io/paperwall-bootstrap-v1.min.js"
    integrity="sha256-vTsIoxugrpZh4erU/NlGs1XgGq3ks5rorx6VJepE7+I="
    crossorigin="anonymous"
  ></script>

  <script type="application/javascript">
    window.onload = () =>
      buildWall({
        // siteToken: "Qhf7zPQWSi4", // paperwall.io

        // sandbox.paperwall.io
        mode: "sandbox",
        siteToken: "cFVyMdqPz3w",
        articleFinder: {
          selector: "blog-post",
          postUrls: [/\/posts\/.*/],
        },
        theme: {
          siteName: "jweatherby.dev",
          siteLogo: "/images/jw.dev-logo-sq.png",
        },
      });
  </script>
</svelte:head>

<nav class="container no-print">
  <ul>
    <li>
      <h1>
        <a class="brand" href={resolve("/")}>
          <img
            class="logo"
            src="/favicon.svg"
            alt="jw.dev"
            width="40"
            height="40"
          />
          Jamie Weatherby
        </a>
      </h1>
    </li>
  </ul>
  <ul>
    <li>
      <a role="button" href={resolve("/contact")}>Contact</a>
    </li>
  </ul>
</nav>
<div class="container">
  <slot />
</div>

<style lang="scss">
  a:hover {
    text-decoration: none;
  }
  .container {
    max-width: 700px;
  }
  h1 {
    margin: 0 0;
    // Keeps the header at its usual height, with the name level with Contact.
    padding-bottom: 5.5px;
  }
  .brand {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    color: var(--pico-contrast);
    font-size: 1.25rem;
    white-space: nowrap;
  }
  // The artwork fills about 63% of the tile, so 40px draws it at 25px.
  .logo {
    display: block;
    width: 40px;
    height: 40px;
    margin-block: -4px;
  }
  @media print {
    .no-print,
    .no-print * {
      display: none !important;
    }
    .container {
      max-width: 100vw;
    }
  }
</style>
