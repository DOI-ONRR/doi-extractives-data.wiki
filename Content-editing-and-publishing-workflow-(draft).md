So you’re helping out with some content on [Natural Resources Revenue Data](https://revenuedata.doi.gov/) (yep, that’s NRRD for short 🤓). Awesome! We’re grateful for your contributions.

Let’s get into it. Our team has two primary content leaders: our content strategist and our product manager. These two team members make the final decisions about content changes or additions. But don’t worry; they’re really nice and super collaborative.

Content on NRRD is managed (mostly) in 3 formats in our [GitHub repository](https://github.com/ONRR/doi-extractives-data):

- Markdown (may include HTML and CSS)
- JSX
- YAML

I tried to warn you! We aren’t called NRRD for nuthin’. But don’t worry; it’s no big deal. Before we get into the details about _how_ to manage content in these formats, let’s talk about _when_ to manage content.

## When to add or change content

I feel for you. You just completed a [content audit](https://github.com/ONRR/doi-extractives-data/wiki/Content-audits%3A-a-%28sort-of%29-guide), and now you have a bunch of stuff to update, augment, or otherwise edit. 

Or perhaps someone in leadership called and told you to add a photo of their cat to their bio.

Or maybe you just completed a usability testing session, and you found out the way you phrase something is completely different than the way your users phrase it.

Or maybe you’re building a new feature, and you simply need to draft new copy for it.

The point is, there are many, many reasons for changing and adding content (not the least of which is that [content is a process](https://github.com/ONRR/doi-extractives-data/wiki/Content-audits%3A-a-%28sort-of%29-guide#your-content-is-a-process)). But you do need to find a way to manage how you approach content updates, so you don’t get overwhelmed.

I like to do an annual content audit (see above) to evaluate our stuff and make decisions about what to tackle first. If you’re super lucky, you’ll have nothing to update. But I’ll bet you’re not lucky.

It’s important to remember that your content is _alive_. Or rather, the perception of your content is alive. To understand this idea more fully, I suggest you read Stuart Chase’s [_The Tyranny of Words_](https://www.goodreads.com/book/show/2343374.The_Tyranny_of_Words) and Abby Covert’s [_How to Make Sense of Any Mess_](http://www.howtomakesenseofanymess.com/). I’ll wait. JK.

The point is, if you’re paying attention to current events, your users, and (especially) your content, you’ll know when to dig in.

## How to add or change content

Now for the fun part. 

Before you change anything, be sure to review our [content style guide](https://github.com/ONRR/doi-extractives-data/wiki/Content-style-guide). The guide helps with content consistency, and can also be useful for working with ambiguous words, phrases, and punctuation. 

As I mentioned, our content lives in big, beautiful, _coded_ houses. Or apartments. Or components. Whatever.

We manage content this way for no particular reason, other than we haven’t had time to build a proper content management system. But you know what: content management systems are a cheat. You’re a true content person. Someone who likes to build their content sculpture out of the raw material of the web. You’re a digital pioneer, and a brave one at that.

And now, the materials we work with...

### Markdown

It’s the best. Markdown is very cool. You get to structure your content with the simplified, almost-raw-material of the web. It’s very exciting. Plus, it’s super portable. You can migrate content in markdown easily, and then build a new site around it (if you want).

I’m not going to teach you how to write in markdown…[you can learn markdown here](https://www.markdowntutorial.com).

Much of our supporting content, such as that found in [How it works](https://revenuedata.doi.gov/how-it-works/) and [Downloads](https://revenuedata.doi.gov/downloads/), is in markdown format. In the repo directory, you’ll find it at `src-->markdown`. 

Most of the markdown filenames should be self-explanatory, and the landing pages for each section are (usually) named `default.md`. For example, if you want to edit the [How it works landing page](https://revenuedata.doi.gov/how-it-works/), you’ll find it at `src-->markdown-->how-it-works-->default.md`.

<details>
<summary>Gotcha</summary>
<p>Markdown can accept HTML, so some pages, mostly those that have special styling or functional requirements, may be formatted with a hybrid of markdown and HTML. This is a useful approach to extend markdown, or if you have special requirements for your content layout that markdown can’t support.</p>

<p>Don’t be scared if you open a markdown file and see HTML. It’s going to be okay! You’ve got this! <a href=" https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML"> Just brush up for a minute.</a> 😉</p>
</details>

#### React components in markdownlandia

You'll probably want include a [React component](https://www.gatsbyjs.org/docs/building-with-components/) in your markdown from time to time. For example, you may want to define terms with NRRD's glossary feature.

The way we do this now is imperfect (but don't worry about that). [We're looking at an alternative using MDX](https://www.gatsbyjs.org/docs/mdx/), but in the meantime, here's the format:

`<glossary-term>bonus</glossary-term>`

Simple, right? Which probably means there's a gotcha...

<details>
<summary>Gotcha</summary>
<p>The syntax assumes:</p>
<ol>
<li>The term is in the glossary data file (we'll talk more about that in a minute).</li>
<li>The form and tense of the word in your markdown matches the form and tense of the word in the glossary terms data file.</li>
</ol>

<p>If you're using a variant of the word in your content (it doesn't match the term in the glossary data file), you can pass the term in with the attribute `termKey`:</p>

`<glossary-term termKey="bonus">bonuses</glossary-term>`

</details>

### JSX

Developers seem to love JSX. Content managers...not so much.

Let's find out why...

```
const StateDisbursementsSummary = props => {
    const usStateDisbursements = FederalDisbursements(props.stateId,props.data);
    const stateName=props.stateName;
    const maxYear=usStateDisbursements.All.MaxYear
    const allDisbursements = (usStateDisbursements && usStateDisbursements.All.All) ? usStateDisbursements.All.All[maxYear] : 0
    
    return (
	    <div>
	    { allDisbursements > 0 && <p>Revenue from federal land resulted in <strong> {utils.formatToDollarInt(allDisbursements)}</strong> disbursed from the federal government to {stateName} in {maxYear}.</p> }

      { (allDisbursements == null || allDisbursements == 0 ) && <p>No disbursements were reported for {stateName} in {maxYear}, probably because there was no revenue from production on federal land.</p> }
	    </div>
  )
}
```

Oof.

JSX is cool because it allows you to add logic to your content. **Your content is smart now.** It's a powerful tool for content designers 💪.

I'm not going to lie: it can be difficult to find the content you need to edit in JSX. I advise you to simply search for part of the string of content you need to edit. For example, if you needed to edit something in the above JSX block, you could open the codebase in your text editor and search for it. In this case, I would search for a string that doesn't contain a data point, since that's likely plugged in with a variable ("Revenue from federal land resulted in"). If you have a decent text editor, it should narrow your search.

If you feel like unnecessarily ~~torturing~~ entertaining yourself, you can [read this intro to JSX](https://reactjs.org/docs/introducing-jsx.html) and look through `src-->components` in our repo to track down the relevant JSX among the React components.

<details>
<summary>Gotcha</summary>
If you're not a developer, and if you're reading this I assume you're not, you can do some damage in these .js files. Always flag a developer to review your pull request before merging an edit to a React component.
</details>

### YAML

YAML is silly. No, really! YAML stands for "YAML Ain't Markup Language." See?

But it's powerful silly stuff. You'll see it in the [front matter of markdown files](https://www.gatsbyjs.org/docs/adding-markdown-pages/#frontmatter-for-metadata-in-markdown-files). It looks like this:

```
---
title: Gulf of Mexico Energy Security Act (GOMESA) | How It Works
layout: content
permalink: /how-it-works/gomesa/
tag:
- How it works
- Gulf of Mexico
- Federal laws
- Regulations
- GOMESA
- Land and Water Conservation Fund
- Revenue
- Disbursements
- Alabama
- Louisiana
- Mississippi
- Texas
---
```

This is how we add metadata to markdown files, and it allows you to do some cool stuff. For instance, we could use the tags to generate a page listing everything related to a particular subject, such as "GOMESA".

#### Glossary data file

We also use YAML for some data files, including our glossary terms and definitions. Excavate it at `src-->data-->terms.yml` (at present, you'll see loads of other `yml` files here from previous versions of the site. Just ignore them.).

Here's a sample from the glossary terms data file:

```
- name: "8(g)"
  definition: "The 8(g) zone is the offshore region within three miles of a state shoreline. A portion (27%) of revenue from production in the 8(g) zone is distributed to the respective states that border the zone. The 8(g) zone is named for the section within the Outer Continental Shelf Lands Act that designates it."
- name: "Abandoned mine land fee"
  definition: "A fee for current day coal production that funds reclamation of mines abandoned before 1977."
- name: "Accounting year"
  definition: "This data is based on transactions that were reported to and accepted into ONRR’s financial system in a given a year. Since companies are allowed to adjust and correct data up to seven years after a transaction takes place, accounting year data can include corrections for sales that took place in previous years. This data is most useful when analyzing dollars ONRR collected and disbursed in a given year."
```

I think YAML is cool because it focuses on _human readable_ serialized data. It's quite lovely, if you're a word nerd, but you're also...just a nerd.

Just as with markdown and JSX, I'm not going to teach you how to format YAML here. You can [learn about YAML on this nerdy website](https://yaml.org/). Spoiler: pay attention to your indents and [quotes](https://practicaltypography.com/straight-and-curly-quotes.html). For instance, since key-value data pairs in YAML are separated by a colon, you'll need to wrap your value in quotes if it contains a colon. Lost? Here's an example:

```
- name: A thing I'm defining
  definition: "This definition has a colon introducing more stuff: so I need to use quotes around it so YAML doesn't get 
  angry."
```

<details>
<summary>Gotcha</summary>
Beware of the <a href="https://www.businessinsider.com/tabs-vs-spaces-from-silicon-valley-2016-5">tabs versus spaces debate</a>! But word has it YAML lands on the "spaces" side of the argument. Two spaces to indent, folks.
</details>

## Publishing your content changes

Git and GitHub are the foundation of our content publishing workflow, but I'm not going to go into detail about it here. Take a look at these guides:

- [GitHub Guide](https://guides.github.com/activities/hello-world/)
- [Cloning a repository](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository)
- [How to prepare and review pull requests](https://github.com/ONRR/doi-extractives-data/wiki/How-to-prepare-and-review-pull-requests)

I'm going to focus on the review process here. Let's assume you're opening a pull request under the following circumstances.

Scenario 1: Let's say you've made content changes in markdown and they're relatively trivial. What do you do?
  - Check the build status in CircleCI and Federalist (at the bottom of each pull request).
  - Flag the content strategist and product manager for review, along with another subject matter expert (if you so choose).

Scenario 2: You've made changes to a section heading in JSX, and you're kinda 😱.
  - Check the build status in CircleCI and Federalist (at the bottom of each pull request).
  - Flag both the product manager and a developer for review. Remind the developer after a couple days.

Scenario 3: You've added a glossary term, and you feel 💪 but also a little 😳.
  - Check the build status in CircleCI and Federalist (at the bottom of each pull request).
  - Flag the product manager or content strategist for review.

It's all going to be okay. Because you're a content champion, and that makes you special. Keep at it 🙌.
