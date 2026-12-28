---
title: Writing
---

[Back to the portfolio](index.md#)writing)

# Writing

## Short fiction

- [An Artist’s Touch (Dan / Goat)](an-artists-touch.md) <span class="writing-tag"><button type="button" aria-label="18+" aria-expanded="false"><span aria-hidden="true">🔞</span></button><span class="writing-tag-label" aria-hidden="true">18+</span></span> <span class="writing-tag"><button type="button" aria-label="Explicit sexual content" aria-expanded="false"><span aria-hidden="true">🌶️</span></button><span class="writing-tag-label" aria-hidden="true">Explicit sexual content</span></span>
- [Burning Love (Goat / Bug)](burning-love.md) <span class="writing-tag"><button type="button" aria-label="18+" aria-expanded="false"><span aria-hidden="true">🔞</span></button><span class="writing-tag-label" aria-hidden="true">18+</span></span> <span class="writing-tag"><button type="button" aria-label="Explicit sexual content" aria-expanded="false"><span aria-hidden="true">🌶️</span></button><span class="writing-tag-label" aria-hidden="true">Explicit sexual content</span></span>
- [Dark Waters (Woman / Pond)](dark-waters.md) <span class="writing-tag"><button type="button" aria-label="18+" aria-expanded="false"><span aria-hidden="true">🔞</span></button><span class="writing-tag-label" aria-hidden="true">18+</span></span> <span class="writing-tag"><button type="button" aria-label="Explicit sexual content" aria-expanded="false"><span aria-hidden="true">🌶️</span></button><span class="writing-tag-label" aria-hidden="true">Explicit sexual content</span></span>

## A Friend in the Dark

- [First-year memorial post](memorial-post-2024.md) <span class="writing-tag"><button type="button" aria-label="Grief and loss" aria-expanded="false"><span aria-hidden="true">🕯️</span></button><span class="writing-tag-label" aria-hidden="true">Grief and loss</span></span>
- [The Cat — Year Three Essay](cat-year-three-essay.md) <span class="writing-tag"><button type="button" aria-label="Grief and loss" aria-expanded="false"><span aria-hidden="true">🕯️</span></button><span class="writing-tag-label" aria-hidden="true">Grief and loss</span></span>

## Lyrics

- [Frosty Road, Take Me Home](frosty-road-take-me-home.md) <span class="writing-tag"><button type="button" aria-label="Lyrics" aria-expanded="false"><span aria-hidden="true">📝</span></button><span class="writing-tag-label" aria-hidden="true">Lyrics</span></span> <span class="writing-tag"><button type="button" aria-label="Ukulele" aria-expanded="false"><span aria-hidden="true">🎶</span></button><span class="writing-tag-label" aria-hidden="true">Ukulele</span></span>

<style>
  .writing-tag {
    position: relative;
    display: inline-block;
    vertical-align: middle;
  }
  .writing-tag button {
    padding: 0.15em 0.35em;
    border: 1px solid currentColor;
    border-radius: 0.4em;
    background: transparent;
    color: inherit;
    font: inherit;
    line-height: 1.3;
    cursor: pointer;
  }
  .writing-tag-label {
    display: none;
    position: absolute;
    z-index: 1;
    top: calc(100% + 0.25em);
    right: 0;
    width: max-content;
    max-width: 85vw;
    padding: 0.25em 0.55em;
    border-radius: 0.3em;
    background: #222;
    color: #fff;
    font-size: 0.85em;
    pointer-events: none;
  }
  .writing-tag:focus-within .writing-tag-label,
  .writing-tag button[aria-expanded="true"] + .writing-tag-label {
    display: block;
  }
  @media (hover: hover) {
    .writing-tag:hover .writing-tag-label { display: block; }
  }
</style>

<script>
  const writingTags = [...document.querySelectorAll('.writing-tag button')];
  function closeWritingTags(except) {
    for (const tag of writingTags) {
      if (tag !== except) tag.setAttribute('aria-expanded', 'false');
    }
  }
  document.addEventListener('click', (event) => {
    const tag = event.target.closest('.writing-tag button');
    closeWritingTags(tag);
    if (tag) {
      const expanded = tag.getAttribute('aria-expanded') === 'true';
      tag.setAttribute('aria-expanded', String(!expanded));
      if (expanded) tag.blur();
    }
  });
  document.addEventListener('keydown', (event) => {
    if (event.key === 'Escape') {
      closeWritingTags();
      if (writingTags.includes(document.activeElement)) document.activeElement.blur();
    }
  });
</script>
