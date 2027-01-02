# narry-media

The films, the GIFs and some pictures of [narry](https://github.com/pietroppeter/narry), an array library for Nim. The pages of
[its site](https://pietroppeter.github.io/narry/) show them from here.

They are in a repository of their own because whoever installs narry with nimble downloads narry's whole repository. Films hardly
compress, and git keeps every version of them.

| Folder | What is in it | Shown on |
|---|---|---|
| `band/` | the short films of the moving squares at the top of the home page | [the home page](https://pietroppeter.github.io/narry/) |
| `films/` | the two longer films with sound, at addresses that are easy to read and to share. The same files are in `telling_the_forum/videos/`, as `tiles-mountains.mp4` and `clay-mountains.mp4`, whose addresses were shared first: keep both | [Arrays as small tiles](https://pietroppeter.github.io/narry/devlog/arrays-as-small-tiles/), [Side quests in clay](https://pietroppeter.github.io/narry/devlog/side-quests-in-clay/) |
| `telling_the_forum/` | films, GIFs and screenshots for the announcement on the Nim forum | [Telling the Nim forum](https://pietroppeter.github.io/narry/devlog/telling-the-forum/) |
| `fresh_agents/` | two web pages that AI agents new to narry wrote with it on 1 January 2027, exactly as they left them: do not edit them | [Four agents who had never seen narry](https://pietroppeter.github.io/narry/devlog/four-agents-who-had-never-seen-narry/) |
| `pull_requests/` | screenshots, before and after, named after the pull request's number | the descriptions of [narry's pull requests](https://github.com/pietroppeter/narry/pulls?q=is%3Apr) |

A file is at `https://pietroppeter.github.io/narry-media/<folder>/<file>`. The programs that made the films are in narry, beside the
pages: `tools/clips/` for the band, and the data folder of each post.

## To add a film

1. Put it in the folder named after the post's notebook, such as `telling_the_forum/`, as small as it can be, and push to `main`.
2. In narry, run `nim r tools/media.nim`. It writes the list of these files, `docs/data/media.json`, which narry's pages read.

A film that a dated post shows is not replaced: a new version gets a new name, so the post keeps the film of its day.

narry's checks ask GitHub Pages for every file of that list, so push here first and wait a minute before you open the pull request there.
