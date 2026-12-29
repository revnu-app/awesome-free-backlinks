# Awesome Free Backlinks

Free ways to earn relevant links, with real examples and HTML link attributes checked by placement.

Maintained by **[Revnu](https://revnu.com/?utm_source=github&utm_medium=referral&utm_campaign=free_backlinks&utm_content=readme)**, an AI growth agent. [See which sites AI assistants cite in your market with Revnu](https://revnu.com/?utm_source=github&utm_medium=referral&utm_campaign=free_backlinks&utm_content=readme).

**Which free links can I actually get?** Start with software or material you already maintain. A link to relevant documentation can send a reader to the right answer even when marked nofollow. Never publish empty packages or create accounts just to drop links.

Each observation below is one public HTML anchor checked on 29 December 2026. We grouped by placement because two links on one page can have different attributes. The table reports SEO-related rel tokens only. “None observed” is no promise about rankings, indexing or future links. Free refers to the listing route. Domain ownership and building the asset may cost money.

[Download CSV](directory.csv) · [Worked example](#worked-example) · [Suggest an entry](https://github.com/revnu-app/awesome-free-backlinks/issues/new/choose)

Reviewed 29 December 2026. 11 entries.

## Project pages

| Route | Who qualifies | Placement and destination | Observed rel |
| --- | --- | --- | --- |
| [GitHub repository](https://github.com/new) · [Example](https://github.com/vitejs/vite) | GitHub account with a real project | About website → vite.dev | nofollow |
| [GitHub organization](https://github.com/organizations/plan) · [Example](https://github.com/vitejs) | Organization owner on a free plan | Profile website → vite.dev | nofollow |
| [Hugging Face](https://huggingface.co/organizations/new) · [Example](https://huggingface.co/google) | Account maintaining a public organization | Organization content → cloud.google.com/blog | nofollow |

## Package registries

| Route | Who qualifies | Placement and destination | Observed rel |
| --- | --- | --- | --- |
| [RubyGems](https://guides.rubygems.org/specification-reference/) · [Example](https://rubygems.org/gems/rails) | RubyGems publisher with a gem | Homepage → rubyonrails.org | nofollow |
| [Packagist](https://packagist.org/packages/submit) · [Example](https://packagist.org/packages/laravel/framework) | Signed-in maintainer of a Composer package | Project site → laravel.com | nofollow noindex ugc |
| [NuGet](https://learn.microsoft.com/en-us/nuget/nuget-org/publish-a-package) · [Example](https://www.nuget.org/packages/Newtonsoft.Json) | NuGet account with a .NET package | Project link → newtonsoft.com/json | nofollow |
| [Homebrew](https://docs.brew.sh/Acceptable-Formulae) · [Example](https://formulae.brew.sh/formula/ffmpeg) | GitHub contributor with an eligible formula. Review required. | Formula homepage → ffmpeg.org | nofollow |

## Extensions

| Route | Who qualifies | Placement and destination | Observed rel |
| --- | --- | --- | --- |
| [VS Code publisher](https://code.visualstudio.com/api/working-with-extensions/publishing-extension) · [Example](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) | Publisher meeting domain verification requirements | Verified domain → prettier.io | None observed |
| [VS Code description](https://code.visualstudio.com/api/working-with-extensions/publishing-extension) · [Example](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) | Publisher of a working extension | README → prettier.io | nofollow |
| [WordPress plugin](https://wordpress.org/plugins/developers/add/) · [Example](https://wordpress.org/plugins/wordpress-seo/) | WordPress.org account and approved plugin | Description → yoast.com/seo-blog | nofollow ugc |

## Editorial review

| Route | Who qualifies | Placement and destination | Observed rel |
| --- | --- | --- | --- |
| [Docker Official Images](https://docs.docker.com/docker-hub/repos/manage/trusted-content/official-images/) · [Example](https://hub.docker.com/_/nginx) | Maintainers willing to meet official image review and maintenance requirements | Official image docs → nginx.org/en/docs | None observed |

## Worked example

Open the [Prettier extension](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode). Inspect the publisher domain, then find the Prettier link inside the extension description. The former had no rel attribute in our sample. The latter carried noreferrer, noopener and nofollow. A normal description edit cannot grant publisher verification.

## Recheck any listing

1. Visit the public example while signed out. Inspect the specific link. If you see a login wall, record it as unknown.
2. Copy the anchor destination and rel tokens. Check for a redirect and whether the page itself blocks indexing. A page-level rule can apply to all its links.
3. Record the source page and exact placement in the [tracking CSV](experiment.csv). Recheck after a release. Measure referral visits and signups separately.

See [Google's link guidance](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links) for nofollow, ugc and sponsored. A rel value on a link is separate from a page-level noindex directive.

## Contribute

[Read the criteria](CONTRIBUTING.md) or [report a correction](https://github.com/revnu-app/awesome-free-backlinks/issues/new/choose). Disclose any affiliation. No paid placements.

## More founder resources

- [Awesome Startup Distribution](https://github.com/revnu-app/awesome-startup-distribution)
- [Awesome First 100 Customers](https://github.com/revnu-app/awesome-first-100-customers)
- [B2B buying signals](https://github.com/revnu-app/awesome-b2b-buying-signals)
- [AI growth agents and supporting tools](https://github.com/revnu-app/awesome-ai-growth-agents)
