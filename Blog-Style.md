Jekyll is said to be great for hosting blogs, and that's more or less what I want to do here, so I'm going to try and get that to work. I'll keep track of all the small steps here on the GitHub pages wikis and then condense them into presentable blog posts on the site. Right now I'm figuring out how to do blog posts on the site.

Right away I can see that blogs go into a folder called `_posts`, which I had to create. This should link it up with Jekyll's blog-magic. These posts have info in their preambles which can categorize them. The most important one I can think of, besides layout (where I'll write one single blog presentation layout shared by all blog posts) is the category. I want to use category to split up the languages. The first one is about Jekyll itself, so I make its category `Jekyll`.

In the `posts` layout I start modifying the default from my template to make it work for blog posts. The page title should say what I'm learning, and I can get that by referencing `{{ page.category }}` in Liquid. Cool.

I also want to have a description for each language. I found a useful [post](https://talk.jekyllrb.com/t/custom-meta-title-and-description-for-each-tag-category/3625/8) where I found an answer. In the `_data` folder (which I also had to create) I made a file called `categories.yml` and made its contents

```yml
Jekyll:
  title: "Jekyll"
  description: "my custom description"
```

This appears to be a custom definition of an object called `Jekyll` with a title and description which are useful. Now I can go back and fix casing: I want the title to be capitalized but the category to be lowercase. That worked.

I can hook this custom object into the template with the Liquid one-liner

```
{% assign category = site.data.categories[page.category] %}
```

The structure here looks pretty self-explanatory. To get the description from the `yml` file I just use `{{ category.description }}`. It works great.

Next up is some navigation. I want to have buttons up top which go home and which go to the previous and next posts. To do that I have to make a second post, but I found [this blog](https://david.elbe.me/jekyll/2015/06/20/how-to-link-to-next-and-previous-post-with-jekyll.html) which says to try `{{ page.previous }}` and `{{ page.next }}` to get data to those. I'll give it a try and see how it goes.

It turns out Jekyll's magic `{{ page.previous }}` and `{{ page.next }}` don't have category-specific counterparts. Instead there is a post [here](https://talk.jekyllrb.com/t/how-to-link-to-next-and-previous-posts-for-same-blog-category/629/2) with a simple loop process, written directly in Liquid in-place, which sifts through all the other posts and finds the previous and next ones. I used it and it works great! Now to just style those links and then navigation will be done.

I don't know if I will ever be able to just use flexbox without looking up how, but here's how I was able to do it: `display: flex; text-align: center` on the container div and `flex: 1` on its children. Perfect.

Now I'm going to try building a home page for each language. This could be done fancy with the `categories.yml` file but I think not. The various languages are going to be different enough that I'd rather just write a markdown landing page for each one. I'll write a piece in the `_includes` folder which can iterate over the posts and offer a link to each one, though. That should be good enough.