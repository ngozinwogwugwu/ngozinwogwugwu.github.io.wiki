## Setting Up A Blog Using Github Pages

## Step 1: Make a mega-simple website (2 minutes)
This part is pretty easy. It really only involves creating an empty repo and generating an `index.html` file. [Github has instructions here](https://pages.github.com/)

## Step 2: Custom Domain
[Github has instructions here](https://help.github.com/en/articles/quick-start-setting-up-a-custom-domain)
1. I had already bought my own domain at [hover](https://www.hover.com) (Since they advertize on the podcasts I listen to)


## Step 3: Docker Container (because I don't want to install jekyll)
``` bash
docker run -it --name pages_sandbox --mount type=bind,source="$(pwd)"/ngozinwogwugwu.github.io,target=/app/ ngozinwogwugwu.github.io -p 4000:4000 -it jekyll/jekyll:builder /bin/bash

# On your machine
vim Gemfile

# on the container
bundle install

bundle exec jekyll serve

export JEKYLL_VERSION=3.8
docker run --rm \
  --volume="$PWD:/srv/jekyll" \
  -it jekyll/jekyll:$JEKYLL_VERSION \
  jekyll build

```

https://help.github.com/en/articles/setting-up-your-github-pages-site-locally-with-jekyll