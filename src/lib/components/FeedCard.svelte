<script lang="ts">
  import { CircleDot, CheckCheck, Quote, Repeat2 } from '@lucide/svelte';
  import { accountColorClass, accountLabel } from '$lib/accountColor';
  import { accountStore } from '$lib/accounts.svelte';
  import { COLUMN_ICONS } from '$lib/columnIcons';
  import type { FeedItem } from '$lib/feed';
  import type { Status } from '$lib/api/types';
  import { emojify, sanitizeHtml } from '$lib/html';
  import { lang, t, type Key } from '$lib/i18n';
  import { formatTime } from '$lib/time';
  import type { ColumnId } from '$lib/unread';
  import { safeHttpUrl } from '$lib/url';

  let { item, column, unread }: { item: FeedItem; column: ColumnId; unread: boolean } = $props();

  const labels: Record<FeedItem['kind'], Key> = {
    favourite: 'kindFavourite',
    reblog: 'kindReblog',
    quote: 'kindQuote',
    mention: 'kindMention',
    message: 'kindMessage',
    post: 'kindPost',
  };
  // Boosts and quotes have their own icons, everything else shows the icon of its column
  const Icon = $derived(item.kind === 'reblog' ? Repeat2 : item.kind === 'quote' ? Quote : COLUMN_ICONS[column]);
  const avatar = $derived(safeHttpUrl(item.from.avatar));
  // Boosts of other people's posts show the boosted post
  const shown = $derived(item.status?.reblog ?? item.status);
  const link = $derived(safeHttpUrl(shown?.url));
  const owner = $derived(accountStore.list.find((a) => a.key === item.accountKey));
  const ownerAvatar = $derived(safeHttpUrl(owner?.avatar));
  // The quoted post is shown one level deep: a quote inside the quoted post is not followed. Only an accepted quote may be shown.
  const quoted = $derived(shown?.quote?.state === 'accepted' ? (shown.quote.quoted_status ?? null) : null);
  const quotedLink = $derived(safeHttpUrl(quoted?.url));
  const quotedAvatar = $derived(safeHttpUrl(quoted?.account.avatar));

  function mediaOf(status: Status) {
    return status.media_attachments.flatMap((m) => {
      const src = safeHttpUrl(m.preview_url);
      return src ? [{ id: m.id, src, alt: m.description ?? '', video: m.type === 'video' || m.type === 'gifv' }] : [];
    });
  }
  const time = $derived(formatTime(item.createdAt, Date.now(), lang));
  const fullTime = $derived(new Date(item.createdAt).toLocaleString());
</script>

{#snippet attachments(status: Status)}
  {@const media = mediaOf(status)}
  {#if media.length}
    <ul class="media" aria-label={t('media')}>
      {#each media as m (m.id)}
        <li><img src={m.src} alt={m.alt} loading="lazy" />{#if m.video}<span class="play" aria-hidden="true"></span>{/if}</li>
      {/each}
    </ul>
  {/if}
{/snippet}

{#snippet body(status: Status, hideFallback: boolean)}
  {#if status.spoiler_text || (status.sensitive && mediaOf(status).length)}
    <details>
      <summary>{@html status.spoiler_text ? emojify(status.spoiler_text, status.emojis) : t('sensitiveMedia')}</summary>
      {#if status.content}<div class="content" class:quoting={hideFallback}>{@html sanitizeHtml(status.content, status.emojis)}</div>{/if}
      {@render attachments(status)}
    </details>
  {:else}
    {#if status.content}<div class="content" class:quoting={hideFallback}>{@html sanitizeHtml(status.content, status.emojis)}</div>{/if}
    {@render attachments(status)}
  {/if}
{/snippet}

<article class="card {accountColorClass(item.accountKey, accountStore.list.map((a) => a.key))}" class:unread>
  <div class="top">
    {#if owner}
      <span class="account" title={owner.acct}>
        {#if ownerAvatar}<img src={ownerAvatar} alt="" width="14" height="14" />{/if}
        <span>{accountLabel(owner.acct, accountStore.list.map((a) => a.acct))}</span>
      </span>
    {/if}
    <span class="meta">
      {#if link}
        <a href={link} target="_blank" rel="noopener noreferrer" title={fullTime}><time datetime={item.createdAt}>{time}</time></a>
      {:else}
        <time datetime={item.createdAt} title={fullTime}>{time}</time>
      {/if}
      <!-- The state is shown by the edge color and this icon, the card itself looks the same -->
      {#if unread}
        <span class="state unread-icon" title={t('unreadItem')}><CircleDot size={16} aria-label={t('unreadItem')} /></span>
      {:else}
        <span class="state" title={t('readItem')}><CheckCheck size={16} aria-label={t('readItem')} /></span>
      {/if}
    </span>
  </div>

  <header>
    {#if avatar}<img class="avatar" src={avatar} alt="" width="36" height="36" loading="lazy" />{/if}
    <div class="who">
      <strong>{@html emojify(item.from.displayName, item.from.emojis)}</strong>
      <small>{item.from.acct}</small>
    </div>
  </header>

  <p class="action {item.kind}"><Icon size={14} aria-hidden="true" /> {t(labels[item.kind])}</p>

  {#if shown}
    {@render body(shown, quoted !== null)}
    {#if quoted}
      <blockquote class="quoted">
        <div class="quote-author">
          {#if quotedAvatar}<img src={quotedAvatar} alt="" width="16" height="16" loading="lazy" />{/if}
          <strong>{@html emojify(quoted.account.display_name || quoted.account.acct, quoted.account.emojis)}</strong>
          {#if quotedLink}
            <a href={quotedLink} target="_blank" rel="noopener noreferrer"><small>{quoted.account.acct}</small></a>
          {:else}
            <small>{quoted.account.acct}</small>
          {/if}
        </div>
        {@render body(quoted, false)}
      </blockquote>
    {/if}
  {/if}

</article>

<style>
  .card {
    padding: 0.6rem 0.75rem;
    margin-bottom: 0.6rem;
    background: var(--ctp-mantle);
    border: 1px solid var(--ctp-surface0);
    /* The account's color on the left edge shows which account the item belongs to, dimmed once read */
    border-left: 3px solid color-mix(in srgb, var(--account) 45%, transparent);
    border-radius: 0.5rem;
    overflow-wrap: anywhere;
    color: var(--ctp-text);
  }
  .card.unread {
    border-left-color: var(--account);
  }
  header {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }
  .avatar {
    border-radius: 50%;
    background: var(--ctp-surface1);
  }
  .who {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
    line-height: 1.2;
  }
  small {
    color: var(--ctp-subtext0);
    font-size: 0.8rem;
  }
  .state {
    display: inline-flex;
    color: var(--ctp-surface2);
  }
  .state.unread-icon {
    color: var(--account);
  }
  .action {
    display: flex;
    align-items: center;
    gap: 0.3rem;
    margin: 0.35rem 0 0;
    font-size: 0.8rem;
    color: var(--ctp-subtext0);
  }
  .action.favourite {
    color: var(--ctp-yellow);
  }
  .action.reblog {
    color: var(--ctp-green);
  }
  .action.quote {
    color: var(--ctp-teal);
  }
  .action.mention {
    color: var(--ctp-blue);
  }
  .action.message {
    color: var(--ctp-peach);
  }
  .action.post {
    color: var(--ctp-mauve);
  }
  .content {
    margin-top: 0.35rem;
  }
  /* Custom emojis are images that scale with the text */
  :global(.emoji) {
    height: 1.3em;
    width: auto;
    vertical-align: -0.3em;
  }
  .content :global(p) {
    margin: 0 0 0.5rem;
  }
  .content :global(p:last-child) {
    margin-bottom: 0;
  }
  .content :global(a) {
    color: var(--ctp-blue);
  }
  /* The quoted post is shown below, so the "RE:" link Mastodon puts before the text would only repeat it */
  .content.quoting :global(.quote-inline) {
    display: none;
  }
  .quoted {
    margin: 0.5rem 0 0;
    padding: 0.4rem 0.6rem;
    border: 1px solid var(--ctp-surface1);
    border-radius: 0.4rem;
    background: var(--ctp-base);
  }
  .quote-author {
    display: flex;
    align-items: center;
    gap: 0.4rem;
    min-width: 0;
  }
  .quote-author img {
    border-radius: 50%;
  }
  .quote-author a {
    color: var(--ctp-subtext0);
  }
  .content :global(.invisible) {
    display: none;
  }
  .content :global(.ellipsis)::after {
    content: '\2026';
  }
  summary {
    cursor: pointer;
    margin-top: 0.35rem;
    color: var(--ctp-peach);
  }
  .media {
    list-style: none;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(7rem, 1fr));
    gap: 0.3rem;
    margin: 0.5rem 0 0;
    padding: 0;
  }
  .media li {
    position: relative;
    overflow: hidden;
    border-radius: 0.4rem;
    background: var(--ctp-crust);
  }
  .media img {
    display: block;
    width: 100%;
    max-height: 14rem;
    object-fit: cover;
  }
  .play {
    position: absolute;
    inset: 50% auto auto 50%;
    width: 0;
    height: 0;
    transform: translate(-30%, -50%);
    border-style: solid;
    border-width: 0.7rem 0 0.7rem 1.1rem;
    border-color: transparent transparent transparent var(--ctp-text);
    filter: drop-shadow(0 0 4px rgb(0 0 0 / 0.7));
  }
  .top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.5rem;
    margin-bottom: 0.5rem;
    font-size: 0.75rem;
    color: var(--ctp-subtext0);
  }
  /* A chip in the account's color: which of your accounts this concerns */
  .account {
    display: inline-flex;
    align-items: center;
    gap: 0.3rem;
    min-width: 0;
    padding: 0.05rem 0.5rem 0.05rem 0.25rem;
    color: var(--account);
    background: color-mix(in srgb, var(--account) 14%, transparent);
    border-radius: 1rem;
  }
  .account span {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .account img {
    border-radius: 50%;
  }
  .meta {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    flex-shrink: 0;
  }
  .top a {
    color: inherit;
  }
</style>
