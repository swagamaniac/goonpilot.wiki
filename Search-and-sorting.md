## Search syntax
Type tags into the search bar, separated by spaces. Use `-tag` to exclude a tag. Each site's own syntax goes through unchanged where it can, for example `score:>=50` on e621.

**OR groups** match any one of their tags. The app writes them in each site's own syntax:

| Site | Sent as |
|---|---|
| Sankaku | `tag1 ~tag2 ~tag3` |
| e621 / Danbooru-style | `~tag1 ~tag2`, extra groups in `( … )` |
| rule34 / Gelbooru-style | `( tag1 ~ tag2 )` |
| Derpibooru | `(tag1 \|\| tag2)` |

## Sorting
Pick a sort from the dropdown next to the search bar. The app asks the site to sort; it does not re-rank posts itself. The only exception is **Fits my screen**, which reorders a page of 100 posts by aspect ratio locally.

| Sort | e621 | Danbooru-style | Sankaku | Derpibooru | rule34 / Gelbooru-style / Moebooru |
|---|---|---|---|---|---|
| Newest | site default | site default | site default | `created_at` | site default |
| Score | `order:score` | `order:score` | `order:quality` | `score` | `sort:score:desc` / `order:score` |
| Popular | `order:rank` | `order:rank` | `order:popularity` | `wilson_score` | same as Score |
| Updated | `order:updated` | `order:updated` | site default | `updated_at` | `sort:updated:desc` / `order:updated` |
| Random | `order:random` | `order:random` | `order:random` | `random` | `sort:random` / `order:random` |

- **Popular** uses each site's trending or popularity ranking where there is one: `order:rank` favours recently posted, high-scoring posts. `wilson_score` ranks by vote confidence, so a post with a few votes doesn't beat one with many. Sites without one fall back to Score.
- Paheal ignores sorting.

## Tag limits
Some sites limit how many tags one search may use, often lower for accounts without a login or a paid plan (Sankaku, Danbooru). Only what you set is sent: Newest, rating "all", no minimum score and shape "any" add nothing. Things that can count toward the limit:
- every tag you type, including each tag in an OR group
- a sort other than Newest (`order:…`) on some sites
- a rating or minimum-score filter

Shape ("portrait" / "landscape") is filtered locally on Sankaku and Paheal, so it never uses a tag there. If a site answers "too many tags", drop a tag or switch the sort back to Newest.
