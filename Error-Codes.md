# GTN:001

The `{: .no_toc}` statement hides a specific heading from the table of contents. However this is generally unhelpful, as table of content entries provide useful jump targets for users, especially users using screenreaders that need the landmarks to navigate around a page.

Please do not use `{: .no_toc}`

# GTN:002

Embedding YouTube videos is generally discouraged as these are often less generally accessible to users. We support linking the YouTube videos from the tutorial metadata automatically via the [GTN Video Library](https://github.com/gallantries/video-library/), however we want to avoid YouTube videos embedded directly in the materials as they interrupt the flow of the materials, and it is not clear for learners if the video content is mandatory or optional.

As such, by saying "no embedded videos", we ensure that the training materials have textual content for 100% of the steps required to complete a tutorial, something necessary for blind learners.

# GTN:003

This error code is emitted when you link to the GTN via an "external" link, i.e. you've used the domain of the GTN in your link.

By using the `{% link %}` syntax instead, you can ensure that anyone who forks the GTN still sees a functional site that links to the correct tutorial, rather than redirecting to the main GTN.

Additionally we have automated link checking, but we only check internal links to the same site, as external links are harder to check and produce actionable intel.

# GTN:004

DOIs used in text could be better served by the `{% cite %}` syntax, as we can automatically generate a nicely formatted references list. We can also compute on this list, provide it in different formats, and do more useful things with it.

# GTN:005

Screenreader users often navigate by hyperlink, moving from one link to the next. If the text for this link is `here`, they will just hear "link here link here link here" which is very unhelpful for them.

Instead by providing useful link text, they can hear things like "link galaxy documentation link usegalaxy.eu link Hiltemann et al 2018"

# GTN:006

These errors are emitted when you have a malformed Jekyll invocation. They should be `{% function arguments %}` and if any of the `%` or `{`/`}` are missing, it will not be invoked properly, and the result will not be what is expected.

We have attempted to automatically detect these issues and provide suggestions.

# GTN:007

A citation used in the `{% cite key %}` command was not found. Please check that there is a matching value of `key` in your bibliography file.

# GTN:008

