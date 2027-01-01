<script lang="ts">
  import { resolve } from "$app/paths";
  import { page } from "$app/state";
  import type { IPost } from "$lib/types";
  import { SUBSTACK_POSTS, SUBSTACK_URL, substackUrlFor } from "$lib/substack";

  import settings from "$settings";
  const metaInfo = {
    title: "jweatherby.dev",
    description: "The personal site of Jamie Weatherby",
    url: settings.ROOT_DOMAIN,
    image: settings.ROOT_DOMAIN + "/images/family-pic.png",
  };

  interface ListedPost {
    readonly key: string;
    readonly href: string;
    readonly title: string;
    readonly dateCreated: Date;
  }

  // A post that moved to Substack links there; the rest are still served here.
  const postHref = (slug: string): string =>
    substackUrlFor(slug) ?? resolve("/posts/[postSlug]", { postSlug: slug });

  const listed = (p: IPost): ListedPost => ({
    key: p.slug,
    href: postHref(p.slug),
    title: p.meta.title,
    dateCreated: p.meta.dateCreated,
  });

  const allPosts = page.data.posts as IPost[];
  const posts: ListedPost[] = [
    ...allPosts.filter((p) => p.meta.isPublished).map(listed),
    ...SUBSTACK_POSTS.map((p) => ({
      key: p.path,
      href: new URL(p.path, SUBSTACK_URL).href,
      title: p.title,
      dateCreated: p.dateCreated,
    })),
  ].sort((p1, p2) => (p2.dateCreated < p1.dateCreated ? -1 : 1));
  const unpubPosts = allPosts.filter((p) => !p.meta.isPublished).map(listed);
</script>

<svelte:head>
  <title>{metaInfo.title}</title>
  <meta property="description" content={metaInfo.description} />
  <meta property="og:url" content={metaInfo.url} />
  <meta property="og:title" content={metaInfo.title} />
  <meta property="og:image" content={metaInfo.image} />
  <meta property="og:description" content={metaInfo.description} />
  <meta property="og:type" content="website" />

  <meta property="twitter:url" content={metaInfo.url} />
  <meta property="twitter:title" content={metaInfo.title} />
  <meta property="twitter:image" content={metaInfo.image} />
  <meta property="twitter:description" content={metaInfo.description} />
  <meta property="twitter:card" content="summary" />
</svelte:head>
<article class="my-info">
  <figure class="profile-img">
    <img src="/images/profile-sq.png" alt="Jamie on a mountain" />
  </figure>
  <section class="about-article">
    <h3>Hi, I'm Jamie.</h3>
    <p>
      I've been in Software for 15 years, and most recently, Director of
      Software at Points (a Plusgrade company), based out of Toronto Canada.
    </p>
    <p>
      Outside of work, you can find me hacking at side projects, building
      elaborate Notion things, playing sports or boardgames, or hanging out with
      my family.
    </p>
    <p>These are the things I've built that are still hanging around:</p>
    <ul>
      <!-- <li>
        <a href="https://paperwall.io" target="_blank">Paperwall</a> - An aggregator
        / paywall solution providing single access to articles through a shared-billing platform.
      </li> -->
      <li>
        <a href="https://github.com/remry-ai/remry" target="_blank">Remry</a> Local AI
        memory you can browse and manage. Agent agnostic, but works best with Claude.
      </li>
      <li>
        <a href="https://tendee.co" target="_blank"><s>Tendee</s></a> - A versatile
        scheduling app with an emphasis on recurring events for sports teams -
        <button disabled class="secondary deprecated">shut down</button>
      </li>
      <li>
        <a href="https://isitbusy.today" target="_blank"><s>Is It Busy?</s></a> An AI
        native app that aggregates multiple sources of information to present a
        city&apos;s busyness on any given day -
        <button disabled class="secondary deprecated">shut down</button>
      </li>
      <li>
        <a href="https://www.notion.com/@jweatherby" target="_blank"
          >Notion templates</a
        >
        - Just the
        <a href="https://www.notion.com/templates/lean-coffee" target="_blank"
          >Lean Coffee template</a
        > for now, more to follow
      </li>
      <li>
        <a href="https://showboard.ca/" target="_blank"><s>Showboard</s></a> - A
        collaborative full-text bookmarking / archival / note taking tool with a
        pinterest like interface -
        <button disabled class="secondary deprecated">shut down</button>
      </li>
    </ul>
    <p>
      If you'd like to follow along with what I'm currently working on, or get
      in touch, you can find me on
      <a href="https://jweatherby.substack.com" target="_blank">Substack</a>,
      <a href="https://bsky.app/profile/jweatherby.bsky.social" target="_blank"
        >Bluesky</a
      >, or
      <a href="https://www.linkedin.com/in/jamieweatherby/" target="_blank"
        >LinkedIn</a
      >. You can also get in touch
      <a href={resolve("/contact")}>by email</a>.
    </p>
  </section>
</article>

<article>
  <h3 class="blog-title">Blog posts</h3>
  <ul>
    {#each posts as post (post.key)}
      <li>
        <!-- eslint-disable-next-line svelte/no-navigation-without-resolve -- postHref resolves internal links -->
        <a href={post.href}>{post.title}</a>
        - {post.dateCreated.toLocaleDateString("en-ca", {
          day: "numeric",
          month: "short",
          year: "numeric",
        })}
      </li>
    {/each}
  </ul>
  <ul class="hidden-posts">
    {#each unpubPosts as post (post.key)}
      <li>
        <!-- eslint-disable-next-line svelte/no-navigation-without-resolve -- postHref resolves internal links -->
        <a href={post.href}>{post.title}</a>
        - {post.dateCreated.toLocaleDateString("en-ca", {
          day: "numeric",
          month: "short",
          year: "numeric",
        })}
      </li>
    {/each}
  </ul>
</article>

<style lang="scss">
  .hidden-posts {
    display: none;
  }
  .my-info {
    margin-top: 2rem;
  }

  .profile-img {
    text-align: center;
  }

  .profile-img img {
    height: 150px;
    border-radius: 50%;
  }
  button.deprecated {
    padding: 0 4px;
    line-height: 1;
  }
</style>
