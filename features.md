---
layout: default
title: Features
description: PostQuality Content Review Manager Pro rewrites a post, checks its sources and SEO, reviews on a schedule and lets you set each agent's model, instructions and rights.
permalink: /docs/features/
---
<div class="page-head">
  <div class="wrap">
    <h1>What PostQuality Content Review Manager does, and what Pro adds</h1>
    <p class="section-lead">The free plugin shows you the edits that matter most in each post, with a score to follow it. Pro helps you make them, and can review on a schedule.</p>
  </div>
</div>

<section class="section feat" aria-labelledby="free-h">
  <div class="wrap pillars">
    <div>
      <p class="kicker">Free</p>
      <h2 id="free-h">See what would make a post stronger</h2>
      <ul class="features" role="list">
        <li id="review"><svg class="icon icon-check" aria-hidden="true" focusable="false"><use href="#i-check"/></svg><span><strong>Review:</strong> the top edits to make, then a score on four pillars to follow the post over time.</span></li>
        <li id="takeaways"><svg class="icon icon-check" aria-hidden="true" focusable="false"><use href="#i-check"/></svg><span><strong>Takeaways:</strong> the post's main points as a list, put into the post with Insert into Post.</span></li>
      </ul>
      <p class="pillars-note">The Dashboard shows the posts to fix next.</p>
      <div class="actions">
        <a class="btn btn-secondary-light" href="{{ site.wporg_url }}">Get the free plugin<span class="vh"> on WordPress.org</span></a>
      </div>
    </div>
    {% include screenshot.html priority=true src="feature-review" width="1440" height="758" alt="A post's Review tab in Post Reviews: Needs revision, score 57; bars for Structure, Readability, Engagement and Credibility; three top edits, the first: cut the second anecdote, it delays the first instruction; buttons Open in Editor, Re-run Review and Re-run Rewrite." caption="A post's Review tab in Post Reviews, on Pro. Demo posts, fictional scores." %}
  </div>
</section>

<section class="section feat tint" id="rewrite" aria-labelledby="rewrite-h">
  <div class="wrap pillars">
    <div>
      <p class="kicker"><a class="chip chip-link" href="{{ "/pricing/" | relative_url }}">Pro</a></p>
      <h2 id="rewrite-h">Fix a post in one run</h2>
      <p>Rewrite improves a post's structure, readability and engagement while keeping its meaning, in line with your Blog Profile and Editorial Standards, and writes a new excerpt.</p>
    </div>
    {% include screenshot.html src="feature-rewrite" width="1440" height="740" alt="A post's History tab, newest first: Rewrite applied on November 1, 2026, then Audit 58, SEO 55, Sources 55, Takeaways 50 and Review 57, each Needs revision." caption="A post's History, a Rewrite applied on top. Demo posts, fictional scores." %}
  </div>
  <div class="wrap">
    <div class="faq-list how">
      <details class="faq">
        <summary>How it works</summary>
        <div class="faq-a">
          <p>Rewrite replaces the post's text and excerpt and sets it to Pending Review: a published post goes offline until you publish it again. The original stays in its revisions. Rewrite needs Application Passwords on your site; they are usually off when the site does not run on HTTPS.</p>
          <p class="how-ref"><a href="{{ "/docs/#ref-rewrite" | relative_url }}">Rewrite in the documentation</a></p>
        </div>
      </details>
    </div>
  </div>
</section>

<section class="section feat" aria-labelledby="checks-h">
  <div class="wrap pillars">
    <div>
      <p class="kicker"><a class="chip chip-link" href="{{ "/pricing/" | relative_url }}">Pro</a></p>
      <h2 id="checks-h">Go further than a review</h2>
      <p>Sources finds the post's factual claims and checks whether each has a source, needs one or should be worded more cautiously.</p>
    </div>
    <div id="sources">{% include screenshot.html src="feature-sources" width="1440" height="1428" alt="A post's Sources tab: Needs revision, score 55; 3 claims, 1 sourced, 0 unsourced critical, 1 unsourced moderate, verdict needs sources; two claims without a source, one moderate and one low, each with its issue and a suggestion; three rewritten sources; buttons Insert into Post and Re-run Sources." caption="The Sources tab. Demo posts, fictional scores." %}</div>
  </div>
  <div class="wrap">
    <div class="faq-list how">
      <details class="faq">
        <summary>How it works</summary>
        <div class="faq-a">
          <div id="seo">
          <p>SEO checks the focus keyphrase and the meta description, and proposes new ones where they are weak or missing.</p>
          {% include screenshot.html src="feature-seo" width="1440" height="914" alt="A post's SEO tab: Needs revision, score 55; keyphrase assessment weak, proposed keyphrase family password manager; meta description missing, a proposed one of 142 characters; button Re-run SEO." caption="The SEO tab. Demo posts, fictional scores." %}
          </div>
          <div id="audit">
          <p>Audit runs a review, a Takeaways check, a Sources check and an SEO check of the post in one run.</p>
          {% include screenshot.html src="feature-audit" width="1440" height="1244" alt="A post's Audit tab: Needs revision, score 58; its review part with bars for the four pillars, overall score 58 and three top edits; its takeaways part: Block found, Position correct and Count ok are not met, Count is 0, Items are specific is met, and one issue: the post has no Key Takeaways block." caption="The Audit tab, its review and takeaways parts. Demo posts, fictional scores." %}
          </div>
          <p class="how-ref"><a href="{{ "/docs/#ref-sources" | relative_url }}">Sources, SEO and Audit in the documentation</a></p>
        </div>
      </details>
    </div>
  </div>
</section>

<section class="section feat tint" id="automation" aria-labelledby="automation-h">
  <div class="wrap pillars">
    <div>
      <p class="kicker"><a class="chip chip-link" href="{{ "/pricing/" | relative_url }}">Pro</a></p>
      <h2 id="automation-h">Give older posts a fresh review</h2>
      <p><strong>Automated Reviews (Cron)</strong> runs Review, SEO or Audit daily or weekly on a batch of posts.</p>
    </div>
    {% include screenshot.html src="feature-automation" width="1440" height="1366" phone="feature-automation-phone" phone_width="772" phone_height="1690" alt="Settings, Automation tab: Automated Reviews (Cron) enabled, Frequency Weekly, Batch Size 5, Command Review, Min Score Threshold 70, Max Result Age 90 days." caption="Settings, Automation. Demo site." %}
  </div>
  <div class="wrap">
    <div class="faq-list how">
      <details class="faq">
        <summary>How it works</summary>
        <div class="faq-a">
          <p>Posts are picked by their latest result from that agent: none yet, a score below the <strong>Min Score Threshold</strong>, or older than the <strong>Max Result Age (days)</strong>. Scheduled reviews do not count toward the monthly quota.</p>
          <p class="how-ref"><a href="{{ "/docs/#ref-automation" | relative_url }}">Automation in the documentation</a></p>
        </div>
      </details>
    </div>
  </div>
</section>

<section class="section feat" aria-labelledby="own-h">
  <div class="wrap pillars">
    <div>
      <span id="connection"></span><span id="ai"></span><span id="usage-and-limits"></span>
      <p class="kicker"><a class="chip chip-link" href="{{ "/pricing/" | relative_url }}">Pro</a></p>
      <h2 id="own-h">Make it yours</h2>
      <p>Give each agent its own <strong>Model</strong> and <strong>Additional Instructions</strong>, and choose the <strong>Pattern to use</strong> for inserted Takeaways and Sources. <strong>Roles</strong> sets what each WordPress role can do in the plugin.</p>
    </div>
    <div id="agent-specific-overrides">{% include screenshot.html src="feature-overrides" width="1440" height="1428" phone="feature-overrides-phone" phone_width="772" phone_height="1414" alt="The Key Takeaways Agent open in Agent-Specific Overrides: Model Claude Haiku 4.5, Reasoning Effort not available for that model, Temperature 0.2, two sentences of Additional Instructions, Pattern to use set to a pattern named Key takeaways box." caption="Agent-Specific Overrides for the Key Takeaways Agent. Demo site." %}</div>
  </div>
  <div class="wrap">
    <div class="faq-list how">
      <details class="faq">
        <summary>How it works</summary>
        <div class="faq-a">
          <div id="roles">
          {% include screenshot.html src="feature-roles" width="1440" height="1014" alt="Settings, Roles tab: a table of roles by View reviews, Run Review and Key Takeaways, Run paid agents, Manage agents and Manage settings; Administrator has every box ticked and locked, Editor all but Manage settings, Author the first two, Contributor View reviews only, Subscriber none." caption="Settings, Roles. Demo site." %}
          </div>
          <div id="insert-into-post">
          <p>Insert into Post puts the suggested takeaways into the post at the top, as a plain list, and replaces any Takeaways inserted earlier.</p>
          {% include screenshot.html src="feature-insert" width="1516" height="474" phone="feature-insert-phone" phone_width="800" phone_height="590" alt="The Insert Takeaways into the post confirmation: 4 takeaways go into the post at the top, using the pattern chosen in Settings, and replace any Takeaways inserted earlier; the post is saved right away and keeps its status, the previous version stays in Revisions; buttons Cancel and Insert into Post." caption="Insert into Post asks before it saves the post; with Pro, it uses the pattern chosen in Settings. Demo site." %}
          </div>
          <p id="pattern-to-use">Insert into Post also puts the suggested sources at the end of the post, and can fill the first List block of a pattern you design in Appearance → Patterns instead of a plain list.</p>
          <p class="how-ref"><a href="{{ "/docs/#ref-agent-specific-overrides" | relative_url }}">Agent-Specific Overrides in the documentation</a></p>
        </div>
      </details>
    </div>
  </div>
</section>

<section class="section tint closing" aria-labelledby="closing-h">
  <div class="wrap">
    <h2 id="closing-h">Pro from {% include price-from.html %} a year</h2>
    <ul class="features closing-ticks" role="list">
      <li><svg class="icon icon-check" aria-hidden="true" focusable="false"><use href="#i-check"/></svg><span>14-day money-back guarantee</span></li>
      <li><svg class="icon icon-check" aria-hidden="true" focusable="false"><use href="#i-check"/></svg><span>Cancel any time</span></li>
      <li><svg class="icon icon-check" aria-hidden="true" focusable="false"><use href="#i-check"/></svg><span>Nothing deleted if Pro ends</span></li>
    </ul>
    <div class="actions">
      <a class="btn btn-primary-light" href="{{ "/pricing/" | relative_url }}">See Pro pricing</a>
    </div>
    <p class="pro-link"><a href="{{ site.wporg_url }}">Start with the free plugin<span class="vh"> on WordPress.org</span></a></p>
  </div>
</section>
