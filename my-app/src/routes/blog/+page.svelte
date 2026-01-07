<script>
    import { supabase } from '$lib/supabaseClient';
    import { onMount } from 'svelte';
    
    let posts = [];
    let loading = true;
    
    onMount(async () => {
      const { data, error } = await supabase
        .from('posts')
        .select('*')
        .order('created_at', { ascending: false });
      
      if (error) {
        console.error(error);
      } else {
        posts = data;
      }
      loading = false;
    });
  </script>
  
  <main>
    <h1>Blog</h1>
    
    {#if loading}
      <p>Loading posts...</p>
    {:else if posts.length === 0}
      <p>No posts yet</p>
    {:else}
      {#each posts as post}
        <article>
          <h2>{post.title}</h2>
          <p>{post.content}</p>
          <time>{new Date(post.created_at).toLocaleDateString()}</time>
        </article>
      {/each}
    {/if}
  </main>