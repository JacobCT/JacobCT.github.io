---
layout: archive
classes: athletics-page
title: "Athletics"
permalink: /athletics/
author_profile: true
header:
  og_image: "site/bouldering.jpg"
---

Although nowadays you will also find me in the gym, climbing, or going on casual runs, I have had a deep love for the sport of diving for over 15 years,
which I continue to practice every once in a while, for fun. I have been diving competitively since I was eleven, qualifying four times to the Canadian Junior 
National Championships and many more times for the Senior National Championships. While completing my undergraduate degree at West Virginia University, 
I was recruited and received an athletic scholarship to compete on their NCAA division I Swimming and Diving team. I value this time of my life quite fondly
as it taught me many important life skills which continue to be useful in my academic work.

<figure class="athletics-collage">
  <div class="athletics-collage__grid">
    <div class="athletics-collage__item athletics-collage__item--dive-wide">
      <img src="{{ '/images/athletics/diving.jpg' | relative_url }}" alt="Jacob beginning a dive during a competition" loading="lazy">
    </div>
    <div class="athletics-collage__item athletics-collage__item--dive-portrait">
      <img src="{{ '/images/athletics/diving-aerial.jpg' | relative_url }}" alt="Jacob rotating through the air during a competitive dive" loading="lazy">
    </div>
    <div class="athletics-collage__item athletics-collage__item--marathon">
      <img src="{{ '/images/athletics/verona-marathon.jpg' | relative_url }}" alt="Jacob crossing the Verona Marathon finish line with another runner" loading="lazy">
    </div>
    <div class="athletics-collage__item athletics-collage__item--bouldering">
      <img src="{{ '/images/athletics/bouldering.jpg' | relative_url }}" alt="Jacob carrying crash pads while approaching an outdoor bouldering area" loading="lazy">
    </div>
  </div>
  <figcaption>Top and right: Photos taken during a diving competition in 2021 at WVU (captured by Seth Seebaugh). Bottom left: Celebrating at the finish line of my first marathon in Verona, Italy, alongside my father. Bottom middle: Myself, sandwiched between bouldering pads on an afternoon spent climbing in Chamonix, France</figcaption>
</figure>

### A highlight of my diving accomplishments at WVU can be found at this [link](https://wvusports.com/sports/mens-swimming-and-diving/roster/jacob-cardinal-tremblay/14100):

<section class="press-section" aria-labelledby="athletic-features-title">
  <div class="press-section__heading">
    <p class="eyebrow">Competition &amp; recognition</p>
    <h2 id="athletic-features-title">Selected Athletic Features</h2>
    <p>Competition reports, national honors, and profiles from my years in Canadian, NCAA, and German diving.</p>
  </div>

  <div class="press-grid">
    {% assign dated_features = site.data.athletic_features | where_exp: "feature", "feature.date != nil" | sort: "date" | reverse %}
    {% assign undated_features = site.data.athletic_features | where_exp: "feature", "feature.date == nil" %}
    {% assign athletic_features = dated_features | concat: undated_features %}
    {% for feature in athletic_features %}
    <article class="press-card">
      <a class="press-card__visual press-card__visual--full" href="{{ feature.url | escape }}" target="_blank" rel="noopener noreferrer" aria-label="Read {{ feature.title | escape }}">
        <img src="{{ feature.image | relative_url }}" alt="{{ feature.image_alt | escape }}" loading="lazy" decoding="async">
      </a>
      <p class="press-card__credit">Image: {{ feature.image_credit | escape }}</p>
      <div class="press-card__body">
        <p class="press-card__meta">
          <span>{{ feature.source | escape }}</span>
          {% if feature.date %}<time datetime="{{ feature.date }}">{{ feature.date_label | escape }}</time>{% else %}<span>{{ feature.date_label | escape }}</span>{% endif %}
        </p>
        <h3><a href="{{ feature.url | escape }}" target="_blank" rel="noopener noreferrer">{{ feature.title | escape }}</a></h3>
        <p>{{ feature.summary | escape }}</p>
        <a class="press-card__link" href="{{ feature.url | escape }}" target="_blank" rel="noopener noreferrer">{{ feature.link_label | escape }} <span aria-hidden="true">&rarr;</span></a>
      </div>
    </article>
    {% endfor %}
  </div>
</section>

<!-- #### 2022-23
Finalist in the 1m and 3m events at the 2023 Internationale Deutsche Sommermeisterschaften (German National Championships).

#### 2021-22 (r-Junior)
NCAA Championships qualifier
NCAA Zones qualifier
CSCAA Scholar All-American, First Team
Spring Big 12 Honor Roll
Academic All-Big 12 First Team

##### 2019-20 (r-Sophomore)
NCAA Championships qualifier
NCAA Zones qualifier
CSCAA All-America Team
CSCAA Scholar All-American, First Team
All-Big 12 Second Team
Spring Big 12 Honor Roll
Academic All-Big 12 First Team

#### 2018-19 (r-Freshman)
NCAA Zones qualifier
CSCAA Scholar All-American, First Team
All-Big 12 Second Team
Academic All-Big 12 First Team

#### 2019-18 (Freshman)
Academic All-Big 12 Rookie Team
Competed in one meet before season-ending injury -->
