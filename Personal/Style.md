#meta

```space-style
@import url('https://fonts.googleapis.com/css2?family=Geist+Mono:ital,wght@0,100..900;1,100..900&display=swap');

* {
  --editor-width: 95% !important;
}

#sb-root {
  --editor-font: "Geist Mono" !important;
  --ui-font: "Geist Mono" !important;
}
```

```css
* {
  --editor-width: 95% !important;
}

/* Fold frontmatter down to one line when the cursor is not inside it. */
.sb-frontmatter.sb-line-frontmatter-outside:has(+ .sb-frontmatter) ~ .sb-frontmatter {
  display: none;
}

html[data-theme='dark'] {
  .taskManager,
  #sb-taskeditor {
    --task-header-bg: var(--editor-widget-background-color) !important;
  }
}

html[data-theme='light'] {
  .taskManager,
  #sb-taskeditor {
    --task-header-bg: var(--editor-widget-background-color) !important;
  }
}

:not(.sb-line-ul) + .sb-line-ul:has(+ .sb-line-ul) {
  margin-top: 20px;
}

/* sb-main .cm-editor .taskManager {
  font-size: 1em !important;
} */
```

### Solarized

```css
/* SilverBullet — Solarize
   Light: Solarized Light palette
   Dark:  Solarized Dark palette
*/

/* ─────────────────────────────────────────────────────────────
   Canonical Solarized palette
   base03  #002b36   darkest bg (dark theme)
   base02  #073642   dark bg highlights
   base01  #586e75   dark theme comments / light theme optional emphasis
   base00  #657b83   dark theme body text / light theme optional body text
   base0   #839496   dark theme body text
   base1   #93a1a1   dark theme comments / light theme optional emphasis
   base2   #eee8d5   light bg highlights
   base3   #fdf6e3   lightest bg (light theme)
   yellow  #b58900
   orange  #cb4b16
   red     #dc322f
   magenta #d33682
   violet  #6c71c4
   blue    #268bd2
   cyan    #2aa198
   green   #859900
───────────────────────────────────────────────────────────── */

/* ── Light theme palette ── */
html {
  --sol-base03:  #002b36;
  --sol-base02:  #073642;
  --sol-base01:  #586e75;
  --sol-base00:  #657b83;
  --sol-base0:   #839496;
  --sol-base1:   #93a1a1;
  --sol-base2:   #eee8d5;
  --sol-base3:   #fdf6e3;
  --sol-yellow:  #b58900;
  --sol-orange:  #cb4b16;
  --sol-red:     #dc322f;
  --sol-magenta: #d33682;
  --sol-violet:  #6c71c4;
  --sol-blue:    #268bd2;
  --sol-cyan:    #2aa198;
  --sol-green:   #859900;

  /* Semantic roles — light */
  --crust:    var(--sol-base2);
  --mantle:   #e5dfc8;          /* slightly darker than base2 */
  --base:     var(--sol-base3);
  --surface0: var(--sol-base2);
  --surface1: #ddd8c2;
  --surface2: #cdc9b4;
  --overlay0: var(--sol-base1);
  --overlay1: var(--sol-base0);
  --overlay2: var(--sol-base00);
  --subtext0: var(--sol-base01);
  --subtext1: var(--sol-base01);
  --text:     var(--sol-base02);

  --lavender: var(--sol-violet);
  --blue:     var(--sol-blue);
  --sapphire: var(--sol-cyan);
  --sky:      var(--sol-cyan);
  --teal:     var(--sol-cyan);
  --green:    var(--sol-green);
  --yellow:   var(--sol-yellow);
  --peach:    var(--sol-orange);
  --maroon:   var(--sol-orange);
  --red:      var(--sol-red);
  --mauve:    var(--sol-magenta);
  --pink:     var(--sol-magenta);
  --flamingo: var(--sol-red);
  --rosewater:var(--sol-orange);
}

/* ── Dark theme palette ── */
html[data-theme="dark"] {
  --sol-base03:  #002b36;
  --sol-base02:  #073642;
  --sol-base01:  #586e75;
  --sol-base00:  #657b83;
  --sol-base0:   #839496;
  --sol-base1:   #93a1a1;
  --sol-base2:   #eee8d5;
  --sol-base3:   #fdf6e3;
  --sol-yellow:  #b58900;
  --sol-orange:  #cb4b16;
  --sol-red:     #dc322f;
  --sol-magenta: #d33682;
  --sol-violet:  #6c71c4;
  --sol-blue:    #268bd2;
  --sol-cyan:    #2aa198;
  --sol-green:   #859900;

  /* Semantic roles — dark */
  --crust:    var(--sol-base03);
  --mantle:   var(--sol-base02);
  --base:     #00212b;          /* slightly deeper than base03 for bg */
  --surface0: var(--sol-base02);
  --surface1: var(--sol-base01);
  --surface2: var(--sol-base00);
  --overlay0: var(--sol-base00);
  --overlay1: var(--sol-base0);
  --overlay2: var(--sol-base1);
  --subtext0: var(--sol-base0);
  --subtext1: var(--sol-base1);
  --text:     var(--sol-base1);

  --lavender: var(--sol-violet);
  --blue:     var(--sol-blue);
  --sapphire: var(--sol-cyan);
  --sky:      var(--sol-cyan);
  --teal:     var(--sol-cyan);
  --green:    var(--sol-green);
  --yellow:   var(--sol-yellow);
  --peach:    var(--sol-orange);
  --maroon:   var(--sol-orange);
  --red:      var(--sol-red);
  --mauve:    var(--sol-magenta);
  --pink:     var(--sol-magenta);
  --flamingo: var(--sol-red);
  --rosewater:var(--sol-orange);
}

/* ── Shared SilverBullet UI variables ── */
html, html[data-theme="dark"] {
  --root-background-color: var(--base);
  --root-color: var(--text);
  --ui-accent-color: var(--sapphire);   /* Solarized cyan is the Logseq accent */
  --highlight-color: color-mix(in srgb, var(--yellow), transparent 75%);
  --link-color: var(--blue);
  --link-missing-color: var(--red);
  --meta-color: inherit;
  --meta-subtle-color: var(--subtext0);
  --subtle-color: var(--subtext1);
  --subtle-background-color: color-mix(in srgb, var(--surface1), transparent 75%);

  /* Top bar */
  --top-color: inherit;
  --top-background-color: var(--crust);
  --top-border-color: var(--surface0);
  --top-sync-error-color: var(--red);
  --top-sync-error-background-color: var(--crust);
  --top-saved-color: var(--text);
  --top-unsaved-color: var(--subtext0);
  --top-loading-color: var(--overlay1);

  /* Panels */
  --panel-background-color: var(--base);
  --panel-border-color: var(--base);
  --bhs-background-color: var(--base);
  --bhs-border-color: var(--mantle);

  /* Modal */
  --modal-color: inherit;
  --modal-background-color: var(--base);
  --modal-border-color: var(--mantle);
  --modal-header-label-color: var(--ui-accent-color);
  --modal-help-background-color: var(--mantle);
  --modal-help-color: var(--subtext0);
  --modal-selected-option-background-color: var(--ui-accent-color);
  --modal-selected-option-color: var(--base);
  --modal-hint-background-color: var(--ui-accent-color);
  --modal-hint-color: var(--base);
  --modal-description-color: inherit;

  /* Notifications */
  --notifications-background-color: inherit;
  --notifications-border-color: var(--surface0);
  --notification-info-background-color: color-mix(in srgb, var(--blue), #FFF 80%);
  --notification-error-background-color: color-mix(in srgb, var(--red), #FFF 80%);

  /* Action buttons */
  --action-button-background-color: transparent;
  --action-button-color: var(--text);
  --action-button-hover-color: var(--blue);
  --action-button-active-color: var(--blue);

  /* Editor core */
  --editor-caret-color: var(--sapphire);
  --editor-selection-background-color: color-mix(in srgb, var(--ui-accent-color), transparent 75%);
  --editor-panels-bottom-color: var(--subtext0);
  --editor-panels-bottom-background-color: var(--mantle);
  --editor-panels-bottom-border-color: var(--mantle);
  --editor-completion-detail-color: var(--subtext0);
  --editor-completion-detail-selected-color: var(--base);

  /* Editor content */
  --editor-list-bullet-color: var(--sapphire);
  --editor-heading-color: var(--sol-blue);
  --editor-heading-meta-color: var(--meta-subtle-color);
  --editor-hashtag-background-color: var(--ui-accent-color);
  --editor-hashtag-color: var(--base);
  --editor-hashtag-border-color: var(--ui-accent-color);
  --editor-ruler-color: var(--subtext0);

  /* Editor — code & links */
  --editor-code-color: var(--text);
  --editor-naked-url-color: var(--link-color);
  --editor-link-color: var(--link-color);
  --editor-link-url-color: var(--link-color);
  --editor-wiki-link-page-color: var(--link-color);
  --editor-wiki-link-page-background-color: transparent;
  --editor-wiki-link-page-missing-color: var(--link-missing-color);
  --editor-link-meta-color: var(--meta-subtle-color);
  --editor-named-anchor-color: var(--meta-subtle-color);

  /* Editor — command buttons */
  --editor-command-button-color: inherit;
  --editor-command-button-background-color: var(--mantle);
  --editor-command-button-hover-background-color: inherit;
  --editor-command-button-meta-color: var(--meta-subtle-color);
  --editor-command-button-border-color: var(--crust);

  /* Editor — meta */
  --editor-line-meta-color: var(--meta-subtle-color);
  --editor-meta-color: var(--meta-color);

  /* Editor — tables */
  --editor-table-head-background-color: var(--sol-blue);
  --editor-table-head-color: var(--base);
  --editor-table-even-background-color: var(--mantle);

  /* Editor — blockquotes */
  --editor-blockquote-background-color: var(--subtle-background-color);
  --editor-blockquote-color: var(--subtle-color);
  --editor-blockquote-border-color: var(--sapphire);

  /* Editor — code blocks */
  --editor-code-background-color: var(--subtle-background-color);
  --editor-struct-color: var(--red);
  --editor-highlight-background-color: var(--highlight-color);

  /* Editor — syntax highlighting (Solarized standard mappings) */
  --editor-code-comment-color: var(--sol-base01);
  --editor-code-variable-color: var(--sol-blue);
  --editor-code-typename-color: var(--sol-yellow);
  --editor-code-string-color: var(--sol-cyan);
  --editor-code-number-color: var(--sol-magenta);
  --editor-code-operator-color: var(--sol-green);
  --editor-code-info-color: var(--subtle-color);
  --editor-code-atom-color: var(--sol-orange);

  /* Editor — admonitions */
  --editor-admonition-note-border-color: var(--sapphire);
  --editor-admonition-note-background-color: color-mix(in srgb, var(--sapphire), transparent 90%);
  --editor-admonition-warning-border-color: var(--peach);
  --editor-admonition-warning-background-color: color-mix(in srgb, var(--peach), transparent 90%);

  /* Editor — frontmatter */
  --editor-frontmatter-background-color: var(--subtle-background-color);
  --editor-frontmatter-color: var(--subtle-color);
  --editor-frontmatter-marker-color: var(--maroon);

  /* Editor — widgets & tasks */
  --editor-widget-background-color: var(--base);
  --editor-task-marker-color: var(--subtle-color);
  --editor-task-state-color: var(--subtle-color);
  --editor-directive-color: var(--text);
  --editor-directive-background-color: var(--subtle-background-color);

  --editor-width: 900px;
}

/* ── Chunky block caret ── */
#sb-main .cm-editor .cm-cursor,
#sb-main .cm-editor .cm-dropCursor {
  border-left: none !important;
  background-color: color-mix(in srgb, var(--sol-cyan), transparent 45%) !important;
  width: 0.55ch !important;
  border-radius: 3px !important;
  margin-left: -1px;
}

/* ── Dark-specific overrides ── */
html[data-theme="dark"] {
  --notification-info-background-color: var(--blue);
  --notification-error-background-color: var(--red);
  --editor-completion-detail-selected-color: var(--text);
}

html[data-theme="dark"] .sb-notifications {
  color: var(--base);
}

html[data-theme="dark"] #sb-main .cm-editor .sb-highlight {
  color: var(--base);
  background-color: color-mix(in srgb, var(--yellow), transparent 20%);
  padding: 0px 5px;
}

```

### Catppuccin Mocha

```css
/* SilverBullet — Catppuccin Mocha
   Light: Catppuccin Latte palette
   Dark:  Catppuccin Mocha palette
*/

/* ─────────────────────────────────────────────────────────────
   Latte (light) canonical palette
   overlay0  #9ca0b7    body text / inline code
   overlay1  #8c8fa1    subtle emphasis
   overlay2  #7c7f93    comments / secondary text
   subtext0  #6c6f85    body text (dark on light)
   subtext1  #5c5f77    secondary body
   text      #4c4f69    primary text
   lavender  #7287fd
   sapphire  #1e66f5
   blue      #1e66f5
   sky       #04a5e5
   teal      #179299
   green     #40a02b
   yellow    #df8e1d
   peach     #fe640b
   maroon    #e64553
   red       #d20f39
   mauve     #8839ef
   pink      #ea76cb
   flamingo  #dd7878
   rosewater #fab387
   crust     #ccd0da
   mantle    #eff1f5
   base      #e6e9ef
   surface0  #dce0e8
   surface1  #ccccc4
   surface2  #bccbd4

   Mocha (dark) canonical palette
   crust     #181825    deepest bg
   mantle    #1e1e2e    dark bg highlights
   base      #313244    slightly lighter than base03 for contrast
   surface0  #1e1e2e    surface layer
   surface1  #313244    elevated surface
   surface2  #45475a    secondary elevation
   overlay0  #6c7086    muted text
   overlay1  #7f849c    subtle emphasis
   overlay2  #9399b2    secondary text
   subtext0  #a6adc8    body text (dark theme)
   subtext1  #bac2de    primary text
   text      #cdd6f4    main text
   lavender  #89b4fa
   sapphire  #57afef
   blue      #89dceb
   sky       #04a5e5
   teal      #94e2d5
   green     #a6e3a1
   yellow    #f9e2af
   peach     #fab387
   maroon    #f5c2e7
   red       #f38ba8
   mauve     #cba6f7
   pink      #f5c2e7
   flamingo  #f2cdcd
   rosewater #f5e0dc

───────────────────────────────────────────────────────────── */

/* ── Light theme palette (Latte) ── */
html {
  --lat-overlay0:     #9ca0b7;
  --lat-overlay1:     #8c8fa1;
  --lat-overlay2:     #7c7f93;
  --lat-subtext0:     #6c6f85;
  --lat-subtext1:     #5c5f77;
  --lat-text:         #4c4f69;
  --lat-lavender:     #7287fd;
  --lat-sapphire:     #1e66f5;
  --lat-blue:         #1e66f5;
  --lat-sky:          #04a5e5;
  --lat-teal:         #179299;
  --lat-green:        #40a02b;
  --lat-yellow:       #df8e1d;
  --lat-peach:        #fe640b;
  --lat-maroon:       #e64553;
  --lat-red:          #d20f39;
  --lat-mauve:        #8839ef;
  --lat-pink:         #ea76cb;
  --lat-flamingo:     #dd7878;
  --lat-rosewater:    #fab387;
  --lat-crust:        #ccd0da;
  --lat-mantle:       #eff1f5;
  --lat-base:         #e6e9ef;
  --lat-surface0:     #dce0e8;
  --lat-surface1:     #ccccc4;
  --lat-surface2:     #bccbd4;

  /* Semantic roles — light */
  --crust:    var(--lat-crust);
  --mantle:   var(--lat-mantle);
  --base:     var(--lat-base);
  --surface0: var(--lat-surface0);
  --surface1: #e3e6ec;
  --surface2: #d4d7de;
  --overlay0: var(--lat-overlay0);
  --overlay1: var(--lat-overlay1);
  --overlay2: var(--lat-overlay2);
  --subtext0: var(--lat-subtext0);
  --subtext1: var(--lat-subtext1);
  --text:     var(--lat-text);

  --lavender:     var(--lat-lavender);
  --blue:         var(--lat-sapphire);
  --sapphire:     var(--lat-sapphire);
  --sky:          var(--lat-sky);
  --teal:         var(--lat-teal);
  --green:        var(--lat-green);
  --yellow:       var(--lat-yellow);
  --peach:        var(--lat-peach);
  --maroon:       var(--lat-maroon);
  --red:          var(--lat-red);
  --mauve:        var(--lat-mauve);
  --pink:         var(--lat-pink);
  --flamingo:     var(--lat-flamingo);
  --rosewater:    var(--lat-rosewater);
}

/* ── Dark theme palette (Mocha) ── */
html[data-theme="dark"] {
  --moch-crust:     #181825;
  --moch-mantle:    #1e1e2e;
  --moch-base:      #181825;
  --moch-surface0:  #1e1e2e;
  --moch-surface1:  #313244;
  --moch-surface2:  #45475a;
  --moch-overlay0:  #6c7086;
  --moch-overlay1:  #7f849c;
  --moch-overlay2:  #9399b2;
  --moch-subtext0:  #a6adc8;
  --moch-subtext1:  #bac2de;
  --moch-text:      #cdd6f4;
  --moch-lavender:  #89b4fa;
  --moch-sapphire:  #57afef;
  --moch-blue:      #89dceb;
  --moch-sky:       #04a5e5;
  --moch-teal:      #94e2d5;
  --moch-green:     #a6e3a1;
  --moch-yellow:    #f9e2af;
  --moch-peach:     #fab387;
  --moch-maroon:    #f5c2e7;
  --moch-red:       #f38ba8;
  --moch-mauve:     #cba6f7;
  --moch-pink:      #f5c2e7;
  --moch-flamingo:  #f2cdcd;
  --moch-rosewater: #f5e0dc;

  /* Semantic roles — dark */
  --crust:    var(--moch-crust);
  --mantle:   var(--moch-mantle);
  --base:     var(--moch-base);
  --surface0: var(--moch-surface0);
  --surface1: var(--moch-surface1);
  --surface2: var(--moch-surface2);
  --overlay0: var(--moch-overlay0);
  --overlay1: var(--moch-overlay1);
  --overlay2: var(--moch-overlay2);
  --subtext0: var(--moch-subtext0);
  --subtext1: var(--moch-subtext1);
  --text:     var(--moch-text);

  --lavender:     var(--moch-lavender);
  --blue:         var(--moch-sapphire);
  --sapphire:     var(--moch-sapphire);
  --sky:          var(--moch-sky);
  --teal:         var(--moch-teal);
  --green:        var(--moch-green);
  --yellow:       var(--moch-yellow);
  --peach:        var(--moch-peach);
  --maroon:       var(--moch-maroon);
  --red:          var(--moch-red);
  --mauve:        var(--moch-mauve);
  --pink:         var(--moch-pink);
  --flamingo:     var(--moch-flamingo);
  --rosewater:    var(--moch-rosewater);
}

/* ── Shared SilverBullet UI variables ── */
html, html[data-theme="dark"] {
  --root-background-color: var(--base);
  --root-color: var(--text);
  --ui-accent-color: var(--sapphire);
  --highlight-color: color-mix(in srgb, var(--yellow), transparent 82%);
  --link-color: var(--blue);
  --link-missing-color: var(--red);
  --meta-color: inherit;
  --meta-subtle-color: var(--subtext0);
  --subtle-color: var(--subtext1);
  --subtle-background-color: color-mix(in srgb, var(--surface1), transparent 85%);

  /* Top bar */
  --top-color: inherit;
  --top-background-color: var(--crust);
  --top-border-color: var(--surface0);
  --top-sync-error-color: var(--red);
  --top-sync-error-background-color: var(--crust);
  --top-saved-color: var(--text);
  --top-unsaved-color: var(--subtext0);
  --top-loading-color: var(--overlay1);

  /* Panels */
  --panel-background-color: var(--base);
  --panel-border-color: var(--surface0);
  --bhs-background-color: var(--base);
  --bhs-border-color: var(--mantle);

  /* Modal */
  --modal-color: inherit;
  --modal-background-color: var(--base);
  --modal-border-color: var(--surface1);
  --modal-header-label-color: var(--ui-accent-color);
  --modal-help-background-color: var(--mantle);
  --modal-help-color: var(--subtext0);
  --modal-selected-option-background-color: var(--ui-accent-color);
  --modal-selected-option-color: var(--base);
  --modal-hint-background-color: var(--ui-accent-color);
  --modal-hint-color: var(--base);
  --modal-description-color: inherit;

  /* Notifications */
  --notifications-background-color: inherit;
  --notifications-border-color: var(--surface0);
  --notification-info-background-color: color-mix(in srgb, var(--blue), white 78%);
  --notification-error-background-color: color-mix(in srgb, var(--red), white 78%);

  /* Action buttons */
  --action-button-background-color: transparent;
  --action-button-color: var(--text);
  --action-button-hover-color: var(--blue);
  --action-button-active-color: var(--blue);

  /* Editor core */
  --editor-caret-color: var(--sapphire);
  --editor-selection-background-color: color-mix(in srgb, var(--ui-accent-color), transparent 72%);
  --editor-panels-bottom-color: var(--subtext0);
  --editor-panels-bottom-background-color: var(--mantle);
  --editor-panels-bottom-border-color: var(--mantle);
  --editor-completion-detail-color: var(--subtext0);
  --editor-completion-detail-selected-color: var(--base);

  /* Editor content */
  --editor-list-bullet-color: var(--sapphire);
  --editor-heading-color: var(--mauve);
  --editor-heading-meta-color: var(--meta-subtle-color);
  --editor-hashtag-background-color: var(--ui-accent-color);
  --editor-hashtag-color: var(--base);
  --editor-hashtag-border-color: var(--ui-accent-color);
  --editor-ruler-color: var(--subtext0);

  /* Editor — code & links */
  --editor-code-color: var(--text);
  --editor-naked-url-color: var(--link-color);
  --editor-link-color: var(--link-color);
  --editor-link-url-color: var(--link-color);
  --editor-wiki-link-page-color: var(--link-color);
  --editor-wiki-link-page-background-color: transparent;
  --editor-wiki-link-page-missing-color: var(--link-missing-color);
  --editor-link-meta-color: var(--meta-subtle-color);
  --editor-named-anchor-color: var(--meta-subtle-color);

  /* Editor — command buttons */
  --editor-command-button-color: inherit;
  --editor-command-button-background-color: var(--mantle);
  --editor-command-button-hover-background-color: inherit;
  --editor-command-button-meta-color: var(--meta-subtle-color);
  --editor-command-button-border-color: var(--crust);

  /* Editor — meta */
  --editor-line-meta-color: var(--meta-subtle-color);
  --editor-meta-color: var(--meta-color);

  /* Editor — tables */
  --editor-table-head-background-color: var(--ui-accent-color);
  --editor-table-head-color: var(--base);
  --editor-table-even-background-color: var(--mantle);

  /* Editor — blockquotes */
  --editor-blockquote-background-color: var(--subtle-background-color);
  --editor-blockquote-color: var(--subtle-color);
  --editor-blockquote-border-color: var(--teal);

  /* Editor — code blocks */
  --editor-code-background-color: var(--subtle-background-color);
  --editor-struct-color: var(--red);
  --editor-highlight-background-color: var(--highlight-color);

  /* Editor — syntax highlighting (Catppuccin Mocha mappings) */
  --editor-code-comment-color: var(--overlay2);
  --editor-code-variable-color: var(--text);
  --editor-code-typename-color: var(--yellow);
  --editor-code-string-color: var(--green);
  --editor-code-number-color: var(--peach);
  --editor-code-operator-color: var(--teal);
  --editor-code-info-color: var(--subtle-color);
  --editor-code-atom-color: var(--mauve);

  /* Editor — admonitions */
  --editor-admonition-note-border-color: var(--blue);
  --editor-admonition-note-background-color: color-mix(in srgb, var(--blue), transparent 90%);
  --editor-admonition-warning-border-color: var(--peach);
  --editor-admonition-warning-background-color: color-mix(in srgb, var(--peach), transparent 88%);

  /* Editor — frontmatter */
  --editor-frontmatter-background-color: var(--subtle-background-color);
  --editor-frontmatter-color: var(--subtle-color);
  --editor-frontmatter-marker-color: var(--maroon);

  /* Editor — widgets & tasks */
  --editor-widget-background-color: var(--base);
  --editor-task-marker-color: var(--subtle-color);
  --editor-task-state-color: var(--subtle-color);
  --editor-directive-color: var(--text);
  --editor-directive-background-color: var(--subtle-background-color);

  --editor-width: 900px;
}

/* ── Chunky block caret ── */
#sb-main .cm-editor .cm-cursor,
#sb-main .cm-editor .cm-dropcursor {
  border-left: none !important;
  background-color: color-mix(in srgb, var(--sapphire), transparent 50%) !important;
  width: 0.6ch !important;
  border-radius: 3px !important;
  margin-left: -1px;
}

/* ── Dark-specific overrides ── */
html[data-theme="dark"] {
  --notification-info-background-color: var(--sapphire);
  --notification-error-background-color: var(--red);
  --editor-completion-detail-selected-color: var(--text);
}

html[data-theme="dark"] .sb-notifications {
  color: var(--base);
}

html[data-theme="dark"] #sb-main .cm-editor .sb-highlight {
  color: var(--base);
  background-color: color-mix(in srgb, var(--yellow), transparent 18%);
  padding: 0px 5px;
}

/* ── Dark theme scrollbar ── */
html[data-theme="dark"] ::-webkit-scrollbar {
  width: 16px;
  background: var(--mantle);
}

html[data-theme="dark"] ::-webkit-scrollbar-track {
  background: transparent;
}

html[data-theme="dark"] ::-webkit-scrollbar-thumb {
  -webkit-box-shadow: inset 0 0 6px rgba(0,0,0,0.3);
  background: var(--surface2);
  border-radius: 10px;
  border: 3px solid transparent;
  background-clip: padding-box;
}

html[data-theme="dark"] ::-webkit-scrollbar-thumb:hover {
  background: var(--overlay1);
  border-radius: 10px;
  border: 3px solid transparent;
  background-clip: padding-box;
}

```

### Tokyo Night

```css
::-webkit-scrollbar {
  width: 15px;
  background: rgba(26, 27, 38, 0.4);
}

::-webkit-scrollbar-track {
  background: transparent;
  border-radius: 15px;
}

::-webkit-scrollbar-thumb {
  -webkit-box-shadow: inset 0 0 6px rgba(0,0,0,0.2);
  background: rgba(122, 162, 247, 0.3);
}

html {
  --ui-accent-color: #7aa2f7;
  --highlight-color: rgba(224, 175, 104, 0.35);
  --link-color: #7aa2f7;
  --link-missing-color: #f7768e;
  --meta-color: #e0af68;
  --meta-subtle-color: #565f89;
  --subtle-color: #565f89;
  --subtle-background-color: rgba(36, 40, 59, 0.4);

  --root-background-color: #1a1b26;
  --root-color: #c0caf5;
  --top-color: #c0caf5;
  --top-background-color: #1a1b26;
  --top-border-color: #24283b;
  --top-sync-error-color: var(--top-color);
  --top-sync-error-background-color: #f7768e;
  --top-saved-color: #9ece6a;
  --top-unsaved-color: #565f89;
  --top-loading-color: #565f89;

  --panel-background-color: #24283b;
  --panel-border-color: #24283b;
  --bhs-background-color: #24283b;
  --bhs-border-color: #565f89;

  --modal-color: #c0caf5;
  --modal-background-color: #1a1b26;
  --modal-border-color: #24283b;
  --modal-header-label-color: var(--ui-accent-color);
  --modal-help-background-color: #181926;
  --modal-help-color: #565f89;
  --modal-selected-option-background-color: var(--ui-accent-color);
  --modal-selected-option-color: #1a1b26;
  --modal-hint-background-color: #24283b;
  --modal-hint-color: #c0caf5;
  --modal-description-color: #565f89;

  --notifications-background-color: #181926;
  --notifications-border-color: #24283b;
  --notification-info-background-color: #7dcfff;
  --notification-error-background-color: #f7768e;

  --action-button-background-color: transparent;
  --action-button-color: #565f89;
  --action-button-hover-color: #7aa2f7;
  --action-button-active-color: #bb9af7;

  --editor-caret-color: #c0caf5;
  --editor-selection-background-color: rgba(122, 162, 247, 0.25);
  --editor-panels-bottom-color: #9ece6a;
  --editor-panels-bottom-background-color: #1a1b26;
  --editor-panels-bottom-border-color: #24283b;

  --editor-completion-detail-color: #565f89;
  --editor-completion-detail-selected-color: #c0caf5;
  --editor-list-bullet-color: #565f89;
  --editor-heading-color: #bb9af7;
  --editor-heading-meta-color: var(--meta-subtle-color);
  --editor-hashtag-background-color: rgba(122, 162, 247, 0.2);
  --editor-hashtag-color: #c0caf5;
  --editor-hashtag-border-color: rgba(122, 162, 247, 0.4);
  --editor-ruler-color: #24283b;

  --editor-naked-url-color: var(--link-color);
  --editor-link-color: var(--link-color);
  --editor-link-url-color: var(--link-color);
  --editor-link-meta-color: var(--meta-subtle-color);
  --editor-wiki-link-page-background-color: rgba(122, 162, 247, 0.08);
  --editor-wiki-link-page-color: var(--link-color);
  --editor-wiki-link-page-missing-color: var(--link-missing-color);
  --editor-wiki-link-color: #bb9af7;
  --editor-named-anchor-color: var(--meta-subtle-color);

  --editor-command-button-color: #c0caf5;
  --editor-command-button-background-color: #24283b;
  --editor-command-button-hover-background-color: #565f89;
  --editor-command-button-meta-color: var(--meta-subtle-color);
  --editor-command-button-border-color: #565f89;

  --editor-line-meta-color: var(--meta-subtle-color);
  --editor-meta-color: var(--meta-color);

  --editor-table-head-background-color: rgba(36, 40, 59, 0.5);
  --editor-table-head-color: #c0caf5;
  --editor-table-even-background-color: rgba(36, 40, 59, 0.3);

  --editor-blockquote-background-color: var(--subtle-background-color);
  --editor-blockquote-color: var(--subtle-color);
  --editor-blockquote-border-color: #565f89;

  --editor-code-background-color: var(--subtle-background-color);
  --editor-struct-color: #f7768e;
  --editor-highlight-background-color: var(--highlight-color);
  --editor-code-comment-color: var(--meta-subtle-color);
  --editor-code-variable-color: #7aa2f7;
  --editor-code-typename-color: #9ece6a;
  --editor-code-string-color: #bb9af7;
  --editor-code-number-color: #bb9af7;
  --editor-code-info-color: var(--subtle-color);
  --editor-code-atom-color: #7dcfff;

  --editor-admonition-note-border-color: #7dcfff;
  --editor-admonition-note-background-color: rgba(125, 207, 255, 0.2);
  --editor-admonition-warning-border-color: #e0af68;
  --editor-admonition-warning-background-color: rgba(224, 175, 104, 0.2);

  --editor-frontmatter-background-color: rgba(36, 40, 59, 0.5);
  --editor-frontmatter-color: var(--subtle-color);
  --editor-frontmatter-marker-color: #c0caf5;
  --editor-widget-background-color: rgba(36, 40, 59, 0.5);
  --editor-task-marker-color: var(--subtle-color);

  --action-button-color: #9d7cd8;
  --treeview-folder-color: var(--action-button-color);
  --notification-info-background-color: var(--action-button-color);
}

#sb-main .cm-textfield {
  background-color: #181926;
}

#sb-main .cm-button {
  background-image: linear-gradient(#24283b, #565f89);
}

#sb-current-page .cm-line {
  color: var(--action-button-color);
  background-color: transparent;
}

.cm-line .sb-hashtag-text {
  color: var(--action-button-color);
}

#sb-main ::-webkit-scrollbar {
  background-color: #1a1b26;
  color: #565f89;
}

.sb-quote {
  color: var(--root-color);
}
```