---
layout: page
title: Documentation
description: How to set up and use PostQuality Content Review Manager, from what it needs to upgrading to Pro.
permalink: /docs/
---
{%- capture pro -%}<a class="chip chip-link" href="{{ "/pricing/#compare-h" | relative_url }}">Pro</a>{%- endcapture %}

How to set up and use PostQuality Content Review Manager, from what it needs to upgrading to Pro.

<nav class="toc" aria-labelledby="toc-title">
<p class="toc-title" id="toc-title">On this page</p>
<ul role="list">
<li><a href="#requirements">Requirements</a></li>
<li><a href="#getting-n8n">Getting n8n</a></li>
<li><a href="#getting-started">Getting started</a></li>
<li><a href="#set-up-by-hand">Set up by hand</a></li>
<li><a href="#using-it">Using it</a></li>
<li><a href="#commands-and-settings">Commands and settings</a></li>
<li><a href="#upgrade-to-pro">Upgrade to Pro</a></li>
<li><a href="#faq">FAQ</a></li>
</ul>
</nav>

## Requirements {#requirements}

- WordPress 6.6 or later and PHP 8.1 or later, on a single site: Multisite is not supported.
- Your own n8n, self-hosted, and an Anthropic API key: the workflow runs the reviews on Anthropic's models.
- Your site and n8n must reach each other over the network: the plugin calls the n8n webhook, and n8n calls your site's REST API back. A local, private or password-protected site cannot be called back.
- Yoast SEO, optional: its scores enrich the SEO and Audit agents and show on the Post Reviews screen.

## Getting n8n {#getting-n8n}

PostQuality runs its reviews in an n8n you host yourself, on a server your site can reach and that can reach your site back. n8n's own guide covers installing and running it: [Self-hosting n8n (docs.n8n.io)](https://docs.n8n.io/hosting/).

## Getting started {#getting-started}

<div class="install">
<a class="btn btn-primary-light" href="{{ site.wporg_url }}" aria-describedby="install-note">Install from WordPress.org</a>
<p class="version-line"><a href="{{ site.releases_url }}">What's new →</a></p>
<p class="install-note" id="install-note">Opens the plugin's WordPress.org page.</p>
</div>

Once it is installed and active, open **PostQuality → n8n Workflow** and click **Set up n8n**, or follow the welcome notice's **Set up the workflow** link. The setup guide asks for three values:

- **Connect your n8n:** your n8n address and an n8n API key.
- **Set up the workflow:** your Anthropic API key. The plugin checks it once with Anthropic and writes it into an n8n credential; your site never stores it.

{% include screenshot.html src="setup" width="1440" height="713" phone="setup-phone" phone_width="800" phone_height="1386" alt="The PostQuality setup guide at step 2 of 5, Set up the workflow, its five steps listed beside it: Connect your n8n, Set up the workflow, Run your first review, Choose your Blog Profile, Set your Editorial Standards. The Anthropic API key field is empty." caption="The setup guide's second step: your Anthropic API key. The first asks for your n8n address and an n8n API key." %}

The guide then creates the workflow and its credentials in n8n, publishes the workflow and tests the connection both ways. In its third step, **Run your first review**: pick a published post and click **Run Review**.

The plugin keeps the n8n API key on your site to set up and update the workflow, so create one for this site alone, with an expiration date (in n8n: Settings → n8n API). Rather not? [Set up by hand](#set-up-by-hand).

After the first review, the guide offers your Blog Profile, your Editorial Standards and, with Pro, scheduled reviews. Change them any time in **Settings**.

Rewrite needs HTTPS on your site (it signs in with a WordPress Application Password).

## Set up by hand {#set-up-by-hand}

For an n8n whose public API is off or out of reach, or if you prefer not to give the plugin an n8n API key, choose **Set up by hand instead** in the setup guide. **Set up by hand** on the n8n Workflow page then walks you through four steps, with a Copy button for every value:

1. **Import the workflow.**
2. **Create the credentials:** two, three with Pro.
3. **Check the credential in each node.**
4. **Publish and connect:** paste the workflow's production webhook URL (`/webhook/`, not `/webhook-test/`) and click **Save and test**.

The guide then runs your first review.

## Using it {#using-it}

- **Post Reviews** lists every post with its latest score and status. A person who may not edit other people's posts (an Author, by default) sees only their own posts there, with no author names and no author filter. Click Review to score a post, or select several and review them together: they start one every 10 seconds, so your AI provider is not asked for all of them at once. Keep the page open until all are requested. Editors and Administrators can click an author's name under a post's title to list only that author's posts, and everyone can use the **Updated** select (Last 30 days, Last 12 months, More than 12 months ago) to list posts by the date the Updated column shows. A post's Details has **Delete results**, which deletes every stored result of that post for good, after a confirmation; the post itself is not changed. Choose 20, 50 or 100 posts per page with **Posts per page**, and show or hide Score, Yoast SEO, Status, Agents run, Updated, Last reviewed and Published in the **Columns** menu; **Reset columns** brings the default back. Your choices are remembered for you alone: another user keeps their own.
- **Dashboard** shows the posts to fix next, the average score and the trend. On a blog with several authors it also shows **Your posts**: up to five of your own reviewed posts, each with the next step its latest review suggests. Everyone sees only their own posts there, and it costs no new review.
- **Could not complete** marks a post whose latest review could not complete: it has its own chip in Post Reviews and tile on the Dashboard, leads Fix next, and shows the AI provider's reason in its Details and History. When Claude's answer is cut off, declined, empty or unreadable, the result says which, in one plain sentence, and nothing is saved. This needs workflow version 12: use **Update workflow** on the n8n Workflow page, or re-import the workflow if you set it up by hand. When your AI provider answers "too many requests", the result says its rate limit was reached, that nothing was saved, and to run the command again in a few minutes.
- **Insert into Post** puts the suggested Takeaways, or Sources (Pro), into the post with one click, as a plain list or (Pro) in a pattern you design in Appearance → Patterns.
- **Categories** (Pro) proposes categories for your published posts, from names you give each category. [Read how](#ref-categories).
- **Automated Reviews** (Pro) scores posts on a schedule, by age and score.
- **Roles** (Pro) sets what each WordPress role can do in the plugin.
- [Features]({{ "/docs/features/" | relative_url }}) shows what Pro adds, with a picture of each.

{% include screenshot.html src="review-list" width="1440" height="911" alt="Post Reviews in WP Admin: status filters All 26, Ready to ship 12, Needs revision 7, Major revision 3, Not analyzed 4; a table of posts with each one's score, its status as an icon, a label and a colour, and the date of its last review." caption="Post Reviews in WP Admin. Demo posts, fictional scores." %}

## Commands and settings {#commands-and-settings}

What each part of PostQuality Content Review Manager does: the commands you run from Post Reviews, Insert into Post, then the Settings tabs. Review and Takeaways stay free; Pro adds every part marked Pro.

### Review {#ref-review}

**What would make this post stronger** comes first: the top edits to make. Then the **Score**: a score on four pillars, Structure, Readability, Engagement and Credibility, to follow the post over time. Its status follows the score: Ready to ship from 71, Needs revision from 41 to 70, Major revision at 40 or below.

You can also run Review on a draft, from the PostQuality box in the post editor, before publishing: only Review runs on a draft, and nothing about the draft changes. When an agent read only the beginning of a long post, its result says so in one sentence.

[See it on the Features page]({{ "/docs/features/#review" | relative_url }})

### Takeaways {#ref-takeaways}

The post's main points as a list, ready to insert into the post: three to five specific items, 25 words or fewer each. It also checks the takeaways block the post already has, if any.

[See it on the Features page]({{ "/docs/features/#takeaways" | relative_url }})

### Sources {{ pro }} {#ref-sources}

Finds the post's factual claims and checks whether each has a source, needs one or should be worded more cautiously; medical, financial and safety claims count as critical. It suggests sources you can insert at the end of the post.

[See it on the Features page]({{ "/docs/features/#sources" | relative_url }})

### SEO {{ pro }} {#ref-seo}

Checks the focus keyphrase and the meta description, and proposes new ones where they are weak or missing: two to four words for the keyphrase, 120 to 156 characters for the description. With Yoast SEO active, it reads the post's current ones first.

[See it on the Features page]({{ "/docs/features/#seo" | relative_url }})

### Audit {{ pro }} {#ref-audit}

A review, a Takeaways check, a Sources check and an SEO check of the post in one run, scored like Review.

[See it on the Features page]({{ "/docs/features/#audit" | relative_url }})

### Rewrite {{ pro }} {#ref-rewrite}

Rewrites the post to improve its structure, readability and engagement while keeping its meaning, in line with your Blog Profile and Editorial Standards, and writes a new excerpt. Rewrite replaces the post's text and excerpt and sets it to Pending Review: a published post goes offline until you publish it again. The original stays in its revisions. Rewrite needs Application Passwords on your site; they are usually off when the site does not run on HTTPS. Rewrite reads up to 20,000 characters of the post, formatting included: on a longer post it refuses, sends nothing and leaves the post unchanged, while Review and the other agents still run on it.

[See it on the Features page]({{ "/docs/features/#rewrite" | relative_url }})

### Insert into Post {#ref-insert-into-post}

Puts the suggested takeaways into the post at the top, as a plain list, and replaces any Takeaways inserted earlier. The post is saved right away and keeps its status; the previous version stays in Revisions.

[See it on the Features page]({{ "/docs/features/#insert-into-post" | relative_url }})

#### Pattern to use {{ pro }} {#ref-pattern-to-use}

Insert into Post also puts the suggested sources at the end of the post, and can fill the first List block of a pattern you design in Appearance → Patterns instead of a plain list. Choose the pattern for Takeaways and for Sources in [Agent-Specific Overrides](#ref-agent-specific-overrides).

[See it on the Features page]({{ "/docs/features/#pattern-to-use" | relative_url }})

### Connection {#ref-connection}

Your plan, and the n8n webhook address and token, which live on the n8n Workflow page. Add a **Notification URL**, such as a chat webhook, and the workflow posts a short report there each time a command finishes.

When a small fix to the workflow is available that needs no re-import, the n8n Workflow page adds a line: A newer revision of the workflow is available. It is optional: every command keeps working without it. Nothing changes in n8n until you click **Update workflow** (or, when the plugin has no working n8n API key, enter one, or download the workflow in Set up by hand and import it again).

{% include screenshot.html src="feature-connection" width="1440" height="1124" phone="feature-connection-phone" phone_width="772" phone_height="1454" alt="Settings, Connection tab: License, Current plan: Pro, everything unlocked; n8n Connection with a placeholder n8n Webhook URL and a link to the n8n Workflow page for the Webhook Token; an empty Notification URL field." caption="Settings, Connection, on Pro. Demo site." %}

### AI {#ref-ai}

The **Default Model** every agent uses (Claude Fable 5.2, Claude Opus 5.6, Claude Sonnet 5.6 and Claude Haiku 5.5 are listed under Current models, the earlier ones under Earlier models, and the default stays Claude Sonnet 5.5), and your **Blog Profile** and **Editorial Standards**: a preset, or your own text under Custom, sent with your commands so reviews and rewrites fit your site. A table shows what each agent sends; a change applies on the next command, with no n8n re-import.

{% include screenshot.html src="feature-ai" width="1440" height="1712" alt="Settings, AI tab: AI Model with the Default Model Claude Sonnet 5.5, best quality/cost balance at $2 / $10 per million tokens; AI Prompts & Context with the Agnostic Scoring Framework note and the Blog Profile set to Technical / IT Blog, its preset text shown below." caption="Settings, AI: the model and the Blog Profile. Demo site." %}

#### Agent-Specific Overrides {{ pro }} {#ref-agent-specific-overrides}

For each agent: a different **Model**, its **Reasoning Effort** or **Temperature**, **Additional Instructions** and, for Takeaways and Sources, the **Pattern to use**. When the selected model does not support Reasoning Effort or Temperature, that control is turned off, with a note to use the other.

{% include screenshot.html src="feature-overrides" width="1440" height="1428" phone="feature-overrides-phone" phone_width="772" phone_height="1414" alt="The Key Takeaways Agent open in Agent-Specific Overrides: Model Claude Haiku 4.5, Reasoning Effort not available for that model, Temperature 0.2, two sentences of Additional Instructions, Pattern to use set to a pattern named Key takeaways box." caption="Agent-Specific Overrides for the Key Takeaways Agent. Demo site." %}

### Automation {{ pro }} {#ref-automation}

**Automated Reviews (Cron)** runs Review, SEO or Audit daily or weekly on a batch of posts, picked by their latest result from that agent: none yet, a score below the **Min Score Threshold**, or older than the **Max Result Age (days)**. Scheduled reviews do not count toward the monthly quota, and the posts of one batch start one every 10 seconds.

{% include screenshot.html src="feature-automation" width="1440" height="1366" phone="feature-automation-phone" phone_width="772" phone_height="1690" alt="Settings, Automation tab: Automated Reviews (Cron) enabled, Frequency Weekly, Batch Size 5, Command Review, Min Score Threshold 70, Max Result Age 90 days." caption="Settings, Automation. Demo site." %}

### Usage & Limits {#ref-usage-and-limits}

The **Monthly Quota**: how many manual AI actions each Author may run a month, 20 by default, 0 for no limit. Editors and Administrators have no limit.

{% include screenshot.html src="feature-usage" width="1440" height="540" phone="feature-usage-phone" phone_width="772" phone_height="724" alt="Settings, Usage & Limits tab: Monthly Quota, AI Actions per User 20." caption="Settings, Usage & Limits. Demo site." %}

### Categories {{ pro }} {#ref-categories}

Give a category the names that point to it: in Posts → Categories, edit a category and write its names, one per line. The **Categories** page under PostQuality then runs a pass with **Run the Categories pass**: it reads your published posts and lists, for each post, the **Proposed category** it does not have yet, the **Names found** and a **Reason**. The pass runs on your site, uses no AI and sends nothing anywhere, so it costs nothing. It only proposes: no post and no category changes, and you decide, in the post, what to add.

### Roles {{ pro }} {#ref-roles}

What each WordPress role can do in the plugin: **View reviews**, **Run Review and Key Takeaways**, **Run paid agents**, **Manage agents** and **Manage settings**, applied to every user with that role. Roles that run the whole site, such as Administrator, keep everything, and a role with **Run paid agents** is not subject to the monthly quota.

{% include screenshot.html src="feature-roles" width="1440" height="1014" alt="Settings, Roles tab: a table of roles by View reviews, Run Review and Key Takeaways, Run paid agents, Manage agents and Manage settings; Administrator has every box ticked and locked, Editor all but Manage settings, Author the first two, Contributor View reviews only, Subscriber none." caption="Settings, Roles. Demo site." %}

### Danger Zone {#ref-danger-zone}

The last Settings tab, for Administrators only, lets you start over without deleting the plugin. **Delete all reviews** deletes every review result; settings, the n8n connection and the quota counters stay. **Reset settings** writes the default settings; the webhook token and the n8n Webhook URL stay, so the connection keeps working, and the setup guide starts again. **Delete all plugin data** removes everything the plugin stores, as deleting it would, then sets it up again, as after a fresh activation: the webhook token changes, so set n8n up again for its workflow to be accepted. Your posts and their content, your license and the record Freemius keeps of your site stay. Anything in n8n stays too, unless you tick **Also remove the workflow and credentials the plugin created in n8n**. Delete all reviews and Delete all plugin data cannot be undone, so each asks you to type your site's address first, and you can download the reviews as a file before you delete them.

## Upgrade to Pro {#upgrade-to-pro}

**Never delete the free plugin first:** deleting removes your stored reviews and settings.
1. After checkout, Freemius emails you the license key and a link to the Pro build.
2. On each site, upload the Pro build with **Plugins → Add New Plugin → Upload Plugin** and activate it. The free build is deactivated for you, and your reviews and settings carry over.
3. Enter the license key on the activation screen, or through the **Activate License** link on the Plugins screen.
4. Once Pro is active, you may delete the free build: your data stays.

- **Move a site:** move an activation from one site to another in the customer portal.
- **Cancel:** cancel the renewal any time in the customer portal. Pro stays on until the end of the year you paid for, and Freemius emails you before each renewal.
- **Refund:** within 14 days of buying or renewing, ask in the customer portal or at [hello@postquality.com](mailto:hello@postquality.com). See the [refund policy](/refund/).
- **When the license ends:** nothing is deleted. Your site returns to Free: reviews, settings, schedules and role rights are kept, and Review and Key Takeaways keep working. Renewing unlocks everything again.

## FAQ {#faq}

<div class="faq-list">
<details class="faq" id="cost">
<summary>What does it cost me in AI calls?</summary>
<div class="faq-a">
<p>You pay Anthropic per call, on your own API key, and your n8n hosting separately. A review sends the post text plus your settings text once. Measured 4 November 2026 on claude-sonnet-5-5, the default model, at Anthropic's list prices ($2 per million input tokens, $10 per million output tokens): one review costs at most $0.03 for a 600-word post and at most $0.04 for a 1,300-word or a 2,500-word post, about 3 to 4 cents. One review per post per month: 20 posts cost $0.58 to $0.72, 80 posts $2.30 to $2.85. Prices change; check Anthropic's pricing page. The posts measured are fictional.</p>
<p>To cap what you spend, set a spend limit in your Anthropic account: the plugin's Monthly Quota only limits how many AI actions each Author runs (Editors and Administrators have no limit).</p>
</div>
</details>
<details class="faq">
<summary>Does my content leave my site?</summary>
<div class="faq-a">
<p>Only to your own n8n and, through it, to Anthropic, on your instruction. See the <a href="{{ "/privacy/" | relative_url }}">privacy policy</a>.</p>
</div>
</details>
<details class="faq">
<summary>Does it work on Multisite?</summary>
<div class="faq-a">
<p>No. PostQuality runs on single sites only.</p>
</div>
</details>
<details class="faq">
<summary>Where do I report a bug?</summary>
<div class="faq-a">
<p>Questions about the free plugin go to its <a href="https://wordpress.org/support/plugin/postquality/">support forum on WordPress.org</a>. Bug reports and feature requests can also go to <a href="https://github.com/vincentheimann/postquality-plugin/issues/new/choose">GitHub issues</a>. Pro licenses include email support at <a href="mailto:{{ site.email }}">{{ site.email }}</a>. Report a security problem privately, never on a public forum or in a public issue: write to <a href="mailto:{{ site.email }}">{{ site.email }}</a>, or use GitHub's private vulnerability reporting (<a href="https://github.com/vincentheimann/postquality-plugin/security/policy">security policy</a>).</p>
</div>
</details>
</div>
